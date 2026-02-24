# claude-global-config

Centrální repozitář s globálním CLAUDE.md pro všechny projekty.

## Jak to funguje

Tento repozitář obsahuje globální instrukce pro Claude Code (`CLAUDE.md`).
Workflows automaticky synchronizují tento soubor do všech registrovaných projektů.

## Nastavení

### 1. Vytvoř Personal Access Token

1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens
2. Vytvoř token s názvem `CLAUDE_SYNC_TOKEN`
3. Permissions:
   - **Contents:** Read and Write (pro všechny cílové repozitáře)
   - **Metadata:** Read-only
4. Zkopíruj token

### 2. Přidej token jako Secret

V tomto repozitáři:
Settings → Secrets and variables → Actions → New repository secret
- Name: `SYNC_TOKEN`
- Value: (vložte zkopírovaný token)

### 3. Registruj svoje projekty

Upravte `repos.txt` a přidej svoje repozitáře:
```
yourusername/projekt-1
yourusername/projekt-2
```

## Použití

### Ruční sync do jednoho projektu

```bash
gh workflow run sync-claude-md.yml \
  -f target_repo="yourusername/my-project" \
  -f target_branch="main"
```

Nebo přes GitHub UI: Actions → Sync CLAUDE.md to Repository → Run workflow

### Automatická synchronizace

Při každé změně `CLAUDE.md` v tomto repozitáři se automaticky spustí
workflow, který synchronizuje soubor do všech repozitářů v `repos.txt`.

### Přidání CLAUDE.md do nového projektu

1. Přidej repozitář do `repos.txt`
2. Spusť ruční sync nebo pushni libovolnou změnu do `CLAUDE.md`

## Template Repository

Tento repozitář lze nastavit jako **GitHub Template**, takže každý nový
projekt vytvořený z tohoto template bude CLAUDE.md obsahovat automaticky.

Settings → Check "Template repository"

Pak při vytváření nového repozitáře vyber: "Repository template" → `claude-global-config`
