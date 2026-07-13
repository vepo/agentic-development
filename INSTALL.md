# Install into another project

From the **target project root**:

```bash
REF=/home/vepo/source/agentic-development   # or your clone path

mkdir -p feature docs/adr .cursor/rules .cursor/agents .cursor/commands reports templates/rules templates/agents

# Entrypoints & docs scaffolding (do not clobber rich existing files)
cp -n "$REF/AGENTS.md" . 2>/dev/null || true
cp -n "$REF/ARCHITECTURE.md" . 2>/dev/null || true
cp -n "$REF/feature/README.md" feature/
cp -n "$REF/docs/domain-specification.md" docs/
cp -n "$REF/docs/feature-catalog.md" docs/
cp -n "$REF/docs/conventions-checklist.md" docs/
cp -n "$REF/docs/adr/"* docs/adr/

# Cursor infra
cp -R "$REF/.cursor/rules/"* .cursor/rules/
cp -R "$REF/.cursor/agents/"* .cursor/agents/
cp -R "$REF/.cursor/commands/"* .cursor/commands/
cp -R "$REF/templates/"* templates/ 2>/dev/null || true
cp -n "$REF/reports/.gitkeep" reports/ 2>/dev/null || true
```

Then in Cursor run **`/startup`** (command: `startup`) and answer the prompts.

If the target already has `.cursor/`, merge carefully — keep product-specific `*-*.mdc` rules; replace only the portable process files you intend to upgrade.
