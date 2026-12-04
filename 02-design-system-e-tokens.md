# 02 — Design System e Tokens Visuais (Enterprise Minimalista)

A linguagem visual do **Greencode Web UI** segue a estética **Enterprise Minimalista (estilo Stripe / Linear)**: superfícies limpas em escala neutra fria, hierarquia tipográfica precisa, bordas sutis de `1px` em vez de sombras pesadas e uso **cirúrgico** de verde esmeralda (`#059669`) reservado para ações primárias, identidade da marca e indicadores de saúde/sustentabilidade.

---

## 1. Princípios Visuais

1. **Silêncio Visual para Dados Densos:** Tabelas operacionais (lotes, equipamentos, rentabilidade) usam fundo branco (`#FFFFFF`) sobre canvas levemente off-white (`#FAFAFA`), separadas por hairlines (`#E4E4E7`), reduzindo fadiga visual em jornadas longas de triagem ou auditoria.
2. **Alinhamento Tabular Obrigatório:** Códigos de barras (`GC-XXXX-TIP-001`), pesos (`kg`), valores monetários (`R$`), CNPJs, timestamps e métricas estatísticas (`slope`, `mediana`, `desvio padrão`) usam `font-variant-numeric: tabular-nums` e, quando códigos técnicos, fonte monoespaçada.
3. **Cor como Sinal Semântico:** Acento esmeralda não decora — sinaliza ação primária, estado saudável (`NOVO`, `COMPLETED`, `ATIVO`) ou sucesso de triagem. Alertas, gargalos e conflitos `409` usam âmbar e vermelho contidos em badges com borda e dot indicador.
4. **Acessibilidade WCAG AA:** Contraste mínimo `4.5:1` em texto corrido (`#09090B` / `#52525B` sobre `#FFFFFF`) e estados de foco visíveis via ring duplo (`2px` `#059669` com offset).

---

## 2. Tokens CSS (Tailwind v4 / shadcn/ui)

```css
:root {
  /* Superfícies */
  --gc-bg-canvas: #fafafa;          /* Fundo geral da aplicação */
  --gc-bg-surface: #ffffff;         /* Cards, tabelas, modais */
  --gc-bg-subtle: #f4f4f5;          /* Hover de linha, inputs readonly, skeleton */
  --gc-bg-sidebar: #f8f9fa;         /* Sidebar interna fixa */

  /* Bordas */
  --gc-border-default: #e4e4e7;     /* Hairline padrão (1px) */
  --gc-border-strong: #d4d4d8;      /* Hover de botões secundários / inputs */

  /* Texto */
  --gc-text-primary: #09090b;       /* Títulos, valores de KPI, corpo principal */
  --gc-text-secondary: #52525b;     /* Labels de tabela, descrições, subtítulos */
  --gc-text-muted: #71717a;         /* Placeholders, metadados, timestamps */

  /* Acento Cirúrgico Greencode */
  --gc-accent: #059669;             /* Emerald 600 — CTA primário e marca */
  --gc-accent-hover: #047857;       /* Emerald 700 */
  --gc-accent-soft: #ecfdf5;        /* Emerald 50 — fundo de badge saudável/ativo */
  --gc-accent-border: #a7f3d0;      /* Emerald 200 */

  /* Semântica Operacional */
  --gc-info: #2563eb;               /* Blue 600 — EM_TRIAGEM / PROCESSING */
  --gc-info-soft: #eff6ff;
  --gc-warning: #d97706;            /* Amber 600 — AGUARDANDO / PENDENTE / ATENÇÃO */
  --gc-warning-soft: #fffbeb;
  --gc-danger: #dc2626;             /* Red 600 — 409 / FAILED / INSERVIVEL / REVOGAR */
  --gc-danger-soft: #fef2f2;

  /* Raios e Sombras (Estilo Linear) */
  --gc-radius-sm: 6px;
  --gc-radius-md: 8px;
  --gc-radius-lg: 10px;
  --gc-shadow-popover: 0 4px 16px -2px rgba(9, 9, 11, 0.08), 0 1px 3px rgba(9, 9, 11, 0.04);
}
```

---

## 3. Tipografia e Escala Espacial

| Papel Tipográfico | Fonte | Tamanho / Altura | Peso | Uso |
| --- | --- | --- | --- | --- |
| **Display / Título de Página** | `Inter` | `20px / 28px` | `600` (`-0.02em`) | Cabeçalho de módulo (`Lotes`, `Portal B2B`) |
| **KPI Principal** | `Inter` | `28px / 34px` | `600` (`tabular-nums`) | Total de equipamentos, horas médias, RUL |
| **Título de Card / Modal** | `Inter` | `15px / 22px` | `600` | Header de card analítico ou diálogo |
| **Corpo / Célula de Tabela** | `Inter` | `13px / 20px` | `400` / `500` | Conteúdo padrão denso e legível |
| **Label / Cabeçalho de Coluna** | `Inter` | `11.5px / 16px` | `500` (`uppercase` sutil ou sentence case) | Headers de tabela (`#52525B`) |
| **Código / Barcode / Key Prefix** | `JetBrains Mono` | `12.5px / 18px` | `500` | `GC-a1b2-NOT-001`, `gc_live_...`, UUIDs abreviados |

**Ritmo de Espaçamento:** grade base `4px`:
- Padding interno de página: `24px` (desktop) / `16px` (tablet).
- Gap entre cards KPI: `16px`.
- Altura padrão de linha de tabela: `44px` (compacto, com target clicável confortável).
- Altura padrão de input e botão: `36px` (`h-9`); barra de busca por código de barras: `40px` (`h-10`).

---

## 4. Catálogo Semântico de Badges (Enums do Prisma)

Todos os badges seguem o padrão **Linear Pill**: fundo suave (`-soft`), texto contrastado, borda de `1px` e ponto indicador (`6px`) ou ícone micro (`12px`). Nunca depender apenas da cor.

### 4.1 `StatusLote` (Ciclo de Vida)

| Enum | Rótulo UI | Cor / Estilo | Significado |
| --- | --- | --- | --- |
| `RECEBIDO` | Recebido | Neutro (`#F4F4F5` / `#3F3F46`) | Lote aberto; pode ser excluído se vazio |
| `EM_TRIAGEM` | Em Triagem | Info Azul (`#EFF6FF` / `#1D4ED8`) | Possui equipamentos sendo avaliados |
| `TRIAGEM_CONCLUIDA` | Triagem Concluída | Indigo (`#EEF2FF` / `#4338CA`) | Bloqueia novos equipamentos no lote |
| `ENCAMINHADO` | Encaminhado | Âmbar (`#FFFBEB` / `#B45309`) | Em destinação final / logística |
| `FINALIZADO` | Finalizado | Esmeralda (`#ECFDF5` / `#047857`) | Lote fechado (somente leitura) |

### 4.2 `StatusRastreamento` (Equipamento)

| Enum | Rótulo UI | Cor / Estilo | Observação de Regra |
| --- | --- | --- | --- |
| `AGUARDANDO_TRIAGEM` | Aguardando Triagem | Âmbar suave | Impede lote de ir para `TRIAGEM_CONCLUIDA` |
| `EM_TRIAGEM` | Em Triagem | Azul Info | Único status que libera ida para desmonte |
| `AGUARDANDO_DESMONTE` | Aguardando Desmonte | Violeta suave (`#F5F3FF` / `#6D28D9`) | Exige passagem prévia por `EM_TRIAGEM` |
| `EM_DESMONTE` | Em Desmonte | Violeta | Exige passagem prévia por `EM_TRIAGEM` |
| `PECAS_REAPROVEITADAS` | Peças Reaproveitadas | Esmeralda | Destino circular positivo |
| `MATERIAL_RECICLAVEL` | Material Reciclável | Esmeralda | Destino circular positivo |
| `DESCARTE_SEGURO` | Descarte Seguro | Slate neutro | Destino ambiental controlado |
| `BAIXA_DEFINITIVA` | Baixa Definitiva | Zinc escuro (`#F4F4F5` / `#18181B`) | Fim de ciclo |

### 4.3 `EstadoFisico` (Hierarquia de Saúde `0..100`)

Ordem oficial de `AV3/src/domain/equipamento/equipamento.rules.ts` e índice de saúde em `analytics.rules.ts`:

| Nível | Enum | Rótulo UI | Saúde RUL | Cor do Indicador |
| :-: | --- | --- | :-: | --- |
| `6` | `NOVO` | Novo | `100` | Esmeralda `#059669` |
| `5` | `BOM_ESTADO` | Bom Estado | `85` | Esmeralda `#10B981` |
| `4` | `USADO_LEVE` | Usado Leve | `70` | Lima/Teal `#0D9488` |
| `3` | `USADO_MODERADO` | Usado Moderado | `50` | Âmbar `#D97706` |
| `2` | `DANIFICADO_LEVE` | Danificado Leve | `30` | Laranja `#EA580C` |
| `1` | `DANIFICADO_GRAVE` | Danificado Grave | `15` | Vermelho `#DC2626` |
| `0` | `INSERVIVEL` | Inservível | `0` | Vermelho escuro `#991B1B` |

> **Regra Visual de Rebaixamento:** Se `(nívelAtual - nívelNovo) >= 2`, o modal de edição de estado físico destaca um banner âmbar *"Rebaixamento de 2+ categorias: justificativa obrigatória"* e torna o campo `<Textarea name="justificativa" />` obrigatório antes do envio.

### 4.4 `ReportJobStatus` (BullMQ)

| Enum | Rótulo UI | Comportamento |
| --- | --- | --- |
| `PENDING` | Na Fila | Dot pulsante cinza/âmbar; polling ativo (`3s`) |
| `PROCESSING` | Processando | Spinner linear `12px` azul; polling ativo (`3s`) |
| `COMPLETED` | Concluído | Badge esmeralda; libera botão **Baixar CSV/JSON** |
| `FAILED` | Falhou | Badge vermelho + tooltip/expansão com `errorReason` |

### 4.5 `PapelUsuario` & `TipoEquipamento`

- **`PapelUsuario`**: `ADMINISTRADOR` (Zinc 900 pill), `GESTOR_ALMOXARIFADO` (Azul), `OPERADOR_CADASTRO` (Esmeralda), `AUDITOR` (Slate borda tracejada / somente leitura).
- **`TipoEquipamento`**: Mapeados para rótulos amigáveis com ícone discreto de `14px` (Lucide): `COMPUTADOR_MESA` ("Desktop"), `NOTEBOOK` ("Notebook"), `MONITOR` ("Monitor"), `IMPRESSORA` ("Impressora"), `SERVIDOR` ("Servidor"), `ROTEADOR` ("Roteador"), `CABO_ESTRUTURADO` ("Cabo Estruturado"), `FONTE_ALIMENTACAO` ("Fonte de Alimentação").

---

## 5. Biblioteca de Componentes Reutilizáveis

| Componente | Base | Comportamento Padrão |
| --- | --- | --- |
| `PageHeader` | Custom | Título (`20px`), subtítulo breve, slot direito para botão primário (`+ Novo ...`) e ações secundárias. |
| `DataTable` | `@tanstack/react-table` | Cabeçalho fixo, colunas com `tabular-nums`, estado de loading (skeleton de linhas), empty state contextual e barra de paginação (`meta.page`, `meta.totalPages`, `meta.total`). |
| `BarcodeChip` | Custom | Exibe `GC-...` em `JetBrains Mono` com botão de copiar (`1 clique` -> ícone check por 1.5s). |
| `FormModal` | `shadcn Dialog` | Largura `480px` ou `560px`, validação `react-hook-form` + `zod`, exibe erros de campo vindos de `details[]` da API diretamente sob cada input. |
| `OptimisticConflictAlert` | Custom | Banner vermelho inline dentro de modais de movimentação/estado físico quando HTTP `409` ocorre, com botão **"Recarregar versão atual"**. |
| `AnalyticsChartCard` | `Recharts` + Card | Container `1px solid #E4E4E7`, título + descrição de fórmula/período + estado vazio amigável quando `totalAnalisado === 0`. |
