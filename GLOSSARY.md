# ExecutorDeScripts

Motor isolado de execução sob demanda de scripts curtos para um backend multi-usuário externo, focado em segurança, previsibilidade e retorno estruturado.

## Language

**Caller**:
O sistema externo (backend principal) que detém usuários, agendamentos e armazenamento de scripts, e aciona este serviço sob demanda para executar um **Script**.
_Avoid_: Cliente, usuário, frontend, agendador

**Script**:
Um arquivo único autocontido de código executável enviado pelo **Caller** para realizar uma tarefa pontual e devolver dados estruturados.
_Avoid_: Job, task, workflow, plugin, função

**Execution**:
Uma única invocação isolada de um **Script** com um conjunto específico de `input`, **Secrets**, **Profile** e **Egress Policy**, produzindo exatamente um **Execution Result**.
_Avoid_: Run, job, invocação, processo

**Profile**:
Um conjunto nomeado e imutável de capacidades, bibliotecas pré-instaladas e limites operacionais sob o qual uma **Execution** roda (`standard` ou `browser`).
_Avoid_: Ambiente, preset, imagem, tier, runtime

**Sandbox**:
O ambiente efêmero e isolado criado exclusivamente para uma **Execution** e destruído imediatamente após seu término.
_Avoid_: Container, VM, worker, servidor

**Runner**:
O envoltório interno dentro do **Sandbox** que carrega o **Script**, invoca seu ponto de entrada com `input` e **Secrets**, separa logs do retorno estruturado e traduz falhas em códigos de erro claros.
_Avoid_: Wrapper, entrypoint, loader, executor

**Secret**:
Uma credencial sensível fornecida pelo **Caller** apenas para a duração de uma **Execution**, nunca persistida e sempre redigida de qualquer saída devolvida.
_Avoid_: Credencial, env var, token, chave, parâmetro

**Egress Policy**:
A regra de acesso à rede aplicada ao **Sandbox** durante uma **Execution** — acesso apenas à internet pública com bloqueio de redes privadas/internas, ou isolamento total sem rede (`none`).
_Avoid_: Firewall, proxy, permissão de rede

**Execution Result**:
A resposta estruturada devolvida ao **Caller** ao término de uma **Execution**, contendo desfecho discriminado (`success` ou `error`), dados ou erro tipado, logs capturados e métricas.
_Avoid_: Output, resposta, payload, retorno
