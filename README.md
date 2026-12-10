# Radar de repos - contrato de dados

Painel publicado: https://ci7mobcih1fyi11huppmhr8w8k.mausbot.page/

O GitHub Pages fica desativado. O painel lê os dados atuais de
`https://raw.githubusercontent.com/Kusts/radar-repos/main/data.json`.

## Quem escreve o quê

- **GitHub Ops** (automação diária, 3 repos/dia ou o que passar no filtro):
  acrescenta e atualiza itens em `data.json`.
- **Walisson**: move os cartões no painel. O movimento fica no navegador dele
  (`localStorage`), não neste arquivo - não sobrescreva nem "corrija" isso.
  Tema, densidade, filtro de classificação e ordenação também são locais.

## Regra de escrita

1. Leia `data.json`, faça `JSON.parse` e valide antes de salvar.
2. **Acrescente** objetos em `items`. Nunca remova nem reordene os existentes.
3. Não duplique `full_name`: se o repo já está na lista, **atualize** o item
   existente (dossiê mais completo) em vez de criar outro.
4. Atualize `updated_at` para a data do dia (`AAAA-MM-DD`).
5. Escreva o arquivo inteiro (UTF-8, 2 espaços) - é o único arquivo que o
   painel lê.
6. Nunca invente número, classificação ou fonte. Campo que não foi verificado
   fica ausente e o painel mostra "não verificado" onde couber.

## Classificação (obrigatória nos itens novos)

| Valor | Significado |
|---|---|
| `adotar` | Vale colocar na operação agora, com o escopo e os cuidados da análise. |
| `testar` | Vale um piloto isolado e mensurável antes de decidir. |
| `extrair` | Não adotar o projeto inteiro; reutilizar padrões, ideias ou trechos. |
| `acompanhar` | Ainda não dá para decidir; falta maturidade, evidência ou momento. |
| `descartar` | Não serve para nós: risco, licença, abandono ou escopo errado. |

A classificação é uma decisão separada da nota. Um projeto tecnicamente bom
pode ser `extrair` ou `acompanhar` se não encaixa na operação.

## Três eixos separados

- `qualidade` (0-10): engenharia do projeto - arquitetura, código, testes,
  documentação, segurança e manutenção.
- `relevancia` (0-10): quanto resolve problema real do Walisson (OpenMausBot,
  IPTV/StreamMax, VPS, automação, dev tools).
- `confianca` (0-10): quanto da análise foi verificado de fato. 9-10 = código,
  números e fontes independentes checados; 5-6 = leitura estática e fontes
  parciais; 1-4 = mostly README e alegações do autor.

A nota `/50` continua sendo a rubrica de 10 dimensões da skill
`github-repo-analysis`. Os três eixos não substituem a nota; respondem a
perguntas diferentes.

## Padrão do cartão

O cartão precisa ser entendido **sem abrir a análise**. Cada item responde,
nesta ordem:

1. **O que é** (`o_que_faz`): o problema que resolve e o que a pessoa
   instala/roda. 2-3 frases, no máximo ~300 caracteres.
2. **Na prática** (`na_pratica`): um exemplo concreto de uso, começando pela
   ação ("Você instala.", "Na sua VPS."). Até ~220 caracteres.
3. **Veredito** (`veredito`): uma linha acionável - usar, testar, estudar, só
   referência ou descartar.
4. **Casos de uso** (`casos_de_uso`): 2-3 itens concretos e ligados ao
   Walisson. Nada genérico.
5. **Risco principal** (`riscos`): uma frase com o que pode dar errado
   (manutenção, licença, maturidade, instalador). Até ~160 caracteres.

## Dossiê completo (novos itens)

O drawer do painel mostra o dossiê sem sair do Radar. Preencha:

- `como_funciona`: 2-4 frases sobre o mecanismo, não a promessa.
- `funcionalidades`: 3-6 itens concretos do que existe hoje.
- `diferenciais`: 2-4 itens que explicam por que ele é diferente.
- `aplicacoes`: 2-4 usos concretos para nós (pode repetir `casos_de_uso`).
- `limitacoes`: uma frase densa com o que impede ou encarece a adoção.
- `fontes`: lista de `{titulo, url, data}` com links reais e data de consulta.

## Formato de um item

```json
{
  "full_name": "owner/repo",
  "url": "https://github.com/owner/repo",
  "data": "2026-12-10",
  "o_que_faz": "2-3 frases simples: o problema que resolve e o que a pessoa instala/roda. Até 300 caracteres.",
  "na_pratica": "Um exemplo concreto: 'Você instala X e o agente passa a Y'. Até 220 caracteres.",
  "nota": 38,
  "veredito": "Uma linha: usar, testar, estudar, só referência ou descartar",
  "estrelas": 1234,
  "linguagem": "TypeScript",
  "licenca": "MIT",
  "atividade": "main em abc1234 - release v1.2.0 em 01/12/2026",
  "riscos": "Uma frase com o risco principal. Até 160 caracteres.",
  "casos_de_uso": ["caso concreto 1", "caso concreto 2"],
  "aproveitar": ["padrão reutilizável 1", "padrão reutilizável 2"],
  "tags": ["agentes", "devtools"],
  "classificacao": "testar",
  "qualidade": 8,
  "relevancia": 9,
  "confianca": 7,
  "como_funciona": "2-4 frases sobre o mecanismo.",
  "funcionalidades": ["funcionalidade 1", "funcionalidade 2"],
  "diferenciais": ["diferencial 1", "diferencial 2"],
  "aplicacoes": ["aplicação 1", "aplicação 2"],
  "limitacoes": "O que impede ou encarece a adoção.",
  "fontes": [
    { "titulo": "Repositório e README", "url": "https://github.com/owner/repo", "data": "10/12/2026" }
  ],
  "analise": "tasks/repos/owner/repo/notes/AAAA-MM-DD-analise.md",
  "aprendizado": "tasks/repos/owner/repo/concepts/<slug>.md"
}
```

Obrigatórios: `full_name`, `url`, `data`, `o_que_faz`, `na_pratica`, `nota`,
`veredito`, `classificacao`.

Recomendados: `estrelas`, `linguagem`, `licenca`, `atividade`, `riscos`,
`casos_de_uso`, `aproveitar`, `tags`, `qualidade`, `relevancia`, `confianca`,
`como_funciona`, `funcionalidades`, `diferenciais`, `aplicacoes`, `limitacoes`,
`fontes`.

`analise` e `aprendizado` são caminhos no ai-memory, não links.
`tags`: 2-5 palavras curtas, minúsculas.

Itens antigos sem os campos novos continuam renderizando. A próxima análise ou
atualização do mesmo repo deve completar o dossiê.

## Validação rápida

```bash
node -e "const fs=require('fs');const d=JSON.parse(fs.readFileSync('data.json','utf8'));const req=['full_name','url','data','o_que_faz','na_pratica','nota','veredito'];const miss=d.items.filter(i=>req.some(k=>i[k]===undefined));const inval=d.items.filter(i=>i.classificacao&&!['adotar','testar','extrair','acompanhar','descartar'].includes(i.classificacao));const dup=d.items.length-new Set(d.items.map(i=>i.full_name)).size;console.log('itens',d.items.length,'faltando',miss.length,'classificação inválida',inval.length,'duplicados',dup)"
```
