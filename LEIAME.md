# Conferência de entrada — União Estrutura e Escoramento

Arquivos desta pasta (suba TODOS, na raiz do repositório):
- index.html — o sistema completo (telas, regras, lista de materiais e número do WhatsApp)
- manifest.webmanifest, sw.js, icon-192.png, icon-512.png — permitem instalar o atalho no celular e abrir com sinal fraco

## 1. Colocar o número da notista (faça ANTES de publicar)
1. Abra o index.html em um editor de texto (Bloco de Notas serve).
2. Procure por `WHATSAPP_NUMERO` (fica logo no início do bloco <script>).
3. Coloque o número entre as aspas: DDI 55 + DDD + número, só números.
   Exemplo: `const WHATSAPP_NUMERO = "5511999998888";`
4. Salve. Se o número ficar vazio, o sistema funciona, mas o WhatsApp pede para escolher o contato.

## 2. Publicar no GitHub
1. Entre em github.com e faça login (crie a conta grátis, se precisar).
2. Clique em "+" (canto superior direito) > "New repository".
3. Nome: `conferencia-entrada`. Marque "Private" (recomendado) ou "Public". Clique em "Create repository".
4. Na página do repositório, clique em "uploading an existing file".
5. Arraste os 5 arquivos (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png) e clique em "Commit changes".

## 3. Publicar na Vercel (link gratuito)
1. Entre em vercel.com e clique em "Sign Up" > "Continue with GitHub".
2. Clique em "Add New..." > "Project".
3. Ao lado de `conferencia-entrada`, clique em "Import". (Se não aparecer: "Adjust GitHub App Permissions" e libere o repositório.)
4. Não mude nenhuma configuração: Framework Preset "Other", Build Command e Output Directory vazios.
5. Clique em "Deploy". Em cerca de 30 segundos aparece o link (algo como conferencia-entrada.vercel.app).
6. A partir daí, toda alteração enviada ao GitHub atualiza o site sozinha.

Alternativa só com GitHub Pages: no repositório, Settings > Pages > "Deploy from a branch" > branch `main` / pasta `/ (root)` > Save. O link aparece em alguns minutos.

## 4. Instalar no celular (Android)
1. Abra o link no Chrome.
2. Menu (três pontinhos) > "Instalar app" (ou "Adicionar à tela inicial").
3. O ícone "Conferência" aparece na tela inicial.

## 5. Mudar o número da notista depois
1. No GitHub, abra o repositório > index.html > ícone de lápis (Edit).
2. Troque o número em `WHATSAPP_NUMERO` > "Commit changes".
3. Em cerca de 1 minuto o site está atualizado. Feche e abra o app no celular.

## 6. Atualizar a lista de materiais
A lista fica em `const MATERIAIS = [ ... ]` no index.html, um nome por linha entre aspas, separados por vírgula.
- Incluir: copie uma linha, cole em qualquer posição e troque o nome. A ordem alfabética é automática.
- Remover: apague a linha inteira (cuidado para o último item não ficar com vírgula sobrando).
- Corrigir nome: edite o texto entre as aspas. Se o nome tiver aspas, escreva `\"` (ex.: "DIAGONAL \"X\" 1.18M").
Depois: "Commit changes".

## Como o sistema funciona (versão com fotos e PDF)
Fluxo: Início > Entrada > Materiais > Fotos > Revisão > PDF e WhatsApp.
- Fotos (opcional, até 20): "Tirar foto" abre a câmera; "Escolher da galeria" aceita várias de uma vez. Cada foto pode ter legenda. As fotos são reduzidas automaticamente para o PDF ficar leve (cerca de 70 a 100 KB por foto).
- Ao finalizar, o próprio celular gera o PDF (dados, tabela de materiais, resumo e fotos). Nada é enviado para servidor.
- Botão "ENVIAR PDF PELO WHATSAPP": no Android abre o compartilhamento com o PDF já anexado. O WhatsApp NÃO permite escolher o destinatário automaticamente quando há arquivo: o conferente toca no contato da notista e em enviar.
- Se o aparelho não permitir anexar direto, o botão baixa o PDF e abre a conversa da notista (número configurado em WHATSAPP_NUMERO). Aí é só tocar no clipe, escolher Documentos e selecionar o PDF.
- "Outras opções de envio": baixar o PDF e abrir a conversa, enviar só o texto do relatório, ou copiar o texto.
- Os dados e as fotos ficam só no celular durante a conferência. Se fechar o app, ao reabrir continua de onde parou. "Reiniciar" apaga tudo.
- CPFs são validados pelos dígitos verificadores; use CPFs reais nos testes.
- O compartilhamento de arquivo só funciona no link publicado (https), como o da Vercel. Abrindo o index.html direto do computador, o botão usa o modo "baixar".
