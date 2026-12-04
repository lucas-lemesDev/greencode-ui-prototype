# 01 — Arquitetura de Informação, Rotas e Fluxos

Este documento define a organização estrutural da aplicação **Greencode Web UI**, refletindo a segregação física e lógica definida na `AV3/specs/constitution.md` (Artigo 2) e em `AV3/src/app.ts`.

---

## 1. Topologia Dual-Mode

A aplicação opera em **dois contextos isolados de autenticação e transporte HTTP**, compartilhando o mesmo Design System:

1. **Backoffice Operacional Interno (`/app/*`)**
   - **Autenticação:** JWT Bearer (`Authorization: Bearer <token>`), obtido em `POST /api/v1/internal/auth/login` e revogado no PostgreSQL em `POST /api/v1/internal/auth/logout`.
   - **Autorização:** RBAC baseado em `PapelUsuario` (`ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO`, `AUDITOR`), espelhando `GRUPOS_DE_ACESSO` de `AV3/src/security/roles.ts`.
   - **Domínios:** Painel Geral, Organizações & Contratos, Lotes, Equipamentos & Rastreamento, Usuários e Gestão de API Keys (plus Analytics Interno após extensão SDD).

2. **Portal B2B & Consulta Pública (`/b2b/*`)**
   - **Autenticação:** Header `x-api-key` (`gc_live_...`), validado via SHA-256 e escopos granulares no backend (`read:traceability`, `read:analytics`, `read:reports`, `write:lots`).
   - **Domínios:** Rastreabilidade por código de barras (`GET /api/v1/public/rastreabilidade/:codigoBarras`), Analytics Estatístico & RUL (`GET /api/v1/public/analytics/*`) e Central de Relatórios Assíncronos BullMQ (`POST/GET /api/v1/public/reports`).
   - **Acesso Dual:** Pode ser acessado diretamente pela tela de `/login` (para parceiros externos) ou via **Alternador de Contexto** no cabeçalho do Backoffice (útil para administradores testando uma API Key recém-gerada ou antes da implementação de `/internal/analytics/*`).

---

## 2. Mapa de Rotas e Home Adaptativa por Papel

```mermaid
flowchart TD
    Root["/ (Raiz)"] --> CheckAuth{"Sessão JWT ativa?"}
    CheckAuth -- Não --> Login["/login (Entrada Dual-Mode)"]
    Login -->|Acesso Parceiro B2B| B2B["/b2b (Portal B2B x-api-key)"]
    CheckAuth -- Sim --> RoleRouter{"Papel do Usuário"}

    RoleRouter -->|ADMINISTRADOR / GESTOR_ALMOXARIFADO / AUDITOR| Dash["/app/dashboard"]
    RoleRouter -->|OPERADOR_CADASTRO| Lotes["/app/lotes"]

    Dash --> Orgs["/app/organizacoes"]
    Dash --> Lotes
    Dash --> Equips["/app/equipamentos"]
    Dash --> AnalyticsInt["/app/analytics (SDD / Híbrido)"]
    Dash --> Users["/app/usuarios (ADMIN)"]
    Dash --> Keys["/app/api-keys (ADMIN)"]
    Dash --> Profile["/app/perfil (Minha Senha)"]
```

### Tabela Completa de Rotas da SPA

| Rota SPA | Contexto | Papéis / Escopo Permitido | Comportamento |
| --- | --- | --- | --- |
| `/` | Público | Todos | Redireciona para a Home Adaptativa (se autenticado) ou `/login`. |
| `/login` | Público | Anônimo | Autenticação JWT interna (`POST /api/v1/internal/auth/login`) + card de atalho para `/b2b`. |
| `/app/dashboard` | Interno | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR` | KPIs globais (`GET /relatorios/status`), distribuição por `StatusRastreamento` e filtro por organização (`GET /relatorios/organizacao/:id`). |
| `/app/organizacoes` | Interno | Todos os 4 papéis (leitura); `ADMINISTRADOR`, `OPERADOR_CADASTRO` (escrita) | Lista paginada/filtrada, criação, edição e desativação de organizações. |
| `/app/organizacoes/:id` | Interno | Todos os 4 papéis (leitura); `ADMINISTRADOR`, `OPERADOR_CADASTRO` (contratos) | Detalhes da organização + seção de **Contrato Vigente** (criar, renovar, encerrar). |
| `/app/lotes` | Interno | Todos os 4 papéis (leitura); `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO` (escrita) | Lista paginada de lotes com filtros (`organizacaoId`, `status`, período) e criação de lote. |
| `/app/lotes/:id` | Interno | Todos os 4 papéis (leitura); `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO` (transição/edição) | Detalhe do lote, barra de progresso do ciclo de vida, edição, exclusão (se `RECEBIDO` e vazio) e tabela de equipamentos do lote. |
| `/app/equipamentos` | Interno | Todos os 4 papéis (leitura); `ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO` (escrita) | Lista paginada (`loteId`, `tipo`, `statusRastreamento`), busca rápida por ID ou `codigoBarrasInterno`, cadastro e ações em modal. |
| `/app/equipamentos/:identificador` | Interno | Todos os 4 papéis | Visão de rastreabilidade detalhada (`GET /equipamentos/rastrear/:identificador`), linha do tempo de `Movimentacao`, ações de movimentar / alterar estado físico / editar. |
| `/app/analytics` | Interno | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR` | Consome `/api/v1/internal/analytics/*` (após extensão SDD) ou exibe aviso/atalho para consulta no `/b2b` com chave configurada. |
| `/app/usuarios` | Interno | Exclusivo `ADMINISTRADOR` | CRUD de usuários internos (`GET`, `POST`, `PUT`, `DELETE`). |
| `/app/api-keys` | Interno | Exclusivo `ADMINISTRADOR` | Listagem, criação (exibindo `rawKey` uma única vez) e revogação de API Keys B2B. |
| `/app/perfil` | Interno | Todos os 4 papéis | Dados da sessão atual + troca da própria senha (`PATCH /api/v1/internal/usuarios/me/senha`). |
| `/b2b` | Portal B2B | Qualquer visitante com `x-api-key` | Shell B2B com barra de conexão `x-api-key` e abas: **Rastreabilidade**, **Analytics (Eficiência, Rentabilidade, RUL)** e **Relatórios BullMQ**. |
| `/403` | Interno | Autenticado | Tela amigável de acesso negado com botão de retorno para a Home do papel atual. |

> **Por que Home Adaptativa é obrigatória?**
> Em `AV3/src/security/roles.ts`, `GRUPOS_DE_ACESSO.RELATORIOS` inclui apenas `[ADMINISTRADOR, GESTOR_ALMOXARIFADO, AUDITOR]`. Se um `OPERADOR_CADASTRO` fosse redirecionado para `/app/dashboard` após o login, a chamada imediata a `GET /api/v1/internal/relatorios/status` falharia com `403 Forbidden`. Por isso, `OPERADOR_CADASTRO` aterrissa diretamente em `/app/lotes`.

---

## 3. Navegação Lateral (Sidebar) por Papel

A sidebar do `InternalShell` usa agrupamento minimalista em 3 seções e **omite** itens sem permissão de rota, além de bloquear acesso direto por URL via `<RoleGuard>`:

| Item de Menu | Rota | `ADMINISTRADOR` | `OPERADOR_CADASTRO` | `GESTOR_ALMOXARIFADO` | `AUDITOR` |
| --- | --- | :-: | :-: | :-: | :-: |
| **Visão Geral** | `/app/dashboard` | ✅ | ❌ | ✅ | ✅ |
| **Organizações & Contratos** | `/app/organizacoes` | ✅ (CRUD) | ✅ (CRUD) | ✅ (Leitura) | ✅ (Leitura) |
| **Lotes** | `/app/lotes` | ✅ (CRUD + Status) | ✅ (Leitura) | ✅ (CRUD + Status) | ✅ (Leitura) |
| **Equipamentos** | `/app/equipamentos` | ✅ (CRUD + Mov.) | ✅ (CRUD + Mov.) | ✅ (CRUD + Mov.) | ✅ (Leitura) |
| **Analytics** | `/app/analytics` | ✅ | ❌ | ✅ | ✅ |
| **Usuários** | `/app/usuarios` | ✅ | ❌ | ❌ | ❌ |
| **Chaves de API (B2B)** | `/app/api-keys` | ✅ | ❌ | ❌ | ❌ |
| **Minha Senha** | `/app/perfil` | ✅ | ✅ | ✅ | ✅ |
| **Abrir Portal B2B** *(atalho externo)* | `/b2b` | ✅ | ✅ | ✅ | ✅ |

---

## 4. Fluxos Críticos Ponta a Ponta

### 4.1 Ciclo de Vida do Lote e Equipamento (Regras `LoteRules` e `EquipamentoRules`)

```mermaid
stateDiagram-v2
    [*] --> RECEBIDO: POST /lotes
    RECEBIDO --> EM_TRIAGEM: 1º Equipamento cadastrado (automático) ou PATCH /status
    EM_TRIAGEM --> TRIAGEM_CONCLUIDA: PATCH /status (exige >=1 equip. e nenhum AGUARDANDO_TRIAGEM)
    TRIAGEM_CONCLUIDA --> ENCAMINHADO: PATCH /status
    ENCAMINHADO --> FINALIZADO: PATCH /status (bloqueia edições)
    FINALIZADO --> [*]
```

**Regras operacionais refletidas nos modais:**
1. **Lote em `RECEBIDO` sem equipamentos:** único estado em que o botão **Excluir Lote** fica habilitado (`LoteRules.exigirPodeExcluir`).
2. **Transição para `TRIAGEM_CONCLUIDA`:** se o lote ainda tiver equipamentos em `AGUARDANDO_TRIAGEM` ou zero equipamentos, a UI exibe um alerta inline listando quantos itens ainda aguardam triagem antes de liberar o botão (e também trata o `400` caso ocorra em concorrência).
3. **Lote `TRIAGEM_CONCLUIDA`, `ENCAMINHADO` ou `FINALIZADO`:** botão **+ Novo Equipamento** no detalhe do lote fica desabilitado com tooltip explicando `LoteRules.exigirLoteAbertoParaEquipamentos`.
4. **Lote `FINALIZADO`:** edição de transportadora/observações também fica bloqueada (`LoteRules.exigirPodeEditar`).

### 4.2 Movimentação e Alteração de Estado Físico com Concorrência Otimista (`409`)

```mermaid
sequenceDiagram
    participant U as Operador
    participant UI as Modal Equipamento
    participant API as Greencode API
    U->>UI: Abre modal "Movimentar" (version=3 carregada)
    Note over UI: Se destino for AGUARDANDO_DESMONTE ou EM_DESMONTE,<br/>exige status atual == EM_TRIAGEM
    U->>UI: Preenche destino, responsável, observação e confirma
    UI->>API: PATCH /equipamentos/:id/movimentar { ..., version: 3 }
    alt Sucesso (200)
        API-->>UI: { equipamentoAtualizado (version=4), movimentacao }
        UI->>UI: Invalida caches TanStack Query (lista, detalhe, lote) + toast sucesso
    else Conflito de Versão (409)
        API-->>UI: 409 Conflict (outro operador alterou antes)
        UI->>UI: Exibe banner de conflito no modal + botão "Recarregar dados atuais"
        U->>UI: Clica em Recarregar -> busca versão atual e reaplica ou revisa
    end
```

### 4.3 Gestão de API Keys (`ADMINISTRADOR`) -> Uso no Portal B2B

1. No menu `/app/api-keys`, o administrador clica em **Gerar Nova Chave**, informa `partnerName`, marca escopos (`read:traceability`, `read:analytics`, `read:reports`, `write:lots`), define `rateLimit` (padrão `100`, intervalo `1..10000`) e opcionalmente `expiresAt`.
2. Após `201 Created`, a API retorna `rawKey` (`gc_live_...`) **uma única vez**.
3. A UI abre imediatamente o **Modal de Revelação Única** com:
   - Campo somente leitura com botão **Copiar Chave** e feedback visual;
   - Alerta explícito de que o segredo não é armazenado em texto plano no banco (`keyPrefix` + SHA-256) e não poderá ser recuperado após fechar o modal;
   - Checkbox de confirmação *"Confirmo que copiei e armazenei a chave com segurança"* antes de habilitar o fechamento acidental (com botão explícito "Fechar").

### 4.4 Exportação Assíncrona de Relatórios BullMQ (Portal B2B)

```mermaid
sequenceDiagram
    participant P as Parceiro B2B
    participant UI as Central de Relatórios (/b2b)
    participant API as POST/GET /public/reports
    participant Q as Redis / BullMQ Worker
    P->>UI: Seleciona reportType (EFFICIENCY/PROFITABILITY/RUL/TRACEABILITY), formato (CSV/JSON) e filtros
    UI->>API: POST /api/v1/public/reports (header x-api-key)
    API-->>UI: 202 Accepted { jobId, status: "PENDING" }
    UI->>UI: Salva jobId no histórico da sessão (localStorage por keyPrefix) e inicia polling (3s)
    loop Enquanto status == PENDING ou PROCESSING (máx 60 tentativas / backoff)
        UI->>API: GET /api/v1/public/reports/:id
        API-->>UI: 200 { status, filePath, errorReason, completedAt }
    end
    alt status == COMPLETED
        UI->>UI: Para polling e libera botão "Baixar CSV/JSON" (?download=true via fetch Blob)
    else status == FAILED
        UI->>UI: Para polling e exibe badge FAILED + errorReason retornado pelo Worker
    end
```

> **Importante para Download Autenticado:** O download (`GET /api/v1/public/reports/:id?download=true`) **exige o header `x-api-key`**. Portanto, um `<a href="...">` simples não funcionaria! A UI deve executar `fetch(..., { headers: { 'x-api-key': key } })`, ler o `Blob` retornado e disparar o download programático via `URL.createObjectURL(blob)` usando o nome `report-<tipo>-<id>.<ext>`.
