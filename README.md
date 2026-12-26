# Teleprompter

Teleprompter de navegador para ler um roteiro enquanto grava a câmera e o microfone. Inclui gravação vertical, horizontal ou quadrada, desfoque do fundo, ajustes de leitura, biblioteca de roteiros e revisão das tomadas da sessão.

## Abrir e usar

Abra o `index.html` no Chrome ou Edge, ou use o endereço publicado pelo GitHub Pages no computador ou celular. Permita o uso da câmera e do microfone, cole o roteiro e escolha o formato de gravação. Baixe suas tomadas antes de fechar a aba.

## Lapela e outras fontes de áudio

Conecte a lapela antes de ligar a câmera. Em **Áudio da gravação**, selecione **Microfone do celular ou lapela**. Se a lapela aparecer na lista, selecione-a pelo nome. Quando o celular encaminhar a lapela pelo próprio sistema, use **Padrão do aparelho**. Fale perto da lapela e confira o medidor antes de gravar.

Você também pode usar o áudio de um arquivo de vídeo ou de áudio, gravar sem som ou selecionar o som de uma aba ou do sistema quando o navegador oferecer compartilhamento com áudio. O som importado começa junto com a gravação. A imagem gravada vem da câmera.

O texto do roteiro aparece apenas na prévia. O navegador processa e grava o vídeo no dispositivo. Ao ligar o desfoque, a página baixa a biblioteca e o modelo do MediaPipe. O efeito é aplicado no navegador.

Ao encerrar a gravação, espere o aviso de que a tomada está pronta. O Teleprompter finaliza o arquivo e confere a duração no navegador. No iPhone ou iPad, usa WebM quando o navegador oferece esse formato. Nos outros casos, tenta MP4 primeiro. Se a gravação for interrompida, a página informa e disponibiliza o trecho recebido.

## Editar e publicar

O `index.html` contém a interface, os estilos e o JavaScript. Para atualizar o site, edite esse arquivo e envie o commit à branch `main`, mantendo-o na raiz. Em **Settings → Pages**, use **Deploy from a branch**, com `main` e `/ (root)`. Após o commit, confirme a publicação em **Actions** e teste o endereço HTTPS do GitHub Pages.
