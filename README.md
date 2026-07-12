# hpzynha — acervo de fanfics

Site simples para hospedar a lista das suas fanfics no GitHub Pages e distribuir um link único.

## Arquivos

- `index.html` — estrutura da página
- `style.css` — visual (tema esmeralda/dourado, estilo "seção reservada")
- `script.js` — **é aqui que você adiciona fanfics novas.** No topo do arquivo tem a lista `fanfics`, com dois exemplos de placeholder. Copie um bloco, cole antes do `];`, preencha os campos e salve.

## Como publicar no GitHub Pages (repositório já criado)

1. Suba estes 3 arquivos (`index.html`, `style.css`, `script.js`) para a raiz do repositório `fanfic` que você já criou.
   - Pelo site do GitHub: abra o repositório → **Add file → Upload files** → arraste os 3 arquivos → **Commit changes**.
2. No repositório, vá em **Settings → Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
4. Em **Branch**, selecione `main` (ou `master`) e a pasta `/ (root)** → **Save**.
5. Espere 1–2 minutos. O link do site vai aparecer no topo dessa mesma página de Settings → Pages, no formato:
   `https://hpzynha.github.io/fanfic/`

Esse é o link que você distribui pra quem pedir.

## Para editar depois

Sempre que quiser adicionar uma fic nova, edite só o `script.js` (a lista `fanfics` no topo), suba a versão nova pelo mesmo caminho de **Add file → Upload files** substituindo o arquivo, e o GitHub Pages atualiza sozinho em cerca de 1 minuto.
