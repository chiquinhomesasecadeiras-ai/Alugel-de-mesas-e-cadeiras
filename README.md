# Chiquinho Mesas e Cadeiras

App para controlar os aluguéis da loja: clientes, endereços, itens, preços, frete, agenda de entregas e lista de ruas e bairros de Américo Brasiliense, Araraquara, Matão, Rincão, Santa Lúcia e São Carlos.

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo `chiquinho-app`).
2. Envie todos os arquivos desta pasta para a raiz do repositório (botão **Add file → Upload files**).
3. Vá em **Settings → Pages**, em *Source* escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e salve.
4. Em alguns minutos o app fica no endereço `https://SEU-USUARIO.github.io/chiquinho-app/`.

## Instalar no celular

- **Android (Chrome):** abra o endereço, toque no menu ⋮ e em **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** abra o endereço no Safari, toque em **Compartilhar** e em **Adicionar à Tela de Início**.

## Onde ficam os dados

Nesta versão os aluguéis ficam salvos no próprio aparelho. Cada celular tem a sua lista. Use **Baixar backup** na agenda de vez em quando e **Restaurar backup** para passar os dados para outro aparelho.

## Página de administração (computador)

Abra `https://SEU-USUARIO.github.io/chiquinho-app/admin.html` no computador. Ela usa a mesma senha dos relatórios.

- **Aluguéis:** cadastre pelo próprio app no computador (aba Novo aluguel). Para trazer o que foi feito no celular, use "Baixar backup" no celular e "Importar backup do celular" no admin.
- **Preços e pacotes:** altere os valores de cada item.
- **Ruas por número:** ligue "Rua 5" ao nome oficial, por bairro.
- **Publicar:** clique em "Baixar dados.json" e envie o arquivo para o repositório (Add file → Upload files → Commit changes). Os celulares recebem as mudanças na próxima vez que abrirem o app com internet.

Se o repositório for público, o dados.json com aluguéis fica visível para quem souber o endereço. Desmarque "Incluir os aluguéis" para publicar só preços e ruas.

## Senha dos relatórios

Na primeira vez que abrir a aba Relatórios, o app pede para criar uma senha de 4 dígitos. Nesta versão a senha fica guardada em cada aparelho. Se esquecer a senha, apague os dados do site no navegador (isso também apaga os aluguéis do aparelho, então baixe um backup antes).

## Atualizar o app

Ao trocar algum arquivo, mude também o nome do cache em `sw.js` (`chiquinho-v1` → `chiquinho-v2`) para os celulares baixarem a nova versão.
