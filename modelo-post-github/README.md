# Modelo de Post

Editor local para criar artes de texto para o feed do Instagram. A exportação gera uma imagem PNG de 1080 × 1350 pixels, no formato 4:5.

## Como usar

1. Abra o arquivo `index.html` no navegador.
2. Digite sua frase em **Texto do post**. Use **Adicionar emoji** ou cole um emoji direto no texto.
3. Preencha o nome e o perfil. Se quiser, selecione uma foto e marque **Mostrar selo de verificado** para incluir o ícone gráfico na arte.
4. Escolha **Preto**, **Branco**, **Amarelo** ou **Outra cor**. A cor do texto se ajusta automaticamente ao fundo.
5. Confira a prévia e clique em **Baixar PNG**.

## Estrutura

O `index.html` reúne a interface, os estilos e a lógica de edição. A prévia e a exportação usam o Canvas do navegador. O editor funciona offline, sem instalação. Fotos e texto informados no formulário são processados no navegador.

## Versionamento

A versão inicial está na branch `main`. O repositório contém somente o editor, este README e as regras do `.gitignore`. A tela começa com nome e perfil genéricos e oferece um controle para escolher a foto.

Antes do primeiro push, confirme a URL, a branch padrão e o conteúdo do projeto de destino. Se o repositório já tiver histórico, preserve os arquivos e as alterações existentes e revise o que mudaria antes do envio.
