---
status: accepted
---

# Isolamento via containers Docker efêmeros com imagens curadas sem instalação dinâmica

Cada **Execution** roda em um container Docker efêmero (usuário non-root, root filesystem read-only, capabilities removidas, limites rígidos de CPU/RAM/PIDs/timeout e destruição imediata ao final) usando dois **Profiles** de imagem pré-construídos (`standard` e `browser` com Playwright/Chromium), proibindo instalação dinâmica de pacotes em runtime. Como **Scripts** podem ser gerados por agentes de IA em um sistema multi-usuário, subprocessos no host expõem o servidor e instalações dinâmicas (`pip install`) introduzem lentidão, estado mutável e risco de supply-chain.

## Considered Options

- **Subprocesso direto no SO do host**: simples e rápido, mas inseguro para código gerado dinamicamente em contexto multi-usuário.
- **Sandbox em memória (V8 isolates / WebAssembly)**: cold start ultrarrápido, mas inviabiliza bibliotecas nativas de scraping, Playwright/Chromium e rede/SMTP tradicionais.
- **Instalação dinâmica de dependências por script**: maior flexibilidade, mas exige build/cache stateful, aumenta drasticamente a latência e amplia a superfície de ataque.

## Consequences

- Cada **Script** é limitado a arquivo único pequeno (até `128 KB`) restrito à stdlib Python e às bibliotecas curadas do **Profile** escolhido.
- A evolução de bibliotecas suportadas é controlada por versionamento das imagens Docker e exposta ao **Caller** via `GET /v1/profiles`.
- O serviço precisa limpar containers órfãos na inicialização e no shutdown gracioso.
