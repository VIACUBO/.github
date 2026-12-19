# Política de Segurança — VIACUBO

A **VIACUBO** leva a segurança dos seus repositórios, templates e projetos incubados a sério.

## Como reportar uma vulnerabilidade

**Não abra uma Issue pública** para reportar falhas de segurança. Utilize um dos canais privados abaixo:

1. **GitHub Private Vulnerability Reporting:** na aba **Security → Advisories → Report a vulnerability** do repositório afetado.
2. **E-mail institucional:** envie os detalhes (descrição, passos de reprodução e impacto) para **[admin@viacubo.dev.br](mailto:admin@viacubo.dev.br)**.

## Diretrizes de Segurança da Squad

- **Zero segredos no código:** `.env`, chaves de API, certificados e tokens nunca devem ser versionados nem colados em prompts de agentes de IA.
- **2FA obrigatório:** todos os membros da organização utilizam métodos fortes de autenticação em dois fatores (Passkey ou TOTP).
- **Menor privilégio:** tokens de CI/CD e integrações utilizam permissões mínimas e prazo de expiração definido.
