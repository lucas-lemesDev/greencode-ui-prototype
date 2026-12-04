# Greencode Web UI — Documentação de Projeto e Arquitetura

Documentação completa de planejamento, arquitetura de informação, design system, contratos de integração e protótipo navegável da interface de usuário para a plataforma **Greencode Server (AV3)** (`greencode-server` v2.1.0).

> **Escopo:** Este pacote documental reside **fora** do repositório backend `AV3` e consolida todas as decisões arquiteturais e visuais alinhadas em entrevista técnica (`/grill-me` + `/plan`). Nenhum arquivo de `AV3/` foi alterado.

---

## Decisões Estruturais Alinhadas

| Dimensão | Decisão Definida |
| --- | --- |
| **Topologia da Plataforma** | **Plataforma Unificada Dual-Mode**: Backoffice Operacional Interno (`/api/v1/internal/*` via JWT + RBAC) + Portal B2B / Consulta Pública (`/api/v1/public/*` via `x-api-key`) com alternância de contexto explícita. |
| **Alinhamento Backend × UI** | **Híbrido Pragmático**: 100% aderente aos contratos atuais do `greencode-server` + especificação SDD de extensões leves no backend (`/api/v1/internal/analytics/*`, `/api/v1/internal/auth/me` e listagem de `ReportJob`) para evitar exposição de `x-api-key` no browser para usuários internos. |
| **Stack Frontend Alvo** | **React + TypeScript + Vite + Tailwind CSS + shadcn/ui + TanStack Query + React Router + Recharts + Zod**, em repositório/pasta separada (`greencode-web`), compatível com Windows 10+ e Ubuntu Linux 24.04+. |
| **Direção Visual** | **Enterprise Minimalista (Estilo Stripe / Linear)**: superfície predominantemente neutra e monocromática, tipografia refinada com `tabular-nums`, bordas sutis de `1px`, e uso cirúrgico de Emerald/Forest Green para CTAs primários, identidade Greencode e indicadores de saúde. |
| **UX Operacional** | **Fluxo Clássico de Tabela + Modal**: CRUDs objetivos, busca rápida por código de barras/UUID, indicação clara das regras de domínio e tratamento simples de `409 Conflict` (recarga de registro e toast explicativo). |
| **Analytics & Portal B2B** | **Portal B2B Completo com Sandbox**: sessão configurável via `x-api-key` (exibindo escopos e rate limit), gráficos Recharts (Eficiência, Rentabilidade e reta OLS de RUL), polling automático de jobs BullMQ (`3s`) com download direto, e modal *"Copie agora — exibida uma única vez"* na geração de API Keys. |
| **Entrada & RBAC** | **Entrada Dual-Mode** (`/login` com acesso rápido ao Portal B2B) + **Home Adaptativa por Papel** (`ADMINISTRADOR`, `GESTOR_ALMOXARIFADO`, `AUDITOR` -> Dashboard; `OPERADOR_CADASTRO` -> Lotes/Organizações, evitando `403` em `/relatorios/status`), desktop-first responsivo para tablets em galpão. |

---

## Mapa da Documentação

| Arquivo | Conteúdo |
| --- | --- |
| [01-arquitetura-informacao-e-fluxos.md](./01-arquitetura-informacao-e-fluxos.md) | Topologia Dual-Mode, árvore de rotas, guarda RBAC por papel, fluxos de autenticação e diagramas Mermaid ponta a ponta. |
| [02-design-system-e-tokens.md](./02-design-system-e-tokens.md) | Tokens visuais (paleta Stripe/Linear + acento Greencode), tipografia, escala espacial, catálogo completo de badges de enums e componentes base. |
| [03-especificacao-de-telas.md](./03-especificacao-de-telas.md) | Especificação funcional, layout, campos, ações e estados de todas as telas e modais do Backoffice e do Portal B2B. |
| [04-integracao-api-rbac-e-erros.md](./04-integracao-api-rbac-e-erros.md) | Matriz completa de endpoints do `greencode-server`, discrepâncias observadas no código atual, clientes HTTP segregados, tratamento de erros (`400`/`401`/`403`/`404`/`409`/`429`) e validadores Zod espelhados. |
| [05-sdd-extensoes-backend.md](./05-sdd-extensoes-backend.md) | Rascunho SDD (`spec.md` + contratos HTTP) para as extensões opcionais do `greencode-server` em conformidade com `AV3/specs/constitution.md`. |
| [06-plano-implementacao-sdd.md](./06-plano-implementacao-sdd.md) | Plano de implementação fatiado em sprints atômicas para o projeto `greencode-web`, incluindo testes, build e Docker multiplataforma. |
| [prototipo/index.html](./prototipo/index.html) | Protótipo HTML interativo navegável offline (abra diretamente no navegador) simulando todos os papéis RBAC, modais de triagem/409, API Keys, RUL OLS e fila BullMQ. |

---

## Estrutura Sugerida para o Projeto Frontend (`greencode-web`)

```text
greencode-web/
├── .env.example                    # VITE_API_BASE_URL=http://localhost:3000
├── index.html
├── package.json                    # React, Vite, Tailwind, shadcn/ui, TanStack Query, Recharts, Zod
├── tsconfig.json
├── vite.config.ts
├── Dockerfile                      # Multi-stage Node 22 + Nginx (opcional para deploy conjunto)
└── src/
    ├── app/
    │   ├── router.tsx              # Rotas públicas, internas (RBAC) e Portal B2B
    │   ├── providers.tsx           # QueryClientProvider, AuthProvider, ApiKeySessionProvider, Toaster
    │   └── layout/
    │       ├── InternalShell.tsx   # Sidebar retrátil + Topbar + Breadcrumbs + Switcher B2B
    │       └── B2bShell.tsx        # Header minimalista B2B + badge x-api-key/escopos
    ├── lib/
    │   ├── api/
    │   │   ├── internal-client.ts  # Fetch wrapper com Bearer JWT e tratamento 401/403/409
    │   │   ├── public-client.ts    # Fetch wrapper com x-api-key e tratamento 401/403/429
    │   │   └── errors.ts           # Normalização do envelope { statusCode, error, message, details }
    │   ├── auth/
    │   │   ├── rbac.ts             # Espelho exato de GRUPOS_DE_ACESSO (AV3/src/security/roles.ts)
    │   │   └── session.ts          # Persistência e decodificação segura de claims JWT
    │   └── validators/             # Espelho Zod 4 de CNPJ, senha e regras de domínio
    ├── features/
    │   ├── auth/                   # Login, Logout, Alterar Minha Senha
    │   ├── dashboard/              # Painel geral (/relatorios/status) e por organização
    │   ├── organizacoes/           # CRUD organizações + Contratos vigentes
    │   ├── lotes/                  # Lista, criação, detalhe e máquina de estados do lote
    │   ├── equipamentos/           # Lista, rastreio por barcode, movimentação e estado físico
    │   ├── usuarios/               # Gestão de usuários (ADMINISTRADOR)
    │   ├── api-keys/               # Gestão de API Keys + modal rawKey única (ADMINISTRADOR)
    │   └── b2b-portal/             # Rastreabilidade, Analytics (Eficiência, Rentabilidade, RUL) e Reports BullMQ
    └── components/
        ├── ui/                     # Primitivos shadcn/ui (Button, Dialog, Table, Badge, Input, Select...)
        └── domain/                 # StatusBadge, VersionConflictBanner, BarcodeChip, EmptyState
```

---

## Como Validar o Protótipo Agora

1. Abra [prototipo/index.html](./prototipo/index.html) diretamente em qualquer navegador moderno (Chrome, Edge, Firefox) — **não requer servidor ou `npm install`** — ou acesse via **GitHub Pages** após habilitar a publicação da branch `main` (`/`).
2. Na tela de login ou no seletor de contexto no canto superior, alterne entre os 4 papéis internos (`ADMINISTRADOR`, `OPERADOR_CADASTRO`, `GESTOR_ALMOXARIFADO`, `AUDITOR`) e o modo **Portal B2B (`x-api-key`)** para validar permissões, redirecionamentos e fluxos críticos.
