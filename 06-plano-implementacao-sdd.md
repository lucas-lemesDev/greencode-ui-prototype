# 06 — Plano de Implementação (Sprints SDD para `greencode-web`)

Plano incremental para construção do frontend **Greencode Web UI** em repositório/pasta separada (`greencode-web/`), mantendo compatibilidade multiplataforma (**Windows 10+** e **Ubuntu Linux 24.04+**) e integração com `greencode-server` (`AV3`).

---

## Pré-requisitos do Backend (`AV3`)

1. Subir PostgreSQL, Redis e API (`docker compose up -d` ou `npm run dev` em `AV3/`).
2. Garantir no `.env` do servidor que `CORS_ORIGINS` inclua a URL do Vite (ex.: `http://localhost:5173`) em ambiente de homologação/produção (em `development`, `*` já é aceito).
3. Validar seed inicial: usuário `admin` / `Greencode#Dev2026`.

---

## Fase 1 — Fundação, Design System e Transporte HTTP

**Objetivo:** Subir esqueleto Vite + React + TypeScript + Tailwind + shadcn/ui + clientes segregados.

- [ ] Criar projeto `greencode-web` (`npm create vite@latest greencode-web -- --template react-ts`).
- [ ] Instalar dependências base: `tailwindcss`, `lucide-react`, `react-router-dom`, `@tanstack/react-query`, `react-hook-form`, `@hookform/resolvers`, `zod`, `recharts`, componentes `shadcn/ui` (`button`, `dialog`, `input`, `select`, `table`, `badge`, `tabs`, `sonner`).
- [ ] Configurar variáveis CSS de tokens do [02-design-system-e-tokens.md](./02-design-system-e-tokens.md) (`Inter` + `JetBrains Mono` + `tabular-nums`).
- [ ] Implementar `internalClient` (Bearer JWT) e `publicClient` (`x-api-key`) com normalização do envelope `{ data, message, meta }` e erro `{ statusCode, error, message, details }`.
- [ ] Implementar `src/lib/auth/rbac.ts` espelhando `GRUPOS_DE_ACESSO` de `AV3/src/security/roles.ts` + `<RoleGuard>`.
- [ ] Implementar validadores client-side em `src/lib/validators/` (`cnpj.ts`, `senha.ts`, `equipamento.ts`).

**Critério de Aceite da Fase 1:** Login, logout com revogação real, redirecionamento adaptativo por papel (`OPERADOR_CADASTRO` -> `/app/lotes`; demais -> `/app/dashboard`) e proteção de rotas `403`.

---

## Fase 2 — Core Operacional (Dashboard, Organizações, Contratos e Lotes)

**Objetivo:** Entregar o backoffice de recebimento, cadastros e gestão contratual.

- [ ] Tela `/app/dashboard` (`GET /internal/relatorios/status` + seletor `/internal/relatorios/organizacao/:id` + gráfico Recharts clicável).
- [ ] CRUD de Organizações (`/app/organizacoes`) com validação de dígitos do CNPJ e desativação.
- [ ] Detalhe da Organização + Contrato Vigente (`/app/organizacoes/:id`: criar, renovar, encerrar).
- [ ] Listagem paginada e filtros de Lotes (`/app/lotes`) + Modal Criar Lote (tratamento `409` de NF duplicada).
- [ ] Detalhe do Lote (`/app/lotes/:id`) com stepper de status, transição guiada (`PATCH /lotes/:id/status`), edição e exclusão condicional (`RECEBIDO` e vazio).

**Critério de Aceite da Fase 2:** Fluxo completo de criação de organização → contrato → lote → transição para `EM_TRIAGEM` e validação de bloqueio de `TRIAGEM_CONCLUIDA` quando há itens pendentes.

---

## Fase 3 — Equipamentos, Triagem, Concorrência Otimista e Administração

**Objetivo:** Completar a operação no galpão e o painel administrativo.

- [ ] Listagem de Equipamentos (`/app/equipamentos`) com filtros + campo de busca por código de barras (`GC-...`) ou UUID (`GET /equipamentos/rastrear/:identificador`).
- [ ] Detalhe do Equipamento (`/app/equipamentos/:identificador`) com `BarcodeChip` copiável e timeline de `Movimentacao`.
- [ ] Modal **Movimentar** com proteção visual da trava de desmonte (`EM_TRIAGEM` obrigatória) e `<OptimisticConflictAlert>` para `409 Conflict` (`version`).
- [ ] Modal **Alterar Estado Físico** com exigência dinâmica de `justificativa` ao rebaixar `>= 2` níveis + tratamento `409`.
- [ ] Tela `/app/usuarios` (`ADMINISTRADOR` only: criar, editar `PUT /usuarios/:id`, remover protegendo último admin) + `/app/perfil` (`PATCH /usuarios/me/senha`).
- [ ] Tela `/app/api-keys` (`ADMINISTRADOR` only: criar com escopos, exibir `rawKey` uma única vez, copiar, revogar).

**Critério de Aceite da Fase 3:** Simulação de conflito `409` entre duas abas no mesmo equipamento resolvendo via botão *"Recarregar versão atual"*, e geração de API Key com revelação única.

---

## Fase 4 — Portal B2B, Analytics (OLS/RUL) e Relatórios Assíncronos BullMQ

**Objetivo:** Entregar inteligência estatística e integração B2B completa.

- [ ] Shell `/b2b` com barra de conexão `x-api-key` (sessionStorage), exibição de escopos ausentes (`403`) e rate limit (`429`).
- [ ] Aba **Rastreabilidade B2B** (`/public/rastreabilidade/:codigoBarras`).
- [ ] Aba **Analytics**:
  - Eficiência Operacional (KPIs + 2 gráficos Recharts `gargalosPorPeriodo` e `gargalosPorOperador`).
  - Rentabilidade Estimada (KPIs + gráfico + tabela detalhada).
  - Predição RUL (OLS) com plotagem da reta `y = slope * x + intercept` vs linha limite `y = 10` e tratamento explicativo do erro `400` por amostra insuficiente.
- [ ] Aba **Relatórios BullMQ**: solicitação (`202 Accepted`), persistência local de `jobId`s da sessão, polling automático `3s` em `PENDING`/`PROCESSING`, tratamento de `FAILED` (`errorReason`) e download via `fetch` + `Blob`.
- [ ] *(Opcional após `SPEC-005`)* Conectar `/app/analytics` às rotas JWT `/api/v1/internal/analytics/*` reutilizando os mesmos componentes visuais.

---

## Fase 5 — Qualidade, Testes Automatizados e Empacotamento Multiplataforma

- [ ] **Testes Unitários (Vitest):** validadores (`cnpj`, `senha`, rebaixamento), helpers RBAC e parser de erros.
- [ ] **Testes de Componente/Integração (Vitest + Testing Library + MSW):** fluxos de login por papel, modal 409, justificativa 2+, modal `rawKey` única e polling BullMQ.
- [ ] **E2E (Playwright — opcional/recomendado):** jornada completa contra o `greencode-server` + PostgreSQL + Redis.
- [ ] **Build & Docker:** `Dockerfile` multi-stage (Node 22 + Nginx com fallback SPA `try_files $uri /index.html`), sem comandos específicos de shell POSIX/PowerShell nos scripts do `package.json`.
