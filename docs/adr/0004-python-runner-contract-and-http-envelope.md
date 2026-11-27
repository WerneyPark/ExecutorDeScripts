---
status: accepted
---

# Contrato Python `main(input, secrets)` via Runner interno e envelope HTTP 200 discriminado

Na v1, o executor suporta uma única linguagem de **Script** (**Python 3.12**) através de um **Runner** interno que executa `def main(input, secrets)` ou `async def main(input, secrets)`, separa `print()`/`stdout`/`stderr` em `logs` e retorna o resultado em um envelope JSON discriminado com HTTP 200 tanto para `success` quanto para falhas do próprio script (`SYNTAX_ERROR`, `CONTRACT_ERROR`, `RUNTIME_ERROR`, `TIMEOUT`, `RESOURCE_LIMIT_EXCEEDED`), reservando HTTP 4xx/5xx para erros de requisição ou infraestrutura. Focar em uma linguagem com stdlib rica (HTTP, parsing, SMTP) maximiza a taxa de acerto de agentes de IA e concentra o esforço em contrato e segurança; separar retorno estruturado de `stdout` evita que logs ou avisos do Playwright corrompam o JSON.

## Considered Options

- **Múltiplas linguagens na v1 (Python + Node.js)**: dobra o esforço de imagens, contratos de runner, testes e superfície de segurança sem ganho imediato.
- **Contrato via `stdin`/`stdout` puro**: elimina o **Runner**, mas qualquer `print()` acidental ou log de biblioteca quebra o parsing do retorno JSON.
- **Retornar HTTP 422/500 para erros do script do usuário**: mistura falhas do serviço executor com bugs no código enviado pelo **Caller**, dificultando retries e observabilidade no backend principal.

## Consequences

- Qualquer agente precisa conhecer apenas uma convenção mínima: definir `def main(input, secrets)` (ou `async def`) e retornar um objeto serializável em JSON.
- Todos os valores de **Secrets** são redigidos automaticamente de `logs`, `error` e `data` antes de o **Execution Result** ser enviado ao **Caller**.
