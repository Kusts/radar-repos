# Radar de repos — contrato de dados

Painel publicado: https://kusts.github.io/radar-repos/

## Quem escreve o quê

- **GitHub Ops** (automação diária, 3 repos/dia): acrescenta itens em `data.json`.
- **Walisson**: move os cartões no painel. O movimento fica no navegador dele (`localStorage`), não neste arquivo — não sobrescreva nem "corrija" isso.

## Regra de escrita

1. Leia `data.json`, faça `JSON.parse` e valide antes de salvar.
2. Só **acrescente** objetos em `items`. Nunca remova nem reordene os existentes.
3. Não duplique `full_name`: se o repo já está na lista, pule.
4. Atualize `updated_at` para a data do dia (`AAAA-MM-DD`).
5. Escreva o arquivo inteiro (UTF-8, 2 espaços) — é o único arquivo que o painel lê.

## Padrão do cartão

O cartão precisa ser entendido **sem abrir a análise**. Cada item responde, nesta ordem:

1. **O que é** (`o_que_faz`): o problema que resolve e o que a pessoa instala/roda. 2–3 frases, no máximo ~300 caracteres — o suficiente para o cartão mostrar o texto inteiro.
2. **Na prática** (`na_pratica`): um exemplo concreto de uso, começando pela ação ("Você instala…", "Na sua VPS…"). Até ~220 caracteres.
3. **Veredito** (`veredito`): uma linha acionável — usar, estudar, só referência ou descartar.
4. **Casos de uso** (`casos_de_uso`): 2–3 itens concretos e ligados ao Walisson (OpenMausBot, IPTV/StreamMax, VPS, automação). Nada genérico.
5. **Risco principal** (`riscos`): uma frase com o que pode dar errado (manutenção, licença, maturidade, instalador). Até ~160 caracteres.

## Formato de um item

```json
{
  "full_name": "owner/repo",
  "url": "https://github.com/owner/repo",
  "data": "2026-12-05",
  "o_que_faz": "2–3 frases simples: o problema que resolve e o que a pessoa instala/roda. Até 300 caracteres.",
  "na_pratica": "Um exemplo concreto: 'Você instala X e o agente passa a Y'. Até 220 caracteres.",
  "nota": 38,
  "veredito": "Uma linha: usar, estudar, só referência ou descartar",
  "estrelas": 1234,
  "linguagem": "TypeScript",
  "licenca": "MIT",
  "atividade": "main em abc1234 · release v1.2.0 em 01/12/2026",
  "riscos": "Uma frase com o risco principal. Até 160 caracteres.",
  "casos_de_uso": ["caso concreto 1", "caso concreto 2"],
  "aproveitar": ["padrão reutilizável 1", "padrão reutilizável 2"],
  "tags": ["agentes", "devtools"],
  "analise": "tasks/repos/owner/repo/notes/AAAA-MM-DD-analise.md",
  "aprendizado": "tasks/repos/owner/repo/concepts/<slug>.md"
}
```

Obrigatórios: `full_name`, `url`, `data`, `o_que_faz`, `na_pratica`, `nota`, `veredito`.
Recomendados: `estrelas`, `linguagem`, `licenca`, `atividade`, `riscos`, `casos_de_uso`, `aproveitar`, `tags`.
`analise` e `aprendizado` são caminhos no ai-memory, não links.
`tags`: 2–5 palavras curtas, minúsculas.

## Validação rápida

```bash
node -e "const fs=require('fs');const d=JSON.parse(fs.readFileSync('data.json','utf8'));const miss=d.items.filter(i=>!i.na_pratica||!i.veredito);console.log('ok',d.items.length,'faltando',miss.length)"
```

Se um item antigo não tiver `na_pratica`, o painel ainda renderiza — mas a próxima análise deve preencher.
