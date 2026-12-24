# Igor Figueiredo · Portfólio

Desenvolvedor Full Stack · TypeScript · Node.js · React · Python

**Site:** https://igorfigueiredo28.github.io

## O que tem no site

- Projetos em destaque: FrogShare, MCP do Microsoft Teams, Confere e LaneGG.
- Estudo de caso do FrogShare em https://igorfigueiredo28.github.io/frogshare: arquitetura, decisões medidas e o monitoramento em produção. Ele aparece no menu e numa faixa no card do FrogShare.
- Vídeos do FrogShare em uso: um curto em loop no card e o completo no estudo de caso, com legendas em português e inglês (`video/`).
- Outros projetos: Caderno ICMS, FrogAgenda, FrogPad e Fotograma.
- Stack, experiência, formação e idiomas.
- Currículo de desenvolvedor em PDF, em português e inglês (`curriculo-ats/`).

## Como é feito

- HTML, CSS e JavaScript puro, sem build: a página principal (`index.html`) e o estudo de caso (`frogshare.html`), que usam as mesmas escolhas de tema e idioma.
- Endereços sem `.html`: o GitHub Pages serve `frogshare.html` em `/frogshare`, então os links usam esse endereço. Quem chega pelo antigo `/frogshare.html` vê o endereço limpo na barra.
- Carregamento entre as páginas: ao clicar num link interno, o IF do logo enche até a próxima página ficar pronta (fontes e imagens visíveis) e volta para a barra. Fica no bloco "carregamento entre as páginas", igual no `index.html` e no `frogshare.html`, e vale para qualquer link interno.
- Tema claro/escuro seguindo o sistema, com botão para trocar.
- Português e inglês: o texto em inglês fica no atributo `data-en` de cada elemento, e o botão PT | EN troca tudo.
- A prévia do link no LinkedIn e no WhatsApp usa `img/og.png` (1200 × 630).
- O vídeo do card só carrega e toca quando aparece na tela, tem botão de pausa e não toca sozinho para quem pede menos movimento ou economia de dados. O do estudo de caso só baixa quando a pessoa toca na capa.
- O print do Confere foi feito com dados fictícios.
- Publicado pelo GitHub Pages a cada push na `main`.
