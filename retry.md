Como não virar bagunça (pontos importantes)
1. Idempotência
   Se você vai ficar tentando gerar comprovante hoje, daqui 5 minutos, daqui 1 hora, etc:


A operação precisa ser idempotente:


se o comprovante já foi gerado antes, não pode gerar duplicado.


No começo da Lambda de GerarComprovante, cheque:


“Já existe comprovante para esse contrato?”


Se sim, retorna sucesso silencioso.






2. Limite de tentativas assíncronas
   Você não quer:


Um serviço externo fora do ar por 3 dias


Seu sistema tentando religiosamente a cada hora


Então no payload que você manda pro retry assíncrono, inclui algo como:
{
"idContrato": "123",
"tentativaAssincrona": 3,
"maxTentativasAssincronas": 5
}

Na Lambda de reprocessamento:


Se tentativaAssincrona >= maxTentativasAssincronas →
não tenta mais, manda pra uma fila de análise manual, muda status do contrato, etc.


3. Diferenciar “retry curto” e “retry longo”


Retry curto (Step Functions Retry):


segundos / poucos minutos,


lida com instabilidades momentâneas.




Retry longo (EventBridge / SQS / cron):


minutos / horas,


lida com parada prolongada em sistema externo.




Essa separação é saudável, porque evita:


Execution de Step Functions ficar aberta por horas (custo + timeout da própria state machine)


E te dá controle sobre quantas vezes você joga pro retry longo.



Um desenho final de arquitetura (em palavras)


State Machine principal:


Step 1: Atualizar contrato.


Step 2: Gerar comprovante (Lambda) com Retry curto.


Catch do Step 2:


Erro de negócio → step “TratarErroDeNegocio”.


Erro transitório após retries → step “AgendarRetryAssincrono”.






Lambda AgendarRetryAssincrono:


Recebe contexto.


Cria schedule no EventBridge pra daqui 1h.


Esse schedule chama:


Step Function ReprocessarComprovanteStateMachine.






State Machine ReprocessarComprovante:


Um único step: GerarComprovante (mesma Lambda).


Pode ter retries curtos novamente.


Com os mesmos Catch/regras (inclusive novamente agendando, até um limite).





Se você quiser, no próximo passo eu posso:


Desenhar uma versão JSON completa de:


State principal,


State de reprocessamento,




E ainda te dar um esqueleto em Java da Lambda GerarComprovante + AgendarRetryComprovante, já com:


exceções (ExternalServiceUnavailableError, etc.),


campos tentativaAssincrona,


e um “guard” pra não passar do máximo de tentativas.


Bora, agora é o modo “arquitetar de verdade” 😈

Vou te entregar:

State machine principal (atualizar contrato + gerar comprovante + agendar retry assíncrono).

State machine de reprocessamento (só gerar comprovante).

Lambdas em Java:

GerarComprovanteHandler (com exceções customizadas).

AgendarRetryComprovanteHandler (usando EventBridge Scheduler pra tentar de novo daqui 1h).

A ideia é você adaptar ARNs, nomes e detalhes da infra.

1. Formato de input (padrão entre as Lambdas / Step Functions)

Imagina que o input geral do workflow tem essa “cara”:

{
"idContrato": "123456",
"tentativaAssincrona": 0,
"maxTentativasAssincronas": 5
}


idContrato: quem é o contrato.

tentativaAssincrona: quantas tentativas “depois dos retries” já foram feitas (via EventBridge).

maxTentativasAssincronas: limite de quantas “1 hora depois” você aceita fazer.

2. State machine principal (JSON simplificado)
   {
   "Comment": "Workflow principal - Atualizar contrato e gerar comprovante",
   "StartAt": "AtualizarContrato",
   "States": {
   "AtualizarContrato": {
   "Type": "Task",
   "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:atualizar-contrato",
   "ResultPath": "$.atualizacaoContrato",
   "Next": "GerarComprovante"
   },

   "GerarComprovante": {
   "Type": "Task",
   "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:gerar-comprovante",
   "InputPath": "$",                         // passa todo o contexto
   "ResultPath": "$.geracaoComprovante",
   "Retry": [
   {
   "ErrorEquals": [ "ExternalServiceUnavailableError" ],
   "IntervalSeconds": 5,
   "BackoffRate": 2.0,
   "MaxAttempts": 4
   }
   ],
   "Catch": [
   {
   "ErrorEquals": [ "ExternalServiceUnavailableError" ],
   "Next": "AgendarRetryAssincrono"
   },
   {
   "ErrorEquals": [ "BusinessValidationError" ],
   "Next": "TratarErroDeNegocio"
   },
   {
   "ErrorEquals": [ "States.ALL" ],
   "Next": "FalhaGenerica"
   }
   ],
   "End": true
   },

   "AgendarRetryAssincrono": {
   "Type": "Task",
   "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:agendar-retry-comprovante",
   "InputPath": "$",                         // recebe idContrato, tentativaAssincrona, etc.
   "ResultPath": "$.agendamentoRetry",
   "End": true
   },

   "TratarErroDeNegocio": {
   "Type": "Task",
   "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:tratar-erro-negocio-comprovante",
   "End": true
   },

   "FalhaGenerica": {
   "Type": "Fail",
   "Cause": "Falha inesperada ao gerar comprovante",
   "Error": "FalhaGenerica"
   }
   }
   }


Retry curto (segundos) só pra ExternalServiceUnavailableError.

Quando os retries estouram, cai no Catch e chama AgendarRetryAssincrono.

Erro de negócio não faz retry, vai direto pra TratarErroDeNegocio.

3. State machine de reprocessamento assíncrono

Essa aqui é a que o EventBridge Scheduler vai chamar “daqui 1h”:

{
"Comment": "Reprocessar apenas o comprovante",
"StartAt": "RegerarComprovante",
"States": {
"RegerarComprovante": {
"Type": "Task",
"Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:gerar-comprovante",
"InputPath": "$",
"ResultPath": "$.geracaoComprovante",
"Retry": [
{
"ErrorEquals": [ "ExternalServiceUnavailableError" ],
"IntervalSeconds": 5,
"BackoffRate": 2.0,
"MaxAttempts": 3
}
],
"Catch": [
{
"ErrorEquals": [ "ExternalServiceUnavailableError" ],
"Next": "AgendarNovoRetryOuDesistir"
},
{
"ErrorEquals": [ "BusinessValidationError" ],
"Next": "TratarErroDeNegocio"
},
{
"ErrorEquals": [ "States.ALL" ],
"Next": "FalhaGenerica"
}
],
"End": true
},

    "AgendarNovoRetryOuDesistir": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:agendar-retry-comprovante",
      "End": true
    },

    "TratarErroDeNegocio": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:tratar-erro-negocio-comprovante",
      "End": true
    },

    "FalhaGenerica": {
      "Type": "Fail",
      "Cause": "Falha inesperada ao reprocessar comprovante",
      "Error": "FalhaGenerica"
    }
}
}


A mesma Lambda agendar-retry-comprovante pode ser usada tanto no fluxo principal quanto no de reprocessamento.

4. Java – DTO de input/output
   Input principal
   public class GerarComprovanteInput {

   private String idContrato;
   private Integer tentativaAssincrona;        // pode vir null na primeira vez
   private Integer maxTentativasAssincronas;   // ex: 5

   // getters/setters

   public Integer getTentativaAssincronaOrDefault() {
   return tentativaAssincrona != null ? tentativaAssincrona : 0;
   }
   }

Output (bem simples)
public class GerarComprovanteOutput {

    private String idContrato;
    private String idComprovante;
    private String status; // "SUCESSO", "JA_EXISTE", etc.

    // construtores, getters, setters...
}

5. Java – Exceções customizadas
   public class ExternalServiceUnavailableError extends RuntimeException {

   public ExternalServiceUnavailableError(String message) {
   super(message);
   }

   public ExternalServiceUnavailableError(String message, Throwable cause) {
   super(message, cause);
   }
   }

public class BusinessValidationError extends RuntimeException {

    public BusinessValidationError(String message) {
        super(message);
    }
}

/**
* Caso queira um erro específico pra "estourou todas as tentativas assíncronas"
  */
  public class MaxAsyncRetriesExceededError extends RuntimeException {

  public MaxAsyncRetriesExceededError(String message) {
  super(message);
  }
  }

6. Java – Lambda GerarComprovanteHandler
   import com.amazonaws.services.lambda.runtime.Context;
   import com.amazonaws.services.lambda.runtime.RequestHandler;

import java.net.ConnectException;
import java.net.http.HttpTimeoutException;
import java.util.Optional;
import java.util.logging.Logger;

public class GerarComprovanteHandler
implements RequestHandler<GerarComprovanteInput, GerarComprovanteOutput> {

    private static final Logger log = Logger.getLogger(GerarComprovanteHandler.class.getName());

    @Override
    public GerarComprovanteOutput handleRequest(GerarComprovanteInput input, Context context) {

        String requestId = context.getAwsRequestId();
        int tentativaAssincrona = Optional.ofNullable(input.getTentativaAssincrona()).orElse(0);

        log.info(() -> "[GerarComprovante] requestId=%s, idContrato=%s, tentativaAssincrona=%d"
                .formatted(requestId, input.getIdContrato(), tentativaAssincrona));

        try {
            // 1) Idempotência: se já existir comprovante, não faz nada
            if (comprovanteJaExiste(input.getIdContrato())) {
                log.info("[GerarComprovante] Comprovante já existe, retornando sucesso idempotente");
                return sucessoJaExistente(input.getIdContrato());
            }

            // 2) Chamar as 4 integrações externas (sequencial ou paralelo)
            chamarIntegracaoA(input);
            chamarIntegracaoB(input);
            chamarIntegracaoC(input);
            chamarIntegracaoD(input);

            // 3) Gera e persiste o comprovante
            String idComprovante = gerarEPersistirComprovante(input.getIdContrato());

            log.info("[GerarComprovante] Comprovante gerado com sucesso: " + idComprovante);
            return sucessoNovo(input.getIdContrato(), idComprovante);

        } catch (HttpTimeoutException | ConnectException e) {
            // Erros típicos de rede → queremos retry
            log.warning("[GerarComprovante] Erro transitório em integração externa: " + e.getMessage());
            throw new ExternalServiceUnavailableError("Erro transitório em serviço externo", e);

        } catch (RegraDeNegocioException e) {
            // Erro de regra de negócio → NÃO adianta retry
            log.warning("[GerarComprovante] Erro de negócio: " + e.getMessage());
            throw new BusinessValidationError("Regra de negócio violada: " + e.getMessage());

        } catch (Exception e) {
            // Falha inesperada → cai em States.ALL, mas não é especificamente retryable
            log.severe("[GerarComprovante] Erro inesperado: " + e.getMessage());
            throw new RuntimeException("Erro inesperado ao gerar comprovante", e);
        }
    }

    // ======= Métodos “stub” que você implementa de verdade =======

    private boolean comprovanteJaExiste(String idContrato) {
        // consulta no banco/cache para ver se já existe comprovante
        return false;
    }

    private GerarComprovanteOutput sucessoJaExistente(String idContrato) {
        GerarComprovanteOutput out = new GerarComprovanteOutput();
        out.setIdContrato(idContrato);
        out.setStatus("JA_EXISTE");
        return out;
    }

    private GerarComprovanteOutput sucessoNovo(String idContrato, String idComprovante) {
        GerarComprovanteOutput out = new GerarComprovanteOutput();
        out.setIdContrato(idContrato);
        out.setIdComprovante(idComprovante);
        out.setStatus("SUCESSO");
        return out;
    }

    private void chamarIntegracaoA(GerarComprovanteInput input)
            throws HttpTimeoutException, ConnectException, RegraDeNegocioException {
        // chamada externa A
    }

    private void chamarIntegracaoB(GerarComprovanteInput input)
            throws HttpTimeoutException, ConnectException, RegraDeNegocioException {
        // chamada externa B
    }

    private void chamarIntegracaoC(GerarComprovanteInput input)
            throws HttpTimeoutException, ConnectException, RegraDeNegocioException {
        // chamada externa C
    }

    private void chamarIntegracaoD(GerarComprovanteInput input)
            throws HttpTimeoutException, ConnectException, RegraDeNegocioException {
        // chamada externa D
    }

    private String gerarEPersistirComprovante(String idContrato) {
        // gera e salva o comprovante (banco/s3/etc), retorna id
        return "ID_COMPROVANTE_EXEMPLO";
    }

    // Exceção de regra de negócio “interna”
    public static class RegraDeNegocioException extends Exception {
        public RegraDeNegocioException(String message) {
            super(message);
        }
    }
}


Ponto chave: o nome da exception vira o errorType que o Step Functions vê
(ex.: ExternalServiceUnavailableError, BusinessValidationError).

7. Java – Lambda AgendarRetryComprovanteHandler (EventBridge Scheduler)

Aqui é o “cérebro” do retry assíncrono (tentar de novo daqui 1h).

import com.amazonaws.services.lambda.runtime.Context;
import com.amazonaws.services.lambda.runtime.RequestHandler;
import software.amazon.awssdk.services.scheduler.SchedulerClient;
import software.amazon.awssdk.services.scheduler.model.CreateScheduleRequest;
import software.amazon.awssdk.services.scheduler.model.FlexibleTimeWindow;
import software.amazon.awssdk.services.scheduler.model.FlexibleTimeWindowMode;
import software.amazon.awssdk.services.scheduler.model.Target;

import com.fasterxml.jackson.databind.ObjectMapper;

import java.time.Instant;
import java.time.temporal.ChronoUnit;
import java.util.Optional;
import java.util.UUID;
import java.util.logging.Logger;

public class AgendarRetryComprovanteHandler
implements RequestHandler<GerarComprovanteInput, Void> {

    private static final Logger log = Logger.getLogger(AgendarRetryComprovanteHandler.class.getName());

    private final SchedulerClient schedulerClient = SchedulerClient.create();
    private final ObjectMapper objectMapper = new ObjectMapper();

    // Ajuste esses ARNs para o seu ambiente
    private static final String STEP_FUNCTION_REPROCESSAR_ARN =
            "arn:aws:states:REGION:ACCOUNT_ID:stateMachine:ReprocessarComprovanteStateMachine";

    private static final String ROLE_ARN_PARA_SCHEDULER_INVOCAR_STEP_FUNCTIONS =
            "arn:aws:iam::ACCOUNT_ID:role/role-para-scheduler-invocar-stepfunctions";

    @Override
    public Void handleRequest(GerarComprovanteInput input, Context context) {

        int tentativaAtual = Optional.ofNullable(input.getTentativaAssincrona()).orElse(0);
        int maxTentativas = Optional.ofNullable(input.getMaxTentativasAssincronas()).orElse(5);

        log.info(() -> "[AgendarRetryComprovante] idContrato=%s, tentativaAtual=%d, maxTentativas=%d"
                .formatted(input.getIdContrato(), tentativaAtual, maxTentativas));

        if (tentativaAtual >= maxTentativas) {
            log.warning("[AgendarRetryComprovante] Max de tentativas assíncronas atingido. Não será reagendado.");
            // Aqui você pode:
            // - enviar pra uma fila de análise manual
            // - atualizar status no contrato
            // - etc.
            throw new MaxAsyncRetriesExceededError(
                    "Máximo de tentativas assíncronas atingido para contrato " + input.getIdContrato());
        }

        try {
            // Monta o novo payload para a próxima execução
            GerarComprovanteInput novoInput = new GerarComprovanteInput();
            novoInput.setIdContrato(input.getIdContrato());
            novoInput.setTentativaAssincrona(tentativaAtual + 1);
            novoInput.setMaxTentativasAssincronas(maxTentativas);

            String payload = objectMapper.writeValueAsString(novoInput);

            // Data/hora para daqui 1 hora
            Instant disparo = Instant.now().plus(1, ChronoUnit.HOURS).truncatedTo(ChronoUnit.SECONDS);

            String scheduleName = "retry-comprovante-%s-%s"
                    .formatted(input.getIdContrato(), UUID.randomUUID());

            CreateScheduleRequest request = CreateScheduleRequest.builder()
                    .name(scheduleName)
                    .scheduleExpression("at(" + disparo.toString() + ")")
                    .flexibleTimeWindow(FlexibleTimeWindow.builder()
                            .mode(FlexibleTimeWindowMode.OFF)
                            .build())
                    .target(Target.builder()
                            .arn(STEP_FUNCTION_REPROCESSAR_ARN)                       // state machine de reprocessar
                            .roleArn(ROLE_ARN_PARA_SCHEDULER_INVOCAR_STEP_FUNCTIONS) // role que permite StartExecution
                            .input(payload)
                            .build())
                    .build();

            schedulerClient.createSchedule(request);

            log.info("[AgendarRetryComprovante] Agendamento criado com sucesso: " + scheduleName +
                    " para " + disparo);

        } catch (Exception e) {
            log.severe("[AgendarRetryComprovante] Falha ao criar schedule: " + e.getMessage());
            throw new RuntimeException("Erro ao agendar retry assíncrono", e);
        }

        return null;
    }
}

8. O que você ganhou com esse desenho

Retry curto e automático na própria state GerarComprovante → resolve instabilidade rápida.

Quando mesmo assim não rolar:

Cai no Catch de ExternalServiceUnavailableError,

Chama AgendarRetryComprovante,

Agenda uma nova execução daqui 1h na state machine de reprocessamento.

Você controla:

Quantas tentativas assíncronas faz (maxTentativasAssincronas).

Como trata quando estoura o limite (MaxAsyncRetriesExceededError + fila manual, status no contrato, etc.).

A operação de gerar comprovante é idempotente, então repetir não quebra nada.

Se quiser no próximo passo, posso:

Ajustar isso para um cenário específico teu (tipo: “meu comprovante é salvo em S3 + DynamoDB com tal schema”)
ou

