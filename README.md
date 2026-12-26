# Textonance para Chrome

Distribuição da extensão do [Textonance](https://textonance.vercel.app). O aplicativo envia o áudio da aba selecionada para transcrição e organiza o texto na sua Biblioteca.

## Instalação manual

1. Baixe **textonance-chrome.zip** na [versão estável mais recente](https://github.com/drathayde/textonance-ext/releases/latest).
2. Extraia o ZIP em uma pasta permanente.
3. No Chrome, abra `chrome://extensions` e ative o modo do desenvolvedor.
4. Clique em **Carregar sem compactação** e selecione a pasta que contém `manifest.json`.
5. Entre no Textonance, abra a aba do vídeo e clique no ícone da extensão. Inicie a gravação somente quando tiver autorização para gravar.

## Atualização

Termine a gravação e aguarde os envios pendentes. Extraia a nova versão na mesma pasta de antes, mesmo que ela tenha outro nome, e clique em **Recarregar** na página de extensões do Chrome. Mantenha o mesmo perfil. Assim a extensão conserva os dados e as permissões.

A versão e o resumo SHA-256 do arquivo estão na publicação. Use o arquivo **textonance-chrome.zip**. Durante a troca de nome, a publicação traz também o mesmo arquivo com o nome anterior, para links antigos continuarem válidos. Os arquivos automáticos de código-fonte do GitHub contêm apenas o material de distribuição.
