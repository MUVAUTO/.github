# MUVAUTO — Shared Infrastructure

Repositório central de infraestrutura compartilhada do ecossistema MuvAuto.

## Conteúdo

### `.github/workflows/` — Workflows Reutilizáveis

| Workflow | Descrição | Como usar |
|----------|-----------|-----------|
| `flutter-ci.yml` | Analyze + test com SSH para repos privados | `uses: MUVAUTO/.github/.github/workflows/flutter-ci.yml@main` |
| `doc-sync.yml` | Desligado: `MUVAUTO/docs` foi arquivado. Não usar em repos novos | — |

### `hooks/` — Git Hooks Locais

| Hook | Quando | O que faz |
|------|--------|-----------|
| `pre-commit` | Antes de todo commit | `dart analyze` / `flutter analyze` |
| `commit-msg` | Ao commitar | Valida formato Conventional Commits |
| `pre-push` | Antes de todo push | `flutter test` |

### `scripts/` — Scripts Utilitários

| Script | Descrição |
|--------|-----------|
| `setup-hooks.sh` | Instala os hooks acima no repo atual |

---

## Secret Necessário (por repo)

No plano Free, secret de organização não chega a repo privado. Por isso o secret
é cadastrado em cada repo que depende de pacote privado:

| Secret | Descrição |
|--------|-----------|
| `MUVAUTO_SSH_PRIVATE_KEY` | Deploy keys **só de leitura** dos pacotes que o repo usa, uma após a outra |

Uma deploy key vale para um repo só. O comentário de cada chave precisa ser a URL
do pacote (ex. `git@github.com:MUVAUTO/muv-auto-core.git`): é assim que o
workflow escolhe a chave certa. Repo sem dependência privada não precisa do secret.

---

## Setup Rápido (novo dev)

```bash
# 1. Clone o ecossistema
mkdir -p ~/projects/auto && cd ~/projects/auto
for repo in muv-auto-core muv-auto-kuksa muv-auto-obd-scan dashboard ma-obd-scan automind-app automind-api docs; do
  git clone git@github.com:MUVAUTO/$repo.git
done

# 2. Instale os hooks em cada repo
for dir in muv-auto-core muv-auto-kuksa muv-auto-obd-scan dashboard ma-obd-scan automind-app; do
  cd ~/projects/auto/$dir
  curl -fsSL https://raw.githubusercontent.com/MUVAUTO/.github/main/scripts/setup-hooks.sh | bash
done
```

---

## Usar um Workflow Reutilizável

Em qualquer app do ecossistema, crie `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  ci:
    uses: MUVAUTO/.github/.github/workflows/flutter-ci.yml@main
    # Só para quem usa pacote privado:
    secrets:
      MUVAUTO_SSH_PRIVATE_KEY: ${{ secrets.MUVAUTO_SSH_PRIVATE_KEY }}
```
