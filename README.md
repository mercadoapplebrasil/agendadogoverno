# agendadogoverno.com.br

Blog com um post por dia, escrito por IA a partir de notícias já conferidas. Site estático no GitHub Pages (branch main, raiz).

- `index.html`: a página. O robô só troca o que fica entre os marcadores DATA, POST, AGENDA e ARQUIVO.
- `post/AAAA-MM-DD-titulo/`: a página própria de cada post, com endereço fixo. O robô grava todas a partir do `index.html`; não editar à mão. Para mudar o visual, edite o `index.html` e rode `python3 tools/post.py --montar`.
- `sitemap.xml`: refeito pelo robô, com todos os posts.
- `posts.json`: todos os posts, do mais novo para o mais antigo.
- `tools/post.py` e `tools/config.json`: o robô do post do dia e as instruções de escrita.
- `.github/workflows/post.yml`: roda o robô todo dia. Precisa do segredo `ANTHROPIC_API_KEY` do repositório.

Aberto em 28/12/2026 (versão 1.0). `google5dd4744fd3b29297.html` verifica o Search Console (não apagar).

O robô tem mais de um horário porque o GitHub atrasa. Ele só escreve se houver notícia que não estava no último post, e no máximo um post por dia.
