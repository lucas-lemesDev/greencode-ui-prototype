# 04 — Integração API, Matriz RBAC, Erros e Validadores

Contrato completo de integração entre o **Greencode Web UI** e o backend `greencode-server` (`AV3`, Fastify 5 + Zod 4). Todos os endpoints, prefixos, campos e comportamentos abaixo foram verificados diretamente no código-fonte de `AV3/src/`.

---

## 1. Convenções de Transporte e Segregação de Clientes

O frontend mantém **dois clientes HTTP independentes** para evitar mistura acidental de credenciais:

| Cliente | Base URL | Autenticação | Uso |
| --- | --- | --- | --- |
| `internalClient` | `${VITE_API_BASE_URL}/api/v1` | `Authorization: Bearer <jwt>` (para rotas `/internal/*`) | Backoffice Interno + `/health` |
| `publicClient` | `${VITE_API_BASE_URL}/api/v1/public` | `x-api-key: <rawKey>` (armazenada apenas em `sessionStorage`) | Portal B2B e Sandbox |

> **CORS Verificado (`AV3/src/app.ts`):** `allowedHeaders` já inclui `Content-Type`, `Authorization`, `X-Requested-With`, `x-api-key` e `X-API-Key`, com `credentials: true`. Em produção, `CORS_ORIGINS` no `.env` do servidor deve listar explicitamente a origem do frontend (ex.: `https://app.greencode.local`).

### Envelope Padrão de Resposta e Erro
- **Sucesso:** `{ data: T, message?: string, meta?: { total, page, limit, totalPages } | Record<string, unknown> }`
- **Download de Relatório (`GET /public/reports/:id?download=true`):** Exceção ao envelope — retorna stream bruto (`text/csv; charset=utf-8` ou `application/json; charset=utf-8`) com header `Content-Disposition: attachment; filename="report-<tipo>-<id>.<ext>"`.
- **Erro (`AV3/src/errors/error-handler.ts`):**
  ```json
  {
    "statusCode": 400,
    "error": "Bad Request",
    "message": "Dados da requisição inválidos.",
    "details": [{ "local": "body", "campo": "cnpj", "mensagem": "Campo obrigatório." }]
  }
  ```

---

## 2. Inventário Completo de Endpoints

### 2.1 Sistema e Autenticação Interna (`/api/v1`)

| Método | Rota | Auth / Papéis | Payload / Query | Resposta |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/health` | Público | — | `{ status: 'ok', uptime, timestamp }` |
| `POST` | `/api/v1/internal/auth/login` | Público (rate limit login) | `{ usuario, senha }` | `{ token, usuario, papel }` |
| `POST` | `/api/v1/internal/auth/logout` | Bearer JWT (todos) | — | `{ data: null }` (revoga `jti` no Postgres) |

### 2.2 Operação Interna (`/api/v1/internal/*`)

| Módulo | Método e Rota | Papéis Permitidos (`roles.ts`) | Notas Críticas de Contrato |
| --- | --- | --- | --- |
| **Usuários** | `PATCH /usuarios/me/senha` | Todos autenticados | `{ senhaAtual, novaSenha }` |
| | `GET /usuarios` | `ADMINISTRADOR` | Query: `page, limit, papel?` |
| | `POST /usuarios` | `ADMINISTRADOR` | `{ usuario, senhaPlana, papel }` |
| | `PUT /usuarios/:id` | `ADMINISTRADOR` | `{ usuario?, senha?, papel? }` (mín. 1 campo) |
| | `DELETE /usuarios/:id` | `ADMINISTRADOR` | Protege último `ADMINISTRADOR` (400) |
| **Organizações** | `GET /organizacoes` | Todos autenticados | Query: `page, limit, ativo?, cnpj?, razaoSocial?` |
| | `GET /organizacoes/:id` | Todos autenticados | Inclui `contratoVigente` |
| | `POST /organizacoes` | `ADMINISTRADOR`, `OPERADOR_CADASTRO` | `{ razaoSocial, cnpj, inscricaoEstadual?, enderecoCompleto, telefone, email }` |
| | `PATCH /organizacoes/:id` | `ADMINISTRADOR`, `OPERADOR_CADASTRO` | `{ razaoSocial?, enderecoCompleto?, telefone?, email? }` |
| | `PATCH /organizacoes/:id/desativar` | `ADMINISTRADOR`, `OPERADOR_CADASTRO` | Sem body |
| **Contratos** | `GET /organizacoes/:id/contrato` | Todos autenticados | Retorna contrato vigente ou 404 |
| | `POST /organizacoes/:id/contrato` | `ADMINISTRADOR`, `OPERADOR_CADASTRO` | `{ dataAssinatura, dataVencimento, clausulas[], valorMensal, renovacaoAutomatica }` |
| | `PATCH /organizacoes/:id/contrato/renovar` | `ADMINISTRADOR`, `OPERADOR_CADASTRO` | `{ novoVencimento }` |
| | `DELETE /organizacoes/:id/contrato` | `ADMINISTRADOR`, `OPERADOR_CADASTRO` | Encerra contrato vigente |
| **Lotes** | `GET /lotes` | Todos autenticados | Query: `page, limit, organizacaoId?, status?, dataEntradaInicio?, dataEntradaFim?` |
| | `GET /lotes/:id` | Todos autenticados | Retorna lote + `organizacao` + `equipamentos[]` |
| | `POST /lotes` | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO` | `{ organizacaoId, notaFiscal, transportadora, observacoes?, dataEntrada? }` |
| | `PATCH /lotes/:id/status` | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO` | `{ status }` (máquina de estados linear) |
| | `PATCH /lotes/:id` | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO` | `{ transportadora?, observacoes? }` (bloqueado se `FINALIZADO`) |
| | `DELETE /lotes/:id` | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO` | Só `RECEBIDO` e sem equipamentos |
| **Equipamentos** | `GET /equipamentos` | Todos autenticados | Query: `page, limit, loteId?, tipo?, statusRastreamento?` |
| | `GET /equipamentos/rastrear/:identificador` | Todos autenticados | Aceita UUID ou `codigoBarrasInterno` (`GC-...`) |
| | `POST /equipamentos` | `ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO` | `{ loteId, tipo, marca, modelo, anoFabricacao, estadoFisico, pesoQuilogramas }` |
| | `PATCH /equipamentos/:id/movimentar` | `ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO` | `{ novoStatus, origem, destino, responsavel, observacao?, version }` |
| | `PATCH /equipamentos/:id/estado-fisico` | `ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO` | `{ novoEstado, justificativa?, version }` |
| | `PATCH /equipamentos/:id` | `ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO` | `{ marca?, modelo?, anoFabricacao?, pesoQuilogramas? }` |
| | `DELETE /equipamentos/:id` | `ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO` | Só `AGUARDANDO_TRIAGEM`, lote aberto e 0 movimentações |
| **Relatórios Internos** | `GET /relatorios/status` | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR` | `{ resumoGeral, equipamentosPorStatus }` |
| | `GET /relatorios/organizacao/:id` | `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR` | `{ organizacao, metricas }` |
| **API Keys** | `GET /api-keys` | `ADMINISTRADOR` | Lista metadados (`keyPrefix`, sem `rawKey`) |
| | `POST /api-keys` | `ADMINISTRADOR` | `{ partnerName, scopes[], rateLimit?, expiresAt? }` -> retorna `rawKey` |
| | `DELETE /api-keys/:id` | `ADMINISTRADOR` | Revoga chave (`isActive = false`) |

### 2.3 API Pública B2B (`/api/v1/public/*`)

| Método e Rota | Escopo Exigido | Parâmetros / Body | Resposta Principal |
| --- | --- | --- | --- |
| `GET /rastreabilidade/:codigoBarras` | `read:traceability` | Param `codigoBarras` | Ficha técnica + `historicoMovimentacoes[]` |
| `GET /analytics/eficiencia` | `read:analytics` | Query `periodo?` (`YYYY-MM`) | `tempoMedioHoras`, `medianaHoras`, `desvioPadraoHoras`, `gargalosPorPeriodo[]`, `gargalosPorOperador[]` |
| `GET /analytics/rentabilidade` | `read:analytics` | — | Array agrupado (`estadoFisico`, `marca`, `modelo`, `valorTotalEstimado`, `valorMedioEstimado`, etc.) + `meta` |
| `GET /analytics/rul` | `read:analytics` | Query `tipoEquipamento`, `marca`, `modelo` | `slope`, `intercept`, `idadeAtualMediaDias`, `indiceSaudeMedioAtual`, `estimatedDaysLeft`, `predictedEndDate` |
| `POST /reports` | `read:reports` | `{ reportType, format, filters? }` | `202 Accepted`: `{ jobId, id, status: 'PENDING', ... }` |
| `GET /reports/:id` | `read:reports` | Query `download?` (`true`/`false`) | JSON de status (`PENDING`/`PROCESSING`/`COMPLETED`/`FAILED`) ou download CSV/JSON |

---

## 3. Pontos de Atenção e Discrepâncias Encontradas na Auditoria

1. **`PUT /usuarios/:id` vs `docs/autenticacao.md`:** A documentação antiga cita que não-administradores poderiam chamar `PUT /usuarios/:id` para alterar a própria senha, porém `AV3/src/routes/usuario.ts` aplica `onRequest: apenasAdministradores` nessa rota. **Decisão:** A UI utiliza exclusivamente `PATCH /api/v1/internal/usuarios/me/senha` para troca de senha própria em `/app/perfil`, e restringe `PUT /usuarios/:id` ao painel `/app/usuarios` do `ADMINISTRADOR`.
2. **`telefone` em Organização (`AV3/src/schemas/organizacao.schema.ts` vs `schema.prisma`):** O schema Zod permite `telefone` opcional na criação, enquanto o Prisma define `telefone String` obrigatório. **Decisão:** O schema Zod espelhado no formulário do frontend exige `telefone` como obrigatório no cadastro.
3. **Ausência de `GET /api/v1/internal/auth/me`:** O token JWT emitido contém `{ sub, usuario, papel, jti, iat, exp }`. Até a criação da rota `/me` via SDD, o frontend armazena `{ usuario, papel }` retornados no login e valida `exp` localmente + trata `401` globalmente caso o token seja revogado no backend.
4. **Analytics e Relatórios Assíncronos no Backoffice Interno:** Atualmente apenas em `/api/v1/public/*` (`x-api-key`). **Decisão:** Implementado plano Híbrido Pragmático documentado em [05-sdd-extensoes-backend.md](./05-sdd-extensoes-backend.md).
5. **Escopo `write:lots`:** Presente em `ESCOPOS_API_KEY` (`api-key.service.ts`), mas sem rota pública de criação de lotes registrada até o momento. Exibido no formulário de API Keys com badge informativo *"Escopo reservado"*.

---

## 4. Matriz de Tratamento de Erros HTTP

| Status | Significado no Domínio | Comportamento na UI |
| :-: | --- | --- |
| `400` | Validação Zod (`details[]`) ou `RegraDeNegocioError` | Mapeia `details[].campo` para erros inline nos inputs do formulário; mensagens de regra sem `campo` aparecem em alerta no topo do modal (ou card explicativo no caso de RUL sem tendência de degradação). |
| `401` | JWT expirado/revogado ou `x-api-key` inválida/expirada/revogada | No `internalClient`: limpa sessão local e redireciona para `/login` com aviso *"Sessão expirada"*. No `publicClient`: destaca erro na barra de conexão da `x-api-key`. |
| `403` | Papel RBAC ou escopo de API Key insuficiente | No Backoffice: redireciona/exibe aviso de permissão insuficiente. No B2B: identifica o escopo ausente necessário para aquela aba. |
| `404` | Entidade inexistente ou `ReportJob` de outra `ApiKey` | Exibe `EmptyState` amigável com botão de voltar ou limpar filtro. |
| `409` | Duplicidade (CNPJ, usuário, NF no lote) ou **Optimistic Locking (`version`)** | Se for duplicidade em cadastro, marca o campo correspondente (`cnpj`, `usuario`, `notaFiscal`). Se for `version` em equipamento/lote, ativa `<OptimisticConflictAlert>` com botão **"Recarregar versão atual"**. |
| `429` | Rate limit excedido (login, global ou por `apiKey.id`) | Pausa temporariamente polling automático de BullMQ se ativo e exibe toast com o tempo informado na mensagem (`context.after`). |
| `500` / `503` | Falha interna ou banco/Redis indisponível | Banner não-destrutivo com opção **"Tentar novamente"** e verificação do `/api/v1/health`. |

---

## 5. Validadores Client-Side Espelhados (Zod 4)

O diretório `src/lib/validators/` da UI espelha exatamente as regras de `AV3/src/domain/validators/`:
- **CNPJ (`cnpj.ts`):** Remove máscara (`\D`), exige 14 dígitos, rejeita sequência repetida e calcula os 2 dígitos verificadores módulo 11 antes mesmo do `POST /organizacoes`.
- **Política de Senha (`senha.ts`):** Mínimo 8 caracteres, máximo 72 bytes UTF-8 (`TextEncoder`), ≥1 maiúscula (`\p{Lu}`), ≥1 minúscula (`\p{Ll}`), ≥1 dígito (`\p{Nd}`), ≥1 símbolo, não conter o nome de usuário (`>= 3` chars) e bloquear as 25 senhas comuns conhecidas — aplicada **somente** em criação/edição de usuário e troca de senha, **nunca** no formulário de login.
- **Rebaixamento Físico (`equipamento.rules.ts`):** Escala `NOVO(6)..INSERVIVEL(0)`; diferença `>= 2` obriga `justificativa` não vazia no formulário.
- **Ano de Fabricação e Peso:** `1900 <= anoFabricacao <= new Date().getFullYear()` e `pesoQuilogramas > 0`.
