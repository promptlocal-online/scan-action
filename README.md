# promptlocal agent scan — GitHub Action

Zkontroluje konfiguraci AI agentů v repozitáři (CLAUDE.md, AGENTS.md, GEMINI.md, .cursor/rules, .cursorrules,
copilot-instructions, .claude/settings.json, .claude/skills, hooks, .mcp.json, .codex/config.toml) a výsledek
pošle do **GitHub code scanning** (záložka Security). Sken běží přímo na runneru příkazem
`npx promptlocal-agent scan` — **soubory neopustí runner**, nic se neposílá do promptlocal.

Pravidla jsou stejná jako ve webovém skenu na [app.promptlocal.online/sken](https://app.promptlocal.online/sken).

## Použití

`.github/workflows/promptlocal.yml`:

```yaml
name: promptlocal agent scan
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  security-events: write   # nahrání SARIF do code scanning

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: promptlocal-online/scan-action@v1
        with:
          fail-on: high        # critical | high | medium | low | none
          # path: .            # složka nebo soubor
          # lang: cs           # texty nálezů česky
          # upload-sarif: "false"  # bez code scanning (např. soukromý repozitář bez GitHub Advanced Security)
```

Bez akce, jen příkazem (stejný výsledek):

```yaml
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npx --yes promptlocal-agent@0.3.0 scan . --sarif promptlocal-agent.sarif --fail-on high
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with: { sarif_file: promptlocal-agent.sarif, category: promptlocal-agent-scan }
```

## Vstupy

| Vstup | Výchozí | Popis |
|---|---|---|
| `path` | `.` | Složka nebo soubor vůči kořeni repozitáře. |
| `fail-on` | `high` | Job selže při nálezu s touto závažností nebo vyšší. `none` = nikdy. |
| `sarif-file` | `promptlocal-agent.sarif` | Kam uložit SARIF 2.1.0. |
| `upload-sarif` | `true` | Nahrát SARIF do code scanning (potřebuje `security-events: write`). |
| `lang` | `en` | Jazyk nálezů: `en` nebo `cs`. |
| `version` | `0.3.0` | Verze balíčku `promptlocal-agent` z npm (přesná verze). |
| `node-version` | `20` | Node.js pro sken (18 a novější). |

Výstupy: `exit-code` (0 v pořádku, 1 nález od `fail-on` výš, 2 chyba) a `sarif-file`.

Plný report s vysvětlením, historií a hlídáním změn konfigurace: https://app.promptlocal.online/sken

---

## English

Scans the AI agent configuration in your repository and uploads the findings to **GitHub code scanning**.
The scan runs on the runner (`npx promptlocal-agent scan`); **your files never leave the runner** and nothing
is sent to promptlocal. Same rules as the web scan at https://app.promptlocal.online/sken.

```yaml
permissions:
  contents: read
  security-events: write
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: promptlocal-online/scan-action@v1
        with:
          fail-on: high   # critical | high | medium | low | none
```

Inputs: `path` (`.`), `fail-on` (`high`), `sarif-file` (`promptlocal-agent.sarif`), `upload-sarif` (`true`),
`lang` (`en` | `cs`), `version` (`0.3.0`), `node-version` (`20`). Outputs: `exit-code`, `sarif-file`.

Support: info@promptlocal.online · https://promptlocal.online
