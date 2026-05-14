# Installation — Customer_Experience_Council

Three paths.

## 1. Claude Code plugin marketplace

```
/plugin marketplace add ojesusmp/Customer_Experience_Council
/plugin install customer-experience-council@customer-experience-council
```

## 2. Git clone (manual)

```bash
git clone https://github.com/ojesusmp/Customer_Experience_Council.git
```

POSIX:
```bash
mkdir -p ~/.claude/skills/customer-experience-council
cp Customer_Experience_Council/SKILL.md ~/.claude/skills/customer-experience-council/SKILL.md
```

Windows PowerShell:
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\customer-experience-council" | Out-Null
Copy-Item "Customer_Experience_Council\SKILL.md" "$env:USERPROFILE\.claude\skills\customer-experience-council\SKILL.md"
```

**Verify SHA-256:**
```bash
sha256sum ~/.claude/skills/customer-experience-council/SKILL.md
```

## 3. npm

```bash
npm install -g @ojesusmp/customer-experience-council
```

Postinstall copies SKILL.md, SHA-256 verified, refuses inside source repo unless `CUSTOMEREXPERIENCECOUNCIL_FORCE_INSTALL=1`.

## Uninstall

```bash
rm -rf ~/.claude/skills/customer-experience-council/
npm uninstall -g @ojesusmp/customer-experience-council
```

## Troubleshooting

- **Skill not detected** — restart Claude Code.
- **SHA-256 mismatch** — re-run install.
