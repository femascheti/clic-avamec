# Como integrar Computação ao Currículo

Site estático do curso CLIC-AVAMEC, a partir do protótipo no Figma. O build atual exporta 65 telas: 6 de entrada e encerramento (E1 a E4, F-01 e F-02) e 16, 18, 9 e 16 telas nos módulos 1 a 4. Sumário (`/sumario/`) e créditos (`/creditos/`) são páginas à parte. Várias telas têm partes internas percorridas por Continuar e Voltar (as telas-passo do Módulo 4, por exemplo), sem mudar de endereço.

## Executar

Requer Node.js. Não há dependências para instalar (o `package.json` não declara nenhuma).

```sh
npm run dev
```

`npm run dev` e `npm run preview` executam o mesmo `server.mjs`, que primeiro roda o build e depois serve `dist/` em `http://127.0.0.1:4173`. Para outra porta, use `PORT=4192 npm run dev`. Para gerar apenas os arquivos de publicação, execute `npm run build`; o resultado fica em `dist/`, com um diretório e um `index.html` por endereço.

Em `localhost` e `127.0.0.1`, o site exibe uma simulação do cabeçalho do site do CLIC, só para avaliação local (`public/clic-header-mock.js`). `?avamec` no endereço a oculta e `?site` a traz de volta, por sessão. Fora do localhost ela não aparece.

## Organização

```
build.mjs            gera dist/ (ver "Build")
server.mjs           roda o build e serve dist/ (sem cache)
vercel.json          comando de build, pasta de saída e cabeçalhos HTTP
content/curso.json   todo o conteúdo do curso
public/              o que vai para dist/ sem transformação
  index.html         casca única: cabeçalho, <main>, diálogos e as folhas de estilo
  app.js             roteamento, renderização, menu lateral, Sumário, percurso, balões, modais, anotações
  composition.js     montagem das telas por código (composeScreen) e transições entre telas
  m1-*, m2-*, m3-*, m4-*   um .js e/ou .css por tela ou família de telas
  curso-fim.*        telas finais F-01 e F-02 (confetes, selo e cartões); curso-final.js guarda os textos delas
  mobile-*.css       ajustes de celular por módulo
  tokens.css, app.css, course-components.css, module-layout.css, grouped-screens.css, composition.css   base visual
  assets/            gráficos do Figma (figma-*.svg), fotos em WebP, logos, fontes e subpastas por assunto
REVISAO.md           registro histórico das primeiras rodadas de revisão (24/11/2026)
```

### Build

`node build.mjs` copia `public/` e `content/curso.json` para `dist/` e, para cada tela, grava `index.html` (a mesma casca, com o `<title>` da tela) no endereço `path` e também em `legacyPath`, quando existe. Grava ainda `/sumario/`, `/creditos/`, uma página por endereço de cada alias e `404.html`. O build falha se um alias apontar para uma tela inexistente.

### Conteúdo (`content/curso.json`)

- `screens`: as 65 telas, na ordem do percurso (Voltar e Continuar seguem essa ordem). Cada uma tem `code` (por exemplo `M4-06`), `path` (endereço atual), `legacyPath` (endereço antigo, como `/e1/`), `title`, `module` (0 a 4), `figma` (nó de origem, só referência) e `body` (árvore de nós `{tag, props, children}` com o texto e a estrutura do Figma).
- `aliases`: 30 códigos de telas que foram reunidas em outras (por exemplo `M4-19`, hoje parte de `M4-18`). Cada alias tem `code`, `target` (tela de destino) e `paths` (endereços antigos que continuam abrindo a tela de destino). Os códigos de alias também valem na URL (`/m4-19/`) e no campo `screens` de `tips`.
- `summary`: os quatro módulos do Sumário, do menu lateral e do painel "Percurso", com título e os itens `[rótulo, código]`.
- `tips`: balões de definição e de fonte. Cada um tem `term`, `type`, `definition`, `link` opcional e `screens` (códigos de tela canônicos onde o termo recebe o balão).
- `variants`: slides usados por carrosséis e por telas compostas (`SlidesM103Desktop` e assim por diante), lidos por `data-carousel` no corpo da tela ou diretamente pelos módulos `m3-*` e `m4-*`.
- `modals`: conteúdo dos modais de Papert, Freire, Piaget, Engrenagens e Rotinas de pensamento. Os modais do Caramelo e do Novelo são montados em `app.js` e `caramelo-modal.js`.
- `animation`: quadros, faíscas e dimensões da animação de M1-02b (`coloring-animation.js`).
- `understandings`, `axes`, `markers`, `courseTitle`: as cinco grandes compreensões, os três eixos, os ícones das bolotas (laranja atual, verde visto, lilás novo) e o título do curso.

### Como as telas são montadas

`app.js` lê o endereço, encontra a tela (por `path`, `legacyPath`, alias ou código na URL), converte o `body` em elementos (`renderNode`) e entrega o resultado a `composeScreen` em `composition.js`. Essa função escolhe, pelo código da tela, o módulo que reorganiza o corpo (por exemplo `composeM4Passo1` para `M4-06`) ou uma composição própria (abertura, boas-vindas, Sumário de compreensões e outras). Telas sem composição própria mantêm o corpo vindo do JSON. Depois disso, `app.js` acrescenta o menu lateral, a navegação Voltar e Continuar, os campos de anotação, os balões de `tips` e os destaques.

As telas-passo do Módulo 4 e as telas finais usam `mountStepScreen` (`m4-passo1.js`): partes com `data-part`, submenu à direita e Continuar e Voltar que avançam as partes antes de mudar de tela.

### Dados no navegador

Tudo fica em `localStorage`, com o prefixo `clic-avamec:`: `vistas` (códigos das telas vistas), `ultima` (última tela), `nota:<tela>:<campo>:<índice>` (anotações) e `caramelo-atividade`. O menu lateral recolhido fica em `sessionStorage` (`clic-rail-collapsed`). Não há login, servidor de aplicação nem rastreadores. As atividades não bloqueiam o avanço.

## Publicação

O código do site é publicado a partir desta pasta no repositório público `femascheti/clic-avamec`, branch `main`. A Vercel usa `npm run build`, com saída em `dist/` e sem framework (`vercel.json`); `dist/`, `.vercel/` e `node_modules/` ficam fora do git (`.gitignore`). `vercel.json` também define `X-Content-Type-Options`, `Referrer-Policy` e cache de uma hora para `/assets/`.

Para desfazer uma versão, restaure o commit desejado na branch `main` e publique de novo. O histórico de deploys da Vercel também permite promover uma publicação anterior.

## Fontes e créditos

Referência visual: https://www.figma.com/design/AM7X96pTWPps7viQql0LmP/CLIC-AVAMEC?node-id=5-5.

As fotografias seguem `rsc/referencias.md`, fornecido pela autora. A página `/creditos/` reúne autoria, fontes, licenças e a indicação de conversão para WebP. A Rubik acompanha sua licença OFL em `public/assets/LICENCA.txt`; os ícones adaptados têm aviso em `public/assets/composicao/LICENCAS-ICONES.txt`. Os links externos do curso apontam para `clic.tltlab.org`, `tltlab.org` e `www.tc.columbia.edu`, além das fontes das fotos (Unsplash, Wikimedia Commons, Creative Commons) e do vídeo citado em M2-11. Todos abrem em nova aba, com `rel="noopener noreferrer"`.

## Licenças

- **Código** (`build.mjs`, `server.mjs`, `public/*.js` e `public/*.css`): MIT, em `LICENSE`.
- **Texto e material didático**: CC BY 4.0, em `LICENSE-CONTEUDO.md`.
- **Fotografias, fonte, ícones e marcas**: não entram nessas duas licenças e mantêm a de origem. Detalhes em `LICENSE-CONTEUDO.md` e na página `/creditos/`.

O titular dos direitos e a escolha das licenças ainda dependem de confirmação do TLTL.
