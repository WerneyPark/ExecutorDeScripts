---
status: accepted
---

# Serviço stateless em Rust separado do backend Node.js

Este projeto será construído como um serviço HTTP separado e stateless em Rust (`axum` + `bollard`), em vez de uma biblioteca embutida ou serviço Node.js com banco próprio. Como o **Caller** já é um backend multi-usuário que controla contas, permissões, agendamentos e armazenamento de **Scripts**, isolar o executor em processo próprio impede que falhas, vazamentos de memória ou código gerado por agentes comprometam o backend principal, enquanto Rust entrega previsibilidade, segurança de memória, baixo overhead e tipagem forte na orquestração de **Sandboxes**.

## Considered Options

- **Biblioteca TypeScript embutida no backend Node.js**: menor latência inicial, mas compartilha processo, memória e variáveis de ambiente com o backend multi-usuário.
- **Serviço separado em Node.js ou Go**: alternativas viáveis; Node simplificaria compartilhamento de stack, e Go tem ecossistema Docker maduro, mas priorizamos segurança de memória, footprint mínimo e ferramental já disponível no ambiente (Rust).
- **Serviço stateful com registro próprio de scripts**: duplicaria a fonte de verdade de autoria, versionamento e permissões por usuário que já pertencem ao **Caller**.

## Consequences

- O **Caller** envia o código do **Script**, `input` e **Secrets** em cada requisição síncrona e gerencia retry/enfileiramento caso receba `429 Too Many Requests`.
- A comunicação entre **Caller** e executor ocorre via API HTTP autenticada por Bearer token compartilhado.
