# Trilha de IA

Plataforma pessoal de estudos do Vinicius (computação, IA, agentes, Claude Code).
Uso só pessoal. Começou como um roadmap e cresce aos poucos, em iterações, até virar
um "mapa gigante" de estudos onde ele organiza o que estuda e usa IA para aprender.

O projeto é evolutivo: as ideias não são fechadas e mudam conforme o uso. Quando uma
funcionalidade, regra ou estrutura mudar, atualize este arquivo no mesmo commit.

Responda sempre em português.

## Estrutura

- `index.html`: o site inteiro (HTML, CSS e JS num arquivo só, sem build).
- `glossario.json`: verbetes do glossário, carregados por `fetch`.
- `.claude/skills/glossario/SKILL.md`: como pesquisar e escrever um verbete.
- `.github/workflows/glossario.yml`: Action que escreve um verbete a partir de uma
  issue `Glossário: <termo>` com a etiqueta `glossario` (usa o secret
  `CLAUDE_CODE_OAUTH_TOKEN`), valida o JSON, commita na `main` e fecha a issue.

Publicado no GitHub Pages a partir da `main` (pasta raiz):
https://viniciusvasconceloss.github.io/trilha-ia/ (atualiza cerca de 1 min após o push).

## Como o site funciona

- Abas: **Mapa** (metrô que cabe na tela, sem scroll), **Trilhas e materiais**
  (hash = id da estação) e **Glossário** (`#glossario` e `#glossario/<id>`).
- Linhas: azul (essencial, na ordem), amarela (avançado), verde (além do Claude),
  ramal cinza (extras). Dados no script: `LINES`, `GROUPS`, `ST` (posição das
  estações), `PATHS`, `NAMES`, `T` (trilhas e materiais) e `QUIZ`.
- Material em `T`: `[id, título, tipo, autor, duração, idioma, url, nota]`.
- Vídeos e playlists do YouTube abrem num player embutido no card (`ytEmbed`,
  youtube-nocookie, com "Apagar a luz" e "Modo teatro"). O resto abre em nova guia.
- Cada estação tem avaliação (`QUIZ`: múltipla escolha + perguntas abertas, que
  viram prompt em claude.ai/new?q=). Estação nova precisa de entrada no `QUIZ`.
- "Perguntar à IA" abre Claude.ai ou ChatGPT com o contexto do material.
- Tema claro e escuro: cores só por variáveis CSS (`--bg`, `--ink`, `--card`...)
  com `html[data-theme=dark]`; a escolha fica em `localStorage` (`tema`). Em SVG use
  `style="stroke:var(...)"`, não o atributo.
- O script principal é um bloco `{...}` (nada global; o estado exposto fica em
  `window.TRILHA`). Um `const`/`let` duplicado quebra o site inteiro.

## Progresso

Fica fixo no código, no topo do script:

- `ESTUDADOS`: ids dos materiais já estudados.
- `AVALIACOES`: `idDaEstação: ['acertos/total', 'AAAA-MM-DD']`.

Quando o Vinicius disser que terminou algo, adicione o id, faça o commit e o push.

## Glossário

Dicionário de **qualquer** termo que ele quiser entender, não só os das trilhas.
A ligação com uma trilha (`estacao`, `materiais`) é opcional e aparece só como
referência. Tem design próprio de dicionário (fonte Source Serif 4), independente
do estilo metrô. Campos de cada verbete: ver a skill. Termos chegam pelo chat ou pelo
botão "Pedir ao Claude" (abre a issue da Action). `revisado: true` só ele marca.

## Regras

- **Nunca mude o id** de um material ou verbete existente: o progresso depende dele.
- Só materiais gratuitos (cadastro grátis tudo bem) e só links diretos, nunca links
  de busca. Confirme cada link novo abrindo a página antes de adicionar.
- Uso só no computador (Chrome desktop). Não precisa testar no celular.
- Mantenha a identidade visual: fonte Overpass, mapa em estilo metrô, site enxuto e
  sóbrio, sem cara de "slop" de IA (nada de caixas coloridas, bordas laterais
  coloridas, cantos muito redondos). Não troque o design sem ele pedir.
- Funcionalidade nova e maior: primeiro um protótipo com prints numa branch ou PR,
  antes de ir para a `main`. Ajustes pequenos podem ir direto.
- Teste o site antes de cada push (abrir no Chrome, sem erro no console) e diga em
  uma linha o que mudou.

## Rodar localmente

Não há build nem dependências. O mapa e as trilhas funcionam abrindo o `index.html`
direto, mas o glossário usa `fetch`, que não funciona em `file://`. Use um servidor:

- VS Code: extensão **Live Server** (botão "Go Live"), ou
- `python3 -m http.server 8000` e abra http://localhost:8000

Para validar o glossário: `python3 -m json.tool glossario.json > /dev/null`.

## Limites conhecidos

- A assinatura do Claude (Pro/Max) não pode ser ligada a um site ou app de
  terceiros; por isso a IA no site abre Claude.ai/ChatGPT em vez de responder dentro
  dele. Resposta dentro do site exigiria chave da API.
- O Pages publica da `main`; workflows de issue só rodam do branch padrão (`main`).
- Ativar o Pages, trocar o branch padrão e criar secrets só o Vinicius faz, em
  Settings do repositório.

## Próximos passos (ideias, nada fechado)

Conversar com agentes (Claude e outras contas dele) dentro do próprio app.
Referência de visão: https://www.youtube.com/watch?v=nfTDljFG2g0
