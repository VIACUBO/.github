# Guia de Contribuição — VIACUBO

Obrigado por contribuir em um repositório da **VIACUBO**! Este guia resume os padrões oficiais da nossa squad.

## 1. Fluxo Git (GitHub Flow)

- A branch `main` deve permanecer **sempre estável** e protegida (merge apenas via Pull Request aprovado e CI verde).
- Crie sempre uma branch curta a partir da `main` vinculando a chave do card no Jira:
  - `feat/INC-12-descricao-curta`
  - `fix/ERP-34-corrige-validacao`
  - `docs/INC-05-atualiza-readme`
  - `chore/INC-08-configura-ci`

## 2. Conventional Commits

Use mensagens claras e padronizadas no imperativo:

- `feat:` nova funcionalidade
- `fix:` correção de bug
- `docs:` alterações apenas de documentação
- `test:` adição ou correção de testes
- `refactor:` refatoração sem alterar comportamento
- `chore:` configuração, build, dependências ou manutenção

Exemplo: `feat(auth): adiciona validacao de sessao [ERP-14]`

## 3. Pull Requests e Code Review

- Mantenha PRs **pequenos e focados** em um único card (idealmente até ~300–400 linhas alteradas, excluindo lockfiles/migrations).
- Preencha integralmente o **template de Pull Request** com evidências de teste.
- Mínimo de **1 aprovação** de outro membro antes do merge.
- Merge padrão: **Squash and merge** para manter o histórico da `main` limpo.

## 4. Política de Uso de IA

1. **Responsabilidade intransferível:** quem abre o PR responde por cada linha do diff, tenha sido escrita manualmente ou gerada por agente/IA.
2. **Regra da explicação:** o revisor pode pedir que o autor explique qualquer trecho em texto ou em 3 minutos na call. Se não conseguir explicar, estuda/refatora antes do merge.
3. **Declare no PR:** informe no campo apropriado se usou IA e o que validou.
4. **Segurança:** nunca cole `.env`, tokens, chaves de API ou dados reais de clientes em prompts de IA.
5. **Testes:** regra de negócio gerada por IA exige teste automatizado, não apenas teste manual.

## 5. Segurança

- **2FA obrigatório** para todos os membros da organização `VIACUBO`.
- Nunca faça commit de segredos ou credenciais — use `.env.example` e GitHub Secrets.
