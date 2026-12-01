# Meu Treino

Aplicativo Android do plano de treino (versão 2). Lista do dia com animações, mapa dos músculos trabalhados, tabela de séries com o valor do treino anterior, cronômetro de descanso com aviso no celular bloqueado, modo treino com a tela acesa, fases com critérios, progresso de peso e cintura, e backup dos dados.

O GitHub gera o APK sozinho sempre que algo é enviado para a branch `main`.

## Como gerar o APK (sem instalar nada no computador)

1. Crie uma conta em https://github.com, se ainda não tiver.
2. Clique em **New repository**, dê o nome `meu-treino` e clique em **Create repository** (não marque a opção de criar README).
3. Na página do repositório vazio, clique em **uploading an existing file**.
4. Descompacte o arquivo `meu-treino-app.zip` no computador e arraste para o navegador: `package.json`, `capacitor.config.json`, `README.md`, `.gitignore` e as pastas `www` (com a subpasta `anim`, que guarda as animações) e `keystore`. Clique em **Commit changes**.
5. A pasta `.github` costuma ficar oculta, então crie o arquivo dela manualmente: clique em **Add file > Create new file**, digite no nome `.github/workflows/build-apk.yml`, cole o conteúdo do arquivo `build-apk.yml` e clique em **Commit changes**.
6. Abra a aba **Actions**. A compilação começa sozinha e leva de 5 a 10 minutos. Quando aparecer o ✓ verde, está pronto.
7. Na página inicial do repositório, clique em **Releases** (lado direito) e baixe o `MeuTreino.apk` pelo celular.

## Como instalar no celular

1. Abra o arquivo baixado. O Android vai pedir permissão para instalar apps de fontes desconhecidas: permita para o navegador que você usou.
2. Se o Play Protect avisar que o app não é conhecido, toque em **Instalar mesmo assim**. O aviso aparece porque o app não está na Play Store.

## Como atualizar o app depois

Edite o arquivo `www/index.html` no próprio GitHub (ícone de lápis) e faça o commit. Um novo APK sai em **Releases**. Ele pode ser instalado por cima do anterior sem perder seus registros, porque todas as versões usam a mesma chave da pasta `keystore`.

Os dados ficam salvos no armazenamento do próprio Android e só são apagados se o app for desinstalado. Use Fases > Backup dos meus dados para guardar uma cópia no e-mail ou no Drive.
