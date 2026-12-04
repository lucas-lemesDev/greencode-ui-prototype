# 03 — Especificação Funcional de Telas e Modais

Especificação detalhada das telas da SPA **Greencode Web UI** (estilo Stripe / Linear, fluxo clássico de Tabela + Modal, desktop-first com adaptação responsiva para tablets em galpão).

---

## 1. Entrada Dual-Mode (`/login`)

- **Layout:** Tela limpa centralizada (`max-w-[400px]`) sobre canvas `#FAFAFA`, com card branco `1px solid #E4E4E7`, marca discreta **Greencode** e badge de status da API obtido via `GET /api/v1/health` (indicador discreto no rodapé: *API Online* / *Indisponível*).
- **Formulário Interno (JWT):**
  - `usuario` (texto, obrigatório, autofocus)
  - `senha` (input com toggle de visibilidade; sem bloqueio por política de complexidade no login, conforme `AV3/docs/autenticacao.md`)
  - Botão primário verde esmeralda: **Entrar no Backoffice**
  - Tratamento de erro `401` (mensagem genérica *Credenciais inválidas*) e `429` (exibe tempo de espera de brute-force do `RATE_LIMIT_LOGIN_MAX`).
- **Acesso B2B:** Abaixo do card, divisor sutil *"Parceiro B2B ou consulta externa?"* com botão secundário **Acessar Portal B2B (`x-api-key`) → `/b2b`**.
- **Redirecionamento pós-login:**
  - `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR` -> `/app/dashboard`
  - `OPERADOR_CADASTRO` -> `/app/lotes`

---

## 2. Shell Interno (`InternalShell`)

- **Sidebar Esquerda (240px desktop, drawer retrátil `< 1024px` para tablet):**
  - Topo: Logotipo Greencode + indicador de papel atual (`PapelBadge`).
  - Links filtrados pelo RBAC (`src/lib/auth/rbac.ts`).
  - Rodapé da sidebar: Link rápido **Portal B2B (`/b2b`)**, usuário logado (`usuario`), atalho **Alterar Senha (`/app/perfil`)** e botão **Sair** (chama `POST /api/v1/internal/auth/logout` para revogar `jti` no banco antes de limpar o token local).
- **Barra Superior (52px):** Breadcrumb dinâmico, campo compacto de **Rastreio Rápido** (aceita código de barras `GC-...` ou UUID e navega para `/app/equipamentos/:identificador` com `Enter` do leitor USB) e badge de saúde da API.

---

## 3. Visão Geral / Dashboard (`/app/dashboard`)

- **Acesso:** `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR`.
- **Fonte de Dados:** `GET /api/v1/internal/relatorios/status` + seletor opcional de organização (`GET /api/v1/internal/organizacoes` -> `GET /api/v1/internal/relatorios/organizacao/:id`).
- **Composição:**
  1. **Linha de KPIs (3 cards):**
     - `Total de Lotes` (`resumoGeral.totalLotes`)
     - `Total de Equipamentos` (`resumoGeral.totalEquipamentos`)
     - `Peso Total Processado` (`resumoGeral.pesoTotalKg` formatado com `tabular-nums`, ex. `1.240,50 kg`)
  2. **Gráfico de Barras Horizontais (Recharts):** Distribuição de `equipamentosPorStatus` cobrindo os 8 estados de `StatusRastreamento`, clicável para filtrar diretamente `/app/equipamentos?statusRastreamento=...`.
  3. **Card de Métricas por Organização:** Dropdown pesquisável de organizações; ao selecionar, exibe `totalEquipamentos` e `pesoTotalKg` da organização junto ao link para seu detalhe/contrato.

---

## 4. Organizações e Contratos (`/app/organizacoes` e `/app/organizacoes/:id`)

### 4.1 Listagem (`/app/organizacoes`)
- **Filtros:** `razaoSocial`, `cnpj`, `ativo` (`Todos` | `Ativas` | `Inativas`), paginação (`page`, `limit`).
- **Tabela:** Razão Social, CNPJ (formatado `00.000.000/0000-00` em `tabular-nums`), E-mail, Telefone, Status (`Ativa`/`Inativa`), Data de Cadastro, Ações (`Ver Detalhes`, `Editar`, `Desativar`).
- **Ações de Escrita (`ADMINISTRADOR`, `OPERADOR_CADASTRO`):**
  - **Modal Criar Organização (`POST /organizacoes`):** `razaoSocial`, `cnpj` (validação client-side espelhando dígitos verificadores de `validarCNPJ`), `inscricaoEstadual` (opcional), `enderecoCompleto`, `telefone` (opcional no schema Zod, mas requerido no Prisma — tratar como obrigatório no formulário para evitar inconsistência), `email`.
  - **Modal Editar Organização (`PATCH /organizacoes/:id`):** `razaoSocial`, `enderecoCompleto`, `telefone`, `email` (exige ao menos 1 campo alterado).
  - **Confirmação Desativar (`PATCH /organizacoes/:id/desativar`):** Dialog de confirmação informando impacto em novos contratos.

### 4.2 Detalhe & Contrato Vigente (`/app/organizacoes/:id`)
- **Dados Cadastrais + Card Contrato Vigente** (retornado em `GET /organizacoes/:id` e `GET /organizacoes/:id/contrato`):
  - **Sem contrato vigente:** Empty state limpo + botão **+ Vincular Contrato** (habilitado apenas se `organizacao.ativo === true`, conforme `ContratoRules.garantirOrganizacaoAtiva`).
  - **Modal Criar Contrato (`POST /organizacoes/:id/contrato`):** `dataAssinatura`, `dataVencimento` (validação `> dataAssinatura`), `valorMensal` (`> 0`), `renovacaoAutomatica` (checkbox, padrão `true`), lista dinâmica de `clausulas` (`string[]`, mínimo 1 item não vazio).
  - **Com contrato vigente:** Exibe vigência, valor mensal, badge de renovação automática, lista numerada de cláusulas e botões:
    - **Renovar (`PATCH /organizacoes/:id/contrato/renovar`):** Modal simples pedindo `novoVencimento` (validado estritamente `> dataVencimento` atual).
    - **Encerrar (`DELETE /organizacoes/:id/contrato`):** Confirmação destrutiva.

---

## 5. Lotes e Máquina de Estados (`/app/lotes` e `/app/lotes/:id`)

### 5.1 Listagem (`/app/lotes`)
- **Filtros:** `organizacaoId` (select), `status` (`StatusLote`), `dataEntradaInicio`, `dataEntradaFim`, paginação.
- **Tabela:** Nota Fiscal (`tabular-nums`), Organização, Transportadora, Data de Entrada, Total de Equipamentos, Status (`StatusLote` badge), Ações.
- **Modal Criar Lote (`POST /lotes` — `ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`):**
  - `organizacaoId` (select de organizações ativas), `notaFiscal`, `transportadora`, `observacoes` (opcional).
  - *Nota:* `dataEntrada` é opcional (padrão data atual; se preenchida, validar regra dos 90 dias futuros/passados).
  - Erro `409` de Nota Fiscal duplicada na mesma organização exibido inline no campo `notaFiscal`.

### 5.2 Detalhe do Lote (`/app/lotes/:id`)
- **Cabeçalho + Stepper Horizontal (Somente Leitura/Contextual):** Mostra os 5 estágios sequenciais (`RECEBIDO` → `EM_TRIAGEM` → `TRIAGEM_CONCLUIDA` → `ENCAMINHADO` → `FINALIZADO`).
- **Ações de Lote (`ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`):**
  - Botão de **Próximo Status** (`PATCH /lotes/:id/status`) mostrando **apenas** a próxima transição válida da máquina de estados:
    - Se `EM_TRIAGEM -> TRIAGEM_CONCLUIDA` e existirem equipamentos `AGUARDANDO_TRIAGEM` (ou `0` equipamentos), o modal/tooltip informa claramente o impedimento (`LoteRules.exigirCondicoesParaTriagemConcluida`).
  - **Editar Lote (`PATCH /lotes/:id`):** Edita `transportadora` e `observacoes` (desabilitado se `FINALIZADO`).
  - **Excluir Lote (`DELETE /lotes/:id`):** Visível/habilitado apenas se `statusProcessamento === 'RECEBIDO'` e `equipamentos.length === 0`.
- **Tabela de Equipamentos do Lote:** Lista todos os itens vinculados com `codigoBarrasInterno`, tipo, marca/modelo, estado físico, status de rastreamento, `version`, e botão **+ Cadastrar Equipamento** (desabilitado se o lote não estiver em `RECEBIDO` ou `EM_TRIAGEM`; exibe lembrete sutil quando o lote está em `RECEBIDO` de que o 1º equipamento iniciará automaticamente a triagem).

---

## 6. Equipamentos, Movimentação e Rastreabilidade (`/app/equipamentos` e `/app/equipamentos/:identificador`)

### 6.1 Listagem (`/app/equipamentos`)
- **Barra de Busca & Filtros:**
  - Campo de **Rastreio Direto** (digitar ou bipar código `GC-...` ou UUID -> chama `GET /equipamentos/rastrear/:identificador` e abre o detalhe).
  - Filtros de listagem: `loteId`, `tipo` (`TipoEquipamento`), `statusRastreamento` (`StatusRastreamento`).
- **Tabela:** `codigoBarrasInterno` (`BarcodeChip`), Tipo, Marca / Modelo, Ano, Peso (`kg`), Estado Físico (badge + índice de saúde), Status Rastreamento, Versão (`v1`), Ações rápidas (`Movimentar`, `Estado Físico`, `Editar`, `Detalhes`).
- **Permissões de Escrita:** `ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO` (`AUDITOR` vê apenas leitura).

### 6.2 Modais Críticos de Equipamento
1. **Modal Cadastrar Equipamento (`POST /equipamentos`):**
   - `loteId` (select com lotes em `RECEBIDO` ou `EM_TRIAGEM`), `tipo`, `marca`, `modelo`, `anoFabricacao` (`1900..anoAtual`), `estadoFisico`, `pesoQuilogramas` (`> 0`).
2. **Modal Movimentar (`PATCH /equipamentos/:id/movimentar`):**
   - Exibe resumo no topo: `codigoBarrasInterno`, `statusRastreamento` atual e `versão atual (vN)`.
   - Campos: `novoStatus` (sinaliza com aviso se o usuário tentar selecionar `AGUARDANDO_DESMONTE` ou `EM_DESMONTE` sem que o status atual seja `EM_TRIAGEM`), `origem`, `destino`, `responsavel` (pré-preenchido com o nome do usuário logado, editável), `observacao` (opcional).
   - Envia `version` oculta no payload; em `409 Conflict`, exibe `<OptimisticConflictAlert>` no topo do modal com botão **"Recarregar dados atuais"** (que refaz `GET /equipamentos/rastrear/:id`, atualiza status e `version` na tela para o usuário confirmar o reenvio).
3. **Modal Alterar Estado Físico (`PATCH /equipamentos/:id/estado-fisico`):**
   - Mostra escala visual do estado atual -> `novoEstado`.
   - Se a diferença de hierarquia for `>= 2` níveis (ex.: `BOM_ESTADO` -> `DANIFICADO_LEVE`), o campo `justificativa` recebe destaque obrigatório com validação inline.
   - Também envia `version` e possui o mesmo tratamento de `409 Conflict`.
4. **Modal Editar Metadados (`PATCH /equipamentos/:id`) & Excluir (`DELETE /equipamentos/:id`):**
   - Editar altera apenas `marca`, `modelo`, `anoFabricacao`, `pesoQuilogramas` (bloqueado se lote não estiver aberto).
   - Excluir disponível apenas quando `statusRastreamento === 'AGUARDANDO_TRIAGEM'`, lote aberto e zero movimentações.

### 6.3 Detalhe e Timeline (`/app/equipamentos/:identificador`)
- Cartão de cabeçalho com código de barras copiável, vínculo com Lote e Organização, `EstadoFisico`, `pesoQuilogramas`, `version`.
- **Timeline Vertical de Movimentações (`historicoMovimentacao`):** ordem cronológica com `dataHora`, seta `origem → destino`, `responsavel` e `observacao`.

---

## 7. Administração: Usuários (`/app/usuarios`), Perfil (`/app/perfil`) e API Keys (`/app/api-keys`)

### 7.1 Usuários (`/app/usuarios` — Somente `ADMINISTRADOR`)
- **Filtro:** `papel` (`PapelUsuario`), paginação.
- **Tabela:** Usuário, Papel (`PapelBadge`), Último Acesso, Criado em, Ações (`Editar`, `Remover`).
- **Modal Criar (`POST /usuarios`):** `usuario`, `senhaPlana` (com medidor visual dos critérios de `validarSenha`: 8+ chars, ≤ 72 bytes, maiúscula, minúscula, número, símbolo, sem conter o nome de usuário), `papel`.
- **Modal Editar (`PUT /usuarios/:id`):** `usuario`, `senha` (opcional), `papel` — exige ao menos 1 campo preenchido. Exibe aviso se tentar remover/rebaixar o último `ADMINISTRADOR` (`400` protegido por transação serializável).

### 7.2 Meu Perfil (`/app/perfil` — Todos os papéis)
- Exibe `usuario`, `papel` e formulário **Alterar Minha Senha (`PATCH /usuarios/me/senha`)**: `senhaAtual` + `novaSenha` (validada pelos critérios de `validarSenha`) + confirmação.

### 7.3 Chaves de API B2B (`/app/api-keys` — Somente `ADMINISTRADOR`)
- **Tabela (`GET /internal/api-keys`):** Parceiro (`partnerName`), Prefixo (`keyPrefix` em `JetBrains Mono`, ex. `gc_live_9f2a...`), Escopos (pills), Rate Limit (`req/min`), Status (`Ativa` / `Revogada` / `Expirada`), Criada em, Expira em, Ação **Revogar (`DELETE /internal/api-keys/:id`)**.
- **Modal Gerar API Key (`POST /internal/api-keys`):**
  - `partnerName` (1..150 chars), `scopes` (checkboxes: `read:traceability`, `read:analytics`, `read:reports`, `write:lots` — mínimo 1), `rateLimit` (`1..10000`, padrão `100`), `expiresAt` (date-time futuro opcional).
- **Modal de Exibição Única (logo após 201):**
  - Banner de alerta: *"Guarde esta chave agora. Por segurança (hash SHA-256), o segredo completo nunca mais será exibido."*
  - Input monospace com `rawKey` + botão **Copiar** + botão secundário **Testar no Portal B2B** (salva na sessão do `/b2b` e abre o portal).

---

## 8. Analytics Interno (`/app/analytics`) e Portal B2B (`/b2b`)

O **Portal B2B (`/b2b`)** reúne os 3 módulos públicos de `/api/v1/public/*` (e o módulo **Analytics Interno (`/app/analytics`)** reutiliza exatamente os mesmos componentes de gráficos para usuários JWT assim que a extensão SDD for aplicada no backend).

### 8.1 Barra de Conexão `x-api-key` (exclusiva do `/b2b`)
- Input mascarado para colar a chave `gc_live_...` (armazenada apenas em `sessionStorage` ou memória, nunca hardcoded), botão **Conectar**, status do parceiro e atalhos para testar **Rastreabilidade**, **Analytics** e **Relatórios**.
- Se um endpoint responder `403 Forbidden` por escopo ausente, exibe banner objetivo indicando qual escopo falta na chave (ex.: `read:analytics`). Se responder `429`, exibe aviso de Rate Limit por parceiro.

### 8.2 Aba Rastreabilidade B2B (`GET /public/rastreabilidade/:codigoBarras`)
- Campo centralizado de busca por código de barras (suporta leitor USB) -> exibe ficha completa do ativo + timeline de `historicoMovimentacoes`.

### 8.3 Aba Analytics (`GET /public/analytics/eficiencia`, `rentabilidade`, `rul`)
1. **Subpainel Eficiência Operacional:**
   - Filtro de período (`YYYY-MM`, opcional).
   - 4 KPI cards (`tabular-nums`): `totalLotesAnalisados`, `tempoMedioHoras`, `medianaHoras`, `desvioPadraoHoras`.
   - **Gráfico 1 (Recharts BarChart):** `gargalosPorPeriodo` (Média vs Mediana por `YYYY-MM`).
   - **Gráfico 2 (Recharts BarChart horizontal):** `gargalosPorOperador` (Tempo médio por `responsavel`).
2. **Subpainel Rentabilidade Estimada:**
   - 3 KPI cards: `totalAnalisado`, `valorTotalGeral` (`R$`), `valorMedioGeral` (`R$`).
   - **Gráfico (Recharts BarChart):** Top modelos por `valorTotalEstimado` / `valorMedioEstimado`.
   - **Tabela Ordenável:** `estadoFisico`, `marca`, `modelo`, `quantidade`, `pesoTotalKg`, `valorTotalEstimado`, `valorMedioEstimado`, `medianaValorEstimado`, `desvioPadraoValorEstimado`.
3. **Subpainel Predição de Vida Útil Remanescente (RUL — OLS):**
   - Formulário de consulta obrigatória: `tipoEquipamento` (select), `marca` (texto), `modelo` (texto).
   - **Resultado da Regressão:**
     - KPIs: `estimatedDaysLeft` (dias restantes), `predictedEndDate` (data estimada de fim de vida), `indiceSaudeMedioAtual` (`0..100`), `totalAmostras`, `slope` (taxa diária de degradação).
     - **Gráfico Linear (Recharts ComposedChart / LineChart):** Plota a reta linear `y = slope * x + intercept` da idade atual até o cruzamento com a linha de referência horizontal vermelha tracejada `y = 10` (`LIMIAR_SAUDE_INSERVIVEL`).
     - **Tratamento específico de `400 RegraDeNegocioError`:** Quando o modelo não possui `< 2` amostras com variação temporal ou `slope >= 0`, exibe card informativo explicando a ausência de tendência de degradação mensurável em vez de erro genérico.

### 8.4 Aba Central de Relatórios Assíncronos BullMQ (`POST/GET /public/reports`)
- **Formulário de Solicitação:** `reportType` (`EFFICIENCY`, `PROFITABILITY`, `RUL`, `TRACEABILITY`), `format` (`CSV`, `JSON`) e filtro condicional (`periodo` `YYYY-MM` exibido quando `reportType === 'EFFICIENCY'`).
- **Lista de Jobs da Sessão:**
  - Alimentada inicialmente pelos `jobId` solicitados nesta sessão (salvos em `localStorage` segmentado por prefixo da chave enquanto `GET /public/reports` não existir) + campo opcional *"Consultar Job por ID"* para retomar qualquer UUID conhecido.
  - Polling automático (`refetchInterval: 3000`) ativo **apenas** para linhas em `PENDING` ou `PROCESSING`.
  - Ao mudar para `COMPLETED`, libera botão **Download** (`GET /public/reports/:id?download=true` via `fetch` autenticado + Blob).
  - Em `FAILED`, exibe badge vermelho e o `errorReason` gravado pelo worker após 3 tentativas.
