# codex-flow

Automação de fluxo de Issues → Branch/PR → Merge usando GitHub Projects (v2), `gh`, `git` e `codex`.

## Para que serve

Padroniza e acelera o ciclo “Issue pronta → implementação → PR → merge”:

- Pega automaticamente Issues em `Pronto` no GitHub Project
- Cria branch e executa o `codex` para implementar e commitar
- Abre PR e atualiza o `Status` do item no Project com comentários na Issue
- Faz merge automático quando o PR estiver aprovado

## Requisitos

- `git`
- `gh` (GitHub CLI) autenticado (`gh auth login`) e com permissão no repositório e no Project
- `python3`
- `codex` disponível no PATH (usado no comando `run`)
- Working tree limpo (sem mudanças não commitadas)

## Configuração

1) Copie o arquivo de exemplo:

```bash
cp .codex-flow/config.example.env .codex-flow/config.env
```

2) Edite `.codex-flow/config.env`:

```bash
# Required
CODEX_FLOW_REPO="owner/repo"
CODEX_FLOW_PROJECT_OWNER="owner"
CODEX_FLOW_PROJECT_NUMBER="1"
```

Opcional:

```bash
CODEX_FLOW_STATUS_FIELD_NAME="Status"
CODEX_FLOW_BASE_BRANCH="develop"
CODEX_FLOW_MAIN_BRANCH="main"
CODEX_FLOW_TAG_PREFIX="release-"
CODEX_FLOW_USE_MANAGER_AGENT="1"
```

## Preparar o GitHub Project (v2)

No Project informado em `CODEX_FLOW_PROJECT_OWNER` + `CODEX_FLOW_PROJECT_NUMBER`:

- Crie (ou use) um campo *single select* chamado `Status` (ou o nome em `CODEX_FLOW_STATUS_FIELD_NAME`).
- Garanta que existam as opções abaixo (nomes exatos):
  - `Pronto`
  - `Em execução`
  - `Em teste`
  - `Erro`
  - `Finalizado` (necessário para `merge`)

Coloque as Issues desse repositório dentro do Project e mova para `Pronto` quando quiser que o `run` pegue.

## Uso

### Rodar automação (pega Issues em “Pronto”)

```bash
./codex-flow run
```

Para cada Issue em `Pronto`, o script:

- Comenta na Issue e move o item do Project para `Em execução`
- (Opcional) roda um “Manager Agent” via `codex` para decidir elegibilidade
- Cria/atualiza uma branch `codex/issue-<num>-<slug>` a partir da base (`develop` por padrão)
- Executa o “Dev Agent” via `codex` para implementar e criar commits
- Faz `push` da branch e abre um PR referenciando a Issue (`Refs #<num>`)
- Comenta na Issue com arquivos/commits e move o item para `Em teste`

### Fazer merge automático (PR aprovado)

```bash
./codex-flow merge
```

O `merge` procura, para Issues em `Pronto`, um PR aberto ligado à Issue na base (`develop` por padrão) e com review `APPROVED`. Quando encontra:

- Comenta na Issue, faz merge do PR e apaga a branch
- Move o item para `Finalizado`
- Fecha a Issue e comenta “Finalizado”

### Release (merge develop → main + tag)

```bash
./codex-flow release
```

- Faz merge `--no-ff` de `develop` em `main`
- Cria uma tag `release-<timestamp>` (ou `CODEX_FLOW_TAG_PREFIX`)
- Faz push de `main` e das tags

### Diagnóstico

```bash
./codex-flow doctor
```

## Dry-run

Para simular operações que alteram GitHub/git (comentários, item-edit, push, PR create, merge, close, tag/push):

```bash
CODEX_FLOW_DRY_RUN=1 ./codex-flow run
CODEX_FLOW_DRY_RUN=1 ./codex-flow merge
CODEX_FLOW_DRY_RUN=1 ./codex-flow release
```

## Arquivos importantes

- `codex-flow`: script principal
- `.codex-flow/config.env`: configuração local
- `.codex-flow/prompts/manager.md`: prompt do Manager Agent
- `.codex-flow/prompts/dev.md`: prompt do Dev Agent
- `.codex-flow/schemas/manager-decision.schema.json`: schema de saída do Manager Agent
- `.codex-flow/runs/`: logs por execução (por Issue)
