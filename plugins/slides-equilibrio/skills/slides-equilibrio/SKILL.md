---
name: "slides-equilibrio"
description: "Cria slides no padrão visual da Equilíbrio Contabilidade a partir de texto, planilha ou PDF do usuário, entregues como artefato Slides do Claude."
---

# Slides no padrão Equilíbrio Contabilidade

O usuário envia um texto e recebe um ou mais slides **como artefato Slides do Claude** (e não como arquivo .pptx, salvo pedido explícito do arquivo) com o design do modelo oficial da Equilíbrio: azul `006EB8` dominante, fundo cinza-claro `F4F4F4`, títulos em **Sora ExtraBold**, textos em **Sora**, círculos numerados, etiquetas em pílula e rodapé azul com o logo.

O design inteiro já está codificado no gerador `equilibrio.js`, guardado no artefato **Kit de Slides Equilíbrio** junto com os logos. São 16 modelos de página, tirados do template oficial. **Não redesenhe nada à mão.** O trabalho é organizar o texto do usuário nos campos dos modelos, gerar, conferir e entregar.

## Formato de entrega: artefato Slides (padrão)

**Os slides são sempre criados como artefato Slides do Claude, nunca como arquivo .pptx.** Só gere .pptx se o usuário pedir explicitamente o arquivo (por exemplo, "em PowerPoint" ou ".pptx"); nesse caso, siga as seções 1 a 7 abaixo. Para "faça os slides", "faça uma apresentação" ou "faça aqui pelos artefatos", use o fluxo desta seção e não rode o `equilibrio.js`.

### Fluxo
1. Leia o material do usuário (planilha, PDF, texto) antes de abrir o tipo Slides. Se o material tiver números, confira as contas por script.
2. Liste os tipos de artefato (`list_types`), pegue o tipo **Slides** e crie o deck uma vez com `create_from_type` (slug do tipo e título). Depois leia as instruções que ele devolve e siga o formato de slide dele (tela de 1920×1080, estilos inline, um arquivo `project/slides/<id>.html` por slide e um `project/deck.json`).
3. **Design system:** use o artefato "Equilíbrio Contabilidade" (ache com `list_artifacts` e tipo "Design System"). Leia `project/README.md` e `project/tokens.json` com `read_file`, um caminho por chamada. Instale no deck: `copy_file` de `project/tokens.json` para `project/ds/equilibrio/tokens.json` e um registro em `designSystems` do `deck.json` (`namespace` "equilibrio", `artifact` com o endereço do sistema, `version`).
4. **Fonte:** Sora, em `faces` do `deck.json` com `href` `https://fonts.googleapis.com/css2?family=Sora:wght@400..800&display=swap`.
5. **Logos:** pegue `logo-azul.png` e `logo-branco.png` do kit (passo 1 abaixo) e suba com `upload_asset`; use o `/_blob/<id>` devolvido. O logo branco vai sobre petróleo ou azul (cerca de 420×84 px); o azul, sobre fundo claro.
6. Escreva os arquivos em uma pasta de trabalho e publique com `publish_files` em modo `patch`, sempre com o `base_version` mais recente. Mudanças depois: leia o `deck.json` antes, mantenha o que o usuário editou e não recrie slides que ele excluiu.

### Visual (HTML)
- Cores: fundo `#f4f4f4`, cartões `#ffffff`, texto `#1f2b33`, texto secundário `#51616c`, azul `#006eb8`, petróleo `#213e52` (capa, encerramento e no máximo um slide de destaque), linhas `#d9dee2`.
- Sora em tudo: títulos em peso 800, texto 400, rótulos 600. Nenhum texto abaixo de 24 px. Escala: 120 ou 96 (capa e encerramento), 64 (título), 32 a 36 (texto), 24 (rótulos e rodapé). Cantos de 4 a 6 px.
- Todo slide de miolo: etiqueta numerada em azul ("01 · Seção", 24 px, maiúsculas, espaçamento 4 px), título `h2` de 64 px, e rodapé fixo de 24 px com "Equilíbrio Contabilidade · <título do deck>" e o número da página, com `padding:128px 128px 160px`.
- O catálogo de modelos das seções 3 e 4 continua valendo como guia de qual composição usar (tabela, faixa com número central, grade de cartões, linha do tempo, listas lado a lado), recriada em HTML. Tabelas usam cabeçalho azul, linhas brancas e linha de total em petróleo.
- Ao inserir ou remover slides, atualize a numeração das páginas e o `sections` do `deck.json`.
- Material de terceiros (e-books, estudos) entra com a fonte citada no rodapé do slide.
- Não renderize nem confira o artefato depois de publicar, a menos que o usuário peça; avise na entrega que o visual não foi conferido.

### Entrega
Responda com o link do artefato e um resumo curto: o que o deck mostra, pendências (contatos, material faltando) e que o visual não foi aberto para conferência.

---

**As seções 1 a 7 abaixo valem apenas quando o usuário pedir o arquivo .pptx.**

## Como o design se comporta: disposição fixa, posições fluidas

- **A disposição dos elementos é fixa.** Em cada layout, a ordem e o alinhamento dos elementos seguem o modelo: o que fica à esquerda continua à esquerda, a linha decorativa continua presa ao título, os cartões continuam lado a lado.
- **As posições e os tamanhos são fluidos.** O gerador mede cada texto com as larguras reais da fonte Sora. Um título longo quebra em mais linhas e empurra para baixo a linha decorativa, o texto e os blocos seguintes. Cartões, faixas, grades e tabelas crescem com o conteúdo, e os itens de listas se redistribuem no espaço livre. Um texto curto deixa o bloco mais compacto.
- **Se não couber até o rodapé**, o gerador reduz levemente as fontes e refaz o slide. Se mesmo assim passar do limite, ele imprime um `AVISO` no terminal. Nesse caso, encurte o texto, troque de layout ou divida o conteúdo em dois slides.

## 1. Buscar o kit (uma vez por sessão; o `equilibrio.js` só é usado para .pptx, e os logos servem também para o artefato)

Use a ferramenta Artifact com `action: "read"`:

- `url`: `https://claude.ai/artifact/5z6D89ktmSf1pGxT42Asyy`
- `paths`: `["equilibrio.js", "logo-azul.png", "logo-branco.png"]`
- `out_dir`: uma pasta de trabalho, por exemplo `./kit-equilibrio`

Os três arquivos precisam ficar na mesma pasta (o gerador lê os logos ao lado dele). Se o artefato não puder ser lido, diga isso ao usuário e pare; não tente recriar o design de memória.

Depois, prepare o ambiente:

```bash
node -e "require('pptxgenjs')" 2>/dev/null || npm install pptxgenjs
# Fontes Sora e Figtree, só para a conferência visual ficar fiel
if ! fc-list | grep -qi "Sora"; then
  T=$(mktemp -d) && (cd "$T" && npm pack @expo-google-fonts/sora @expo-google-fonts/figtree >/dev/null 2>&1 && for f in *.tgz; do tar xzf "$f"; done)
  mkdir -p ~/.fonts && cp "$T"/package/*/Sora_*.ttf "$T"/package/*/Figtree_*.ttf ~/.fonts/ 2>/dev/null; fc-cache -f >/dev/null
fi
```

Se o `pptxgenjs` estiver instalado numa pasta diferente da do gerador, rode com `NODE_PATH=<pasta>/node_modules`.

## 2. Ler o texto e decidir os slides

- **Texto curto ou uma única ideia → 1 slide.** Quando o usuário pede "um slide", não transforme isso em apresentação.
- **Texto longo ou com várias partes → um slide por ideia.** Só inclua `capa` e `encerramento` se for uma apresentação completa ou se o usuário pedir.
- **Preserve o conteúdo do usuário.** Pode resumir e enxugar frases, mas não invente números, serviços, prazos ou promessas. Se faltar algo essencial (como os contatos no encerramento), pergunte ou omita o campo.
- Títulos sem ponto final, com iniciais maiúsculas como no modelo ("Gestão Fiscal e Tributária").
- Português do Brasil, tom profissional e direto. O modelo usa Lorem Ipsum de propósito: o tom vem do texto do usuário, nunca de frases prontas.

## 3. Escolher o modelo de cada slide pelo conteúdo

**A ordem do template não é a ordem da apresentação.** Os modelos podem aparecer em qualquer ordem, repetidos ou não. Para cada slide, olhe a forma do conteúdo daquele slide e escolha o modelo que melhor a representa:

| Se o conteúdo do slide é… | Use |
|---|---|
| Abertura, nome da proposta ou do tema | `capa` |
| Um parágrafo explicativo + conceitos com rótulo (missão/visão, objetivo/escopo) | `texto_topicos` |
| Um tema forte com poucos pontos numerados | `painel_lateral` |
| Serviços, planos ou produtos com categoria | `grade_tags` |
| 4 tópicos ou rotinas paralelos, com descrição | `grade_numerada` ou `marcadores` |
| Um processo, metodologia ou passo a passo | `etapas` (vertical, com texto ao lado) ou `linha_tempo` (horizontal) |
| Cronograma com datas/semanas/fases rotuladas | `trilha` ou `linha_tempo` |
| Palavras-chave ou benefícios curtos | `marcos` |
| Uma frase de impacto ou citação | `destaque` |
| Um número ou resultado central + dois lados (antes/depois, problema/solução) | `faixa` |
| Duas opções para comparar em poucos atributos (planos, cenários) | `comparativo` |
| Duas listas de itens curtos lado a lado (entra / não entra, inclui / não inclui, documentos exigidos / dispensados), com ou sem uma observação final | `listas_nota` |
| Valores, honorários, simulações, demonstrativos, ou vários itens × vários atributos | `tabela` |
| Chamada final, contatos | `encerramento` |

Regras de desempate:
- Números organizados em linhas e colunas (mais de 2 colunas de valores, ou mais de 3 linhas) vão para `tabela`, não para `comparativo` nem para listas.
- Duas opções descritas em texto corrido ficam em `comparativo`; duas opções comparadas em 4+ atributos ficam em `tabela`.
- Dois grupos de itens em lista (marcadores), sem descrição longa por item, ficam em `listas_nota`, não em `comparativo`.
- Quando dois modelos servem, prefira variar: não use o mesmo modelo em slides seguidos se outro também couber.
- A `capa` vem primeiro e o `encerramento` por último quando existirem; o miolo segue a ordem do texto do usuário, não a ordem do catálogo.

## 4. Catálogo de modelos (campos)

Campos comuns: `secao` (rótulo pequeno no topo, vira "01 SEÇÃO"; a numeração é automática e a capa não conta; use `"numero": ""` para mostrar só o texto; omita `secao` para não exibir), `titulo` e `notas` (anotações do apresentador, opcional).

Os tamanhos indicados são referências de conforto, não limites rígidos: o layout se adapta a textos maiores ou menores. Ainda assim, slides enxutos ficam melhores. Prefira títulos de até 2 linhas e descrições de 1 a 3 linhas por item.

| Modelo | Visual | Campos | Referência de tamanho |
|---|---|---|---|
| `capa` | Painel azul à esquerda, logo, etiqueta, título grande, linha e frase | `etiqueta`, `titulo`, `subtitulo` | título até ~70 car.; subtítulo até ~150 |
| `texto_topicos` | Título sublinhado e parágrafo à esquerda; blocos rotulados à direita | `titulo`, `texto`, `itens[{rotulo, texto}]` (2–4) | texto até ~350; item até ~150 |
| `painel_lateral` | Painel azul com número grande e título; itens "01." à direita | `titulo`, `destaque` (número grande; padrão = nº do slide), `texto` (opcional), `itens[{titulo, texto}]` (2–4) | item: texto até ~130 |
| `grade_tags` | Grade 2x2 com cruz azul e etiquetas em pílula | `titulo`, `subtitulo`, `itens[{etiqueta, titulo, texto}]` (2 ou 4) | etiqueta até ~14; item: texto até ~140 |
| `grade_numerada` | Grade 2x2 com cruz azul e pequenos círculos numerados | `titulo`, `subtitulo`, `itens[{titulo, texto}]` (2 ou 4) | item: texto até ~140 |
| `etapas` | Texto à esquerda; círculos empilhados à direita, o último preenchido | `titulo`, `texto`, `itens[{titulo, texto}]` (2–4) | item: texto até ~100 |
| `linha_tempo` | Círculos sobre uma linha horizontal, textos centralizados | `titulo`, `subtitulo`, `itens[{titulo, texto}]` (3–4) | item: texto até ~110 |
| `marcos` | Círculos com hastes verticais e rótulos curtos | `titulo`, `subtitulo`, `itens` (3–5; strings, ou `{titulo, texto}`) | rótulo até ~30; texto até ~60 |
| `destaque` | Fundo azul, cartão branco com título e citação, colunas brancas | `titulo`, `citacao`, `nota` (canto superior direito, opcional), `itens[{rotulo, texto}]` (2–3) | citação até ~200; item até ~100 |
| `faixa` | Faixa azul larga com a mensagem central; 2 colunas com linha no topo (azul e marinho); linha final de dados | `titulo`, `subtitulo`, `faixa{rotulo, texto}`, `colunas[{titulo, texto}]` (2), `rodape_esq{rotulo, texto, destaque}`, `rodape_dir{rotulo, texto}` (rodapés opcionais) | faixa texto até ~60; coluna até ~110 |
| `comparativo` | Título, texto e citação à esquerda; 2 cartões (azul cheio x branco contornado) | `titulo`, `texto`, `citacao`, `rotulo` (acima dos cartões), `cards[{rotulo, tag, titulo, texto, rodape}]` (2), `legenda` | card: título até ~25, texto até ~130 |
| `listas_nota` | Título no topo; 2 cartões brancos lado a lado com título colorido (o 1º em azul, o 2º em cinza) e lista de marcadores; faixa marinho com a nota embaixo. A largura de cada cartão acompanha a quantidade de texto | `titulo`, `subtitulo` (opcional), `colunas[{titulo, itens[]}]` (1–2), `nota{rotulo, texto}` (opcional; o rótulo sai em negrito, seguido de ":") | até ~6 itens por cartão; item até ~90; nota até ~140 |
| `trilha` | Título grande e texto à esquerda; linha vertical com marcos rotulados | `titulo`, `texto`, `itens[{rotulo, titulo, texto}]` (2–4) | item: texto até ~130 |
| `marcadores` | Título e subtítulo; tópicos em grade com marcador e haste vertical | `titulo`, `subtitulo`, `itens[{titulo, texto}]` (2–4) | item: texto até ~160 |
| `tabela` | Título sublinhado e subtítulo; tabela com cabeçalho azul, linhas brancas com borda cinza e linha de total em azul negrito | `titulo`, `subtitulo`, `colunas` (cabeçalhos, 2–6), `linhas` (lista de listas, uma por linha), `total` (opcional, mesma quantidade de colunas), `alinhar` (opcional: `"left"`/`"center"`/`"right"` por coluna) | até ~8 linhas; 1ª coluna até ~40 car. |
| `encerramento` | Fundo azul, chamada final, contatos e logo | `titulo`, `texto`, `contatos[{rotulo, valor}]` (até 3) | texto até ~220 |

Sobre a `tabela`: por padrão a 1ª coluna fica à esquerda e as demais à direita (valores). Para colunas de texto ("Incluso", "Trimestral"), passe `alinhar` com `"center"`. Valores em formato brasileiro (`1.234,56`, `R$ 490`). Se passar de ~8 linhas, divida em dois slides ou agrupe linhas.

## 5. Gerar (só para .pptx)

Escreva o `spec.json` e rode o gerador:

```json
{
  "titulo": "Planejamento Tributário",
  "slides": [
    { "layout": "faixa", "secao": "Resultado", "titulo": "Impacto do Planejamento",
      "subtitulo": "O que muda no caixa após a revisão tributária.",
      "faixa": { "rotulo": "Economia estimada", "texto": "Até 18% menos impostos" },
      "colunas": [
        { "titulo": "Antes", "texto": "Regime definido na abertura e nunca revisto." },
        { "titulo": "Depois", "texto": "Regime comparado todo ano com simulações." }
      ] },
    { "layout": "listas_nota", "secao": "Composição", "titulo": "O que Entra no Cálculo da Folha",
      "colunas": [
        { "titulo": "Entram: remuneração do trabalho", "itens": ["Salários e remunerações", "Pró-labore", "13º salário"] },
        { "titulo": "Não entram", "itens": ["Distribuição de lucros", "Aluguéis"] }
      ],
      "nota": { "rotulo": "Importante", "texto": "o Fator R é apurado mensalmente e considera os 12 meses anteriores." } },
    { "layout": "tabela", "secao": "Simulação", "titulo": "Comparativo de Regimes",
      "subtitulo": "Valores anuais em reais.",
      "colunas": ["Descrição", "Simples Nacional", "Lucro Presumido", "Lucro Real"],
      "linhas": [
        ["Impostos federais", "264.000,00", "218.400,00", "196.800,00"],
        ["ISS", "72.000,00", "72.000,00", "72.000,00"]
      ],
      "total": ["Total", "336.000,00", "290.400,00", "268.800,00"] },
    { "layout": "etapas", "secao": "Metodologia", "titulo": "Como Trabalhamos",
      "texto": "Um processo claro, do diagnóstico ao acompanhamento.",
      "itens": [
        { "titulo": "Diagnóstico", "texto": "Levantamento da situação fiscal atual." },
        { "titulo": "Simulação", "texto": "Comparação entre os regimes tributários." },
        { "titulo": "Acompanhamento", "texto": "Revisão mensal dos resultados." }
      ] }
  ]
}
```

```bash
node ./kit-equilibrio/equilibrio.js spec.json "<nome-descritivo>.pptx"
```

Leia a saída: cada linha `AVISO:` aponta um slide que passou do limite mesmo depois de reduzir as fontes. Resolva antes de entregar.

## 6. Conferir (obrigatório para .pptx)

Use os scripts da skill de PPTX (`validate.py` e `soffice.py`):

```bash
python <pptx-skill>/scripts/office/validate.py saida.pptx
python <pptx-skill>/scripts/office/soffice.py --headless --convert-to pdf saida.pptx
rm -f conf-*.jpg && pdftoppm -jpeg -r 110 saida.pdf conf && ls "$PWD"/conf-*.jpg
```

Olhe cada imagem procurando texto cortado ou saindo da caixa, sobreposição, conteúdo encostando no rodapé, palavras quebradas no meio e itens faltando. Confira também se o modelo escolhido combina com o conteúdo (por exemplo, uma comparação não deve ter caído numa lista, e números em grade devem estar numa tabela). Corrija **encurtando o texto, trocando de modelo ou dividindo o slide**, nunca mexendo em cores, fontes ou na disposição do modelo. Renderize de novo só depois de corrigir.

## 7. Entregar (só para .pptx)

Envie o `.pptx` com SendUserFile e uma linha dizendo quantos slides foram gerados e quais modelos foram usados. Na primeira entrega da conversa, avise em uma frase que o arquivo usa a fonte **Sora** (gratuita, do Google Fonts): no PowerPoint ela precisa estar instalada no computador, e no Google Slides já está disponível.

## Contatos do encerramento

O gerador sai sem linha de contatos por padrão. Se o usuário informar os contatos oficiais da Equilíbrio, passe-os em `contatos` no spec. Nunca use os contatos fictícios do modelo original.