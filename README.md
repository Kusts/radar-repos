# Radar de repos — contrato de dados

Painel público: publicado a partir desta pasta (`index.html`), com atualização automática quando `data.json` muda.

## Quem escreve o quê

- **GitHub Ops** (automação diária, 3 repos/dia): acrescenta itens em `data.json`.
- **Walisson**: move os cartões no painel. O movimento fica no navegador dele (`localStorage`), não neste arquivo — não sobrescreva nem "corrija" isso.

## Regra de escrita

1. Leia `data.json`, faça `JSON.parse` e valide antes de salvar.
2. Só **acrescente** objetos em `items`. Nunca remova nem reordene os existentes.
3. Não duplique `full_name`: se o repo já está na lista, pule.
4. Atualize `updated_at` para a data do dia (`AAAA-MM-DD`).
5. Escreva o arquivo inteiro (UTF-8, 2 espaços) — é o único arquivo que o painel lê.

## Formato de um item

```json
{
  "full_name": "owner/repo",
  "url": "https://github.com/owner/repo",
  "data": "2026-12-05",
  "o_que_faz": "2–3 frases simples: o problema que resolve e o que a pessoa instala/roda. Sem jargão.",
  "nota": 38,
  "veredito": "Uma linha: usar, estudar, só referência ou descartar",
  "estrelas": 1234,
  "linguagem": "TypeScript",
  "licenca": "MIT",
  "riscos": "Uma linha com o risco principal (manutenção, licença, maturidade).",
  "casos_de_uso": ["caso concreto 1", "caso concreto 2"],
  "analise": "tasks/repos/owner/repo/notes/AAAA-MM-DD-analise.md",
  "aprendizado": "tasks/repos/owner/repo/concepts/<slug>.md"
}
```

Campos obrigatórios: `full_name`, `url`, `data`, `o_que_faz`, `nota`, `veredito`.
`casos_de_uso` deve ter 2 ou 3 itens concretos (não genéricos).
`analise` é o caminho no ai-memory, não um link.

## Validação rápida

```bash
node -e "const fs=require('fs');const d=JSON.parse(fs.readFileSync('data.json','utf8'));console.log('ok',d.items.length)"
```
