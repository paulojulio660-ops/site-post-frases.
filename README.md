# Teleprompter

Teleprompter de navegador para ler um roteiro enquanto grava a câmera e o microfone. Inclui gravação vertical, horizontal ou quadrada, desfoque do fundo, ajustes de leitura, biblioteca de roteiros e revisão das tomadas da sessão.

## Abrir e usar

Abra o `index.html` no Chrome ou Edge, ou use o endereço publicado pelo GitHub Pages no computador ou celular. Permita o uso da câmera e do microfone, cole o roteiro e escolha o formato de gravação. Baixe suas tomadas antes de fechar a aba.

O texto do roteiro aparece apenas na prévia. O navegador processa e grava o vídeo no dispositivo. Ao ligar o desfoque, a página baixa a biblioteca e o modelo do MediaPipe. O efeito é aplicado no navegador.

## Editar e publicar

O `index.html` contém a interface, os estilos e o JavaScript. Para atualizar o site, edite esse arquivo e envie o commit à branch `main`, mantendo-o na raiz. Em **Settings → Pages**, use **Deploy from a branch**, com `main` e `/ (root)`. Após o commit, confirme a publicação em **Actions** e teste o endereço HTTPS do GitHub Pages.
