# Agenda do Governo (agendadogoverno.com.br)

Blog com posts diários, sem limite por dia, escrito por IA a partir da Folhinha do Brasil. Site estático no GitHub Pages, branch `main`, pasta raiz. Detalhes: `README.md`.

## Aqui
- `posts.json`, `post/` e `sitemap.xml` são do robô `post.yml` (`tools/post.py`). Não editar à mão.
- Mudar o visual: edite o `index.html` e rode `python3 tools/post.py --montar`, que refaz as páginas de todos os posts.
- No `index.html`, não mexer entre os marcadores DATA, POST, AGENDA e ARQUIVO.
- Os links de fonte nunca vêm do modelo. Só fonte oficial, tom neutro, e a página diz que o texto é de IA.

## Regras de todos os sites
- Textos em português do Brasil. Na tela, escreva "notificação", nunca "aviso".
- `git pull --rebase` antes de editar e antes do push: há robôs e tarefas publicando nos repositórios. Nada de comando destrutivo no git.
- Só entra informação com fonte. Nada de segredo, senha ou dado de cliente aqui: o repositório é público.
- Mudou visual ou código: abrir em 375 e 414 px, no claro e no escuro, sem rolagem lateral, sem erro de JavaScript e sem imagem quebrada. Depois do push, conferir se o GitHub Pages publicou.
- Não apagar `CNAME`, `google5dd4744fd3b29297.html` (Search Console) nem os ícones da raiz.
- Padrão completo: `.github/PADRAO-SITES.md` no repositório lotoavenida e `PADRAO.md` no Bolaoloteca.
