# Engajamento Commit

Dashboard que mostra quem do time (#commeting) curtiu e comentou nos posts do Instagram da @commitjunior.

Acesse o site: [engajamento-commit.vercel.app](https://engajamento-commit.vercel.app).

## Como usar
- `membros.json`: lista de membros do Slack e o @ de cada um no Instagram.
- `posts/*.json`: um arquivo por post (`curtidas`, `comentarios`, `nomes`). Opcional: `textos`, com o texto de cada comentário por @ (`{"@": ["texto", ...]}`), que aparece na tela do post.
- `python3 build.py` junta tudo em `data.js`.
- Abra `index.html` no navegador.
- O botão **Ver posts** (ou um clique num ponto do gráfico) abre cada post com quem curtiu, quem comentou e quais membros não engajaram. O link fica em `#post/<id>` para compartilhar.
