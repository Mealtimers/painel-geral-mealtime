# Painel Geral — Contexto para Claude Code

Hub central Meal Time com SSO. Node puro (ESM), sem framework. `server.js` + `public/`.

## Produção (Railway)
- Projeto: `painel-geral-mealtime` (113c28dc-4067-413c-a0d9-b2dbe75ab270)
- Serviço: painel-geral-mealtime (b03bc431-56ac-4c1b-945d-deab9ae0e18b), env production
- Deploy: automático via push pro GitHub (Mealtimers/painel-geral-mealtime, branch main)
- URLs: https://painel-geral-mealtime-production.up.railway.app e painel.mealtime.com.br

## Autenticação — ATENÇÃO
- SSO: o Painel injeta `sso_token` nos links dos apps internos (JWT_SECRET compartilhado
  entre TODOS os apps desde 12/07/2026 — não alterar isoladamente!).
- ⚠️ Senhas de usuários são hasheadas com `sha256(senha + JWT_SECRET)` — TROCAR o
  JWT_SECRET INVALIDA TODAS AS SENHAS salvas (Supabase core.users). Incidente em
  12/07/2026, resolvido via fluxo "esqueci minha senha". Se um dia rotacionar o JWT,
  os usuários precisarão resetar senha por email.
- Emails (recuperação): Brevo API (BREVO_API_KEY) — SMTP Gmail NÃO funciona no
  Railway (porta bloqueada, connection timeout).
- Usuários: cache em arquivo + fonte da verdade no Supabase core.users
  (o Supabase SOBRESCREVE o cache no boot).

## Convenções
- Só o admin (Talison) acessa o Painel. Apps irmãos: ver inventário em
  ~/PROJETOS GERAL - MEAL TIME/INVENTARIO-RAILWAY-MEALTIME.md

---

<!-- SEGUNDO-CEREBRO:INICIO — não editar manualmente -->
## 🧠 Segundo Cérebro — memória de longo prazo (OBRIGATÓRIO)

Cofre: `~/Documents/Segundo Cérebro`

O Talison **nunca** vai pedir para consultar ou registrar nele. É comportamento
padrão, automático, em toda tarefa, sem exceção.

### ANTES de qualquer tarefa
1. Ler `000 — Índice Mestre.md` e `04 Preferências/_Índice - Preferências.md`
   (este vale sempre, em qualquer tarefa).
2. Ler o índice da categoria ligada ao tema e a nota deste projeto em `01 Projetos/`.
3. Abrir **só** as notas que os índices apontarem como relacionadas — inclusive de
   **outros projetos**. Nunca ler o cofre inteiro.
4. Aplicar sem fazer o Talison repetir o que já explicou antes.
5. **Conflito:** se o pedido de agora contraria preferência ou decisão registrada,
   **avisar antes de executar** e esperar confirmação. Nunca sobrescrever calado.
   Se ele confirmar a mudança, **atualizar a nota antiga** (com histórico), não criar
   nota nova.

### DEPOIS de qualquer entrega
Registrar, sem esperar pedido:

| O que aconteceu | Onde |
|---|---|
| Padrão que funcionou / algo rejeitado (com o motivo) | `03 Padrões/` |
| Decisão + raciocínio + alternativas descartadas | `02 Decisões/` |
| Preferência do Talison (atualizar se mudou de ideia) | `04 Preferências/` |
| Status/contexto do projeto | `01 Projetos/` |
| Stack nova ou trocada | `05 Stack/` |
| Lição que serve para outros projetos | `06 Aprendizados/` |
| Marca, produto, operação, comercial | `07 Negócio/` |

Depois: atualizar o índice da categoria, o campo `atualizado` e os links internos.

### Regras
- **Nunca duplicar.** Se a nota existe, atualize.
- **Escreva o porquê**, não só o quê.
- **Nunca** gravar segredo: senha, token, chave de API, `.env`, dado de cliente.
  Referencie pelo nome da variável, nunca pelo valor.
- Português.

Protocolo completo: `~/Documents/Segundo Cérebro/00 Sistema/Protocolo do Segundo Cérebro.md`

> Os hooks em `.claude/settings.json` injetam os índices no início da sessão e
> cobram o registro ao encerrar. Este bloco é a instrução; os hooks são a garantia.
<!-- SEGUNDO-CEREBRO:FIM -->
