# 05 — Rascunho SDD: Extensões Leves de Backend para UI

Seguindo o fluxo obrigatório **Spec-Driven Development (SDD)** de `AV3/GEMINI.md` e `AV3/specs/constitution.md`, este documento traz o rascunho pronto da especificação de extensões mínimas no `greencode-server` para suportar o modelo **Híbrido Pragmático** sem expor chaves `x-api-key` no navegador dos usuários internos.

> **Status:** Rascunho de planejamento fora do repositório `AV3`. Quando aprovado, copiar para `AV3/specs/005-endpoints-suporte-ui/` com `spec.md`, `plan.md` e `tasks.md`.

---

## `SPEC-005` (Proposta): Endpoints Internos de Analytics, Sessão `/auth/me` e Listagem de Jobs

- **Motivação:**
  1. Permitir que `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO` e `AUDITOR` visualizem **Eficiência**, **Rentabilidade** e **RUL (OLS)** no Backoffice (`/app/analytics`) autenticados exclusivamente por JWT, reutilizando diretamente `AnalyticsService` sem violar a fronteira de segurança das `ApiKey` B2B.
  2. Permitir que o Portal B2B e o Backoffice recuperem o histórico de `ReportJob` persistidos no PostgreSQL sem depender apenas de `localStorage`.
  3. Permitir validação de sessão JWT e perfil atualizado via `GET /api/v1/internal/auth/me`.

---

## 1. Endpoints Propostos

### 1.1 Sessão Atual (Todos os papéis autenticados)
- `GET /api/v1/internal/auth/me`
- **Auth:** `app.authenticate` (Bearer JWT, sem restrição de papel).
- **Comportamento:** Consulta `UsuarioRepository.findResumoById(request.user.sub)` e devolve `{ data: { id, usuario, papel, ultimoAcesso, createdAt, updatedAt } }` (401 se usuário não existir mais ou token revogado).

### 1.2 Analytics Interno (Papéis `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR`)
Reutiliza `GRUPOS_DE_ACESSO.RELATORIOS` e exatamente os mesmos métodos puros e serviços de `src/domain/analytics/analytics.service.ts` (zero lógica duplicada — Artigo 1 e Artigo 3 da `constitution.md`):

- `GET /api/v1/internal/analytics/eficiencia?periodo=YYYY-MM`
  - **Response 200:** Mesmo contrato Zod de `eficienciaPublicaResponseSchema`.
- `GET /api/v1/internal/analytics/rentabilidade`
  - **Response 200:** Mesmo contrato Zod de `rentabilidadePublicaResponseSchema` (com `meta`).
- `GET /api/v1/internal/analytics/rul?tipoEquipamento=...&marca=...&modelo=...`
  - **Response 200:** Mesmo contrato Zod de `rulPublicaResponseSchema`.
- `GET /api/v1/internal/analytics/rul/historico` *(opcional — lista predições salvas via `AnalyticsService.consultarPredicoesRul`)*
  - **Response 200:** `envelope(z.array(rulPublicaDataSchema))`.

### 1.3 Listagem de Relatórios Assíncronos B2B
- `GET /api/v1/public/reports`
- **Auth:** `authorizeApiKey('read:reports')` + `publicRateLimiter`.
- **Query:** `page`, `limit` (`paginacaoQuerySchema`), `status?` (`ReportJobStatus`).
- **Regra de Isolamento:** Filtra estritamente por `where: { apiKeyId: request.apiKey!.id }` em `ReportJobRepository`, garantindo que um parceiro nunca enumere jobs de outro parceiro.

---

## 2. Aderência à `AV3/specs/constitution.md`

| Artigo | Verificação |
| --- | --- |
| **Artigo 1 (Camadas)** | Novas rotas em `src/api/routes/internal/` chamam apenas `AnalyticsService`, `UsuarioService` e `ReportJobService`. Nenhuma importação de `@prisma/client` fora de `src/persistence/`. `npm run check:arquitetura` deve permanecer verde. |
| **Artigo 2 (Segregação & OpenAPI)** | Schemas Zod compartilhados entre `/internal/analytics/*` e `/public/analytics/*` (evitando duplicação); Swagger `/docs` atualizado automaticamente com tags `Interno - Analytics` e `Público - Relatórios Assíncronos B2B`. |
| **Artigo 3 (Analytics)** | `AnalyticsService` continua Framework-agnostic e usando `simple-statistics` via `AnalyticsRules`. |
| **Artigo 4 (BullMQ)** | Apenas leitura paginada de `ReportJob` adicionada no `ReportJobRepository`. |

---

## 3. Critérios de Aceite Sugeridos para `SPEC-005`

- [ ] `OPERADOR_CADASTRO` recebe `403 Forbidden` em `/api/v1/internal/analytics/*`.
- [ ] `AUDITOR`, `GESTOR_ALMOXARIFADO` e `ADMINISTRADOR` recebem `200 OK` em `/api/v1/internal/analytics/*`.
- [ ] `GET /api/v1/public/reports` retorna apenas jobs da `ApiKey` autenticada (isolamento cross-tenant testado em integração).
- [ ] `GET /api/v1/internal/auth/me` retorna `401` após `POST /api/v1/internal/auth/logout`.
- [ ] `npx tsc --noEmit && npm run check:arquitetura && npm test && npm run build` passam 100%.
