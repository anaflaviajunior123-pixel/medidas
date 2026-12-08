# Como colocar o app "Medidas" no ar (GitHub Pages, grátis)

Esta pasta (`site`) é o app pronto para virar um site próprio, com ícone na tela do celular e funcionando sem internet.
Os levantamentos dos clientes NÃO vão para o site: ficam só no celular de quem mede.

## 1. Criar a conta (uma vez só, ~5 min)
1. Entre em **github.com** e clique em **Sign up**.
2. Use e-mail e senha. Escolha um nome de usuário curto, por exemplo `artmdf` (vira parte do endereço).

## 2. Criar o site
1. Já entrado no GitHub, clique no **+** (canto de cima, à direita) → **New repository**.
2. Em *Repository name* escreva: `medidas`
3. Deixe marcado **Public** e clique em **Create repository**.
4. Na tela seguinte, clique no link **uploading an existing file**.
5. Abra no computador a pasta `Documentos\Sketchup Claude\Levantamento de Medidas\site`, selecione **todos os arquivos** (menos este COMO-COLOCAR-NO-AR.md) e arraste para a página do GitHub:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
6. Clique no botão verde **Commit changes**.
7. Clique em **Settings** (em cima) → no menu da esquerda **Pages**.
8. Em *Branch* escolha **main** e a pasta **/ (root)** → **Save**.
9. Espere 1 a 2 minutos e recarregue: aparece o endereço do site, tipo
   `https://artmdf.github.io/medidas/`

## 3. Pôr o ícone no celular
- **Android (Chrome):** abra o endereço → menu ⋮ → **Adicionar à tela inicial** (ou **Instalar app**).
- **iPhone (Safari):** abra o endereço → botão compartilhar (quadrado com seta) → **Adicionar à Tela de Início**.

Aparece o ícone azul **Medidas**. Mande o mesmo endereço para o medidor pelo WhatsApp.

## 4. Mandar o levantamento para o computador
No app: **⤓ Exportar → 📤 Enviar arquivo** → na lista de apps:
- **OneDrive** → pasta **Levantamentos** (vai direto para `OneDrive\Levantamentos` no computador), ou
- **WhatsApp** → mandar para o escritório (no computador, clicar no arquivo para baixar).

No SketchUp: clicar no botão azul **Importar levantamento**.

## Atualizar o app depois
Quando o Claude melhorar o app: no GitHub, abra o repositório `medidas` → **Add file → Upload files** → arraste o `index.html` novo → **Commit changes**.
Os celulares pegam a versão nova sozinhos na próxima vez que abrirem com internet.
