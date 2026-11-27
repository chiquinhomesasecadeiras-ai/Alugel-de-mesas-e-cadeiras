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

Abra `https://SEU-USUARIO.github.io/chiquinho-app/admin.html` no computador. É o mesmo app do celular (Agenda, Novo aluguel, Ruas, Relatórios), com uma aba **Admin** a mais, protegida pela senha dos relatórios.

1. Cadastre ou edite os aluguéis normalmente nas abas Agenda e Novo aluguel.
2. Quando houver mudanças, aparece um aviso laranja "ainda não publicadas". Abra a aba **Admin** e clique em **Baixar dados.json**.
3. No GitHub: Add file → Upload files → arraste o dados.json → Commit changes.
4. Os celulares recebem as mudanças na próxima vez que abrirem o app com internet.

Na aba Admin também dá para mudar preços e pacotes, cadastrar ruas conhecidas por número e importar o backup de um celular.

Se o repositório for público, o dados.json com aluguéis fica visível para quem souber o endereço. Desmarque "Incluir os aluguéis" para publicar só preços e ruas.

## Senha dos relatórios

Na primeira vez que abrir a aba Relatórios, o app pede para criar uma senha de 4 dígitos. Nesta versão a senha fica guardada em cada aparelho. Se esquecer a senha, apague os dados do site no navegador (isso também apaga os aluguéis do aparelho, então baixe um backup antes).

## Atualizar o app

Ao trocar algum arquivo, mude também o nome do cache em `sw.js` (`chiquinho-v1` → `chiquinho-v2`) para os celulares baixarem a nova versão.
