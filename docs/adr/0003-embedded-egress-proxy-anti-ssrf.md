---
status: accepted
---

# Proxy de egresso anti-SSRF embutido sobre rede Docker interna

Os **Sandboxes** rodam anexados a uma rede Docker marcada como `internal: true` (sem rota direta para a internet nem para o host) e só alcançam a internet pública passando por um proxy de egresso anti-SSRF embutido no próprio serviço Rust (HTTP/HTTPS `CONNECT` + SOCKS5 para TCP/SMTP), salvo quando a **Egress Policy** exige `none`. O proxy resolve DNS e bloqueia qualquer endereço privado, loopback, link-local/metadata ou IPv6-mapped antes de abrir o socket, garantindo proteção contra SSRF e DNS rebinding de forma portável tanto em produção Linux quanto em desenvolvimento local no Windows, sem exigir regras `iptables` privilegiadas no host.

## Considered Options

- **Regras `iptables`/`nftables` na rede Docker do host Linux**: evita proxy em espaço de usuário, mas exige privilégios e configuração específica no host Linux, não reproduz fielmente no Docker Desktop Windows e não previne DNS rebinding sozinho.
- **Allowlist obrigatória de domínios por requisição**: ainda mais restritivo, porém aumenta a fricção para agentes criarem novos **Scripts** sem cadastrar domínios extras (pode ser adicionado como extensão futura sobre o mesmo proxy).
- **Rede Docker bridge padrão sem bloqueio**: simples, mas permite que um **Script** acesse o backend principal, bancos internos ou metadata de nuvem (`169.254.169.254`).

## Consequences

- O serviço Rust mantém um listener de proxy de egresso acessível pela rede Docker interna e injeta as variáveis de proxy (`HTTP_PROXY`/`HTTPS_PROXY` e configuração SOCKS5) no **Sandbox** quando a **Egress Policy** é pública.
- Conexões diretas que ignorem o proxy falham por padrão porque a rede Docker `internal: true` não possui gateway externo.
