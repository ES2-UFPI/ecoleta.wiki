# Tutoriais

Nessa página apresentamos as principais configurações iniciais para o uso nesse projeto.

[Veja nesse link os vídeos tutoriais gravados para ajudar no processo.](https://drive.google.com/drive/folders/1uJN_TXrSHlJrW2_WbGEy031yxkzfHvOk?usp=sharing)

## 1. Instalação das ferramentas necessárias
* PHP, NodeJS, Composer e MySQL

A instalação do PHP pode ser realizado acompanhando o seguinte tutorial: 
1. [Instalação do PHP no Windows](https://blog.schoolofnet.com/como-instalar-o-php-no-windows-do-jeito-certo-e-usar-o-servidor-embutido/)
2. [Instalação do PHP no Linux](https://www.php.com.br/instalacao-php-linux)
3. [Instalação do PHP no MacOs](https://www.fredericomarinho.com/como-instalar-php-7-3-e-suas-extensoes-no-macos-com-o-brew/)

A instalação do NodeJS é bem simples. Basta acessar o site oficial do NodeJS e instalar a versão LTS disponível no site.
1. [Instalação do NodeJS](https://nodejs.org/en/)

Para instalar o Composer é necessário seguir alguns passos, diferenciando do sistema operacional que for usado.
1. No Windows, basta acessar o site oficial do Composer e ir em Downloads e baixar o executável. [Segue o link do site oficial.](https://getcomposer.org/download/)
2. No linux e macos os passos são semelhantes. Segue o [link para o tutorial.](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-20-04-pt)
A instalação no ubuntu os passos são:
```
sudo apt update
```
```
sudo apt install php-cli unzip
```
```
cd ~
curl -sS https://getcomposer.org/installer -o composer-setup.php
```
```
HASH=`curl -sS https://composer.github.io/installer.sig`
```
```
echo $HASH
```
```
php -r "if (hash_file('SHA384', 'composer-setup.php') === '$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```
```
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

Para testar, basta executar:
```
composer
```

A instalação do MySQL é bem simples. Basta acessar o site oficial do MySQL e ir na aba Downloads. [Clique aqui para acessar a página.](https://dev.mysql.com/downloads/installer/)

## 2. Instalação e inicialização do framework Laravel
* Laravel

A instalação do Laravel se dá através do Composer. [Segue o link para instalação.](https://laravel.com/docs/9.x#installation-via-composer)

Em suma, o único comando necessário será:
```
composer create-project laravel/laravel example-app
```

## 3. Instalação e inicialização do framework React Native com Expo
* React Native com Expo

React é uma biblioteca Javascript apresentada pelo Meta (antigo Facebook) open source. Ela é usada por grandes empresas hoje em dia. React faz com que a criação de UIs interativas seja uma tarefa fácil. Ele trabalha com o conceito de views, que são usadas para cada estado na aplicação, e o React atualiza e renderiza de forma eficiente apenas os componentes necessários na medida em que os dados mudam.

Para instalar, [acesse o link a seguir.](https://pt-br.reactjs.org/docs/create-a-new-react-app.html). É necessário ter o nodejs instalado na máquina. Com isso feito, basta executar os comando abaixo, dentro do diretório que você quiser inicializar:
```
npx create-react-app my-app
cd my-app
npm start
```

Após isso, faremos o passo a passo do tutorial da Rocketseat sobre instalação do React Native. [Segue o link para o tutorial.](https://react-native.rocketseat.dev/)

Em adicional, utilizaremos o Expo. Expo é um framework e uma plataforma para aplicações React universais. É um conjunto de ferramentas e serviços construídos em torno de plataformas nativas e React Native que ajudam você a desenvolver, construir, implantar e iterar rapidamente em aplicativos iOS, Android e web a partir da mesma base de código JavaScript/TypeScript.
1. Passo 1: [Segue o link para o tutorial de instalação.](https://docs.expo.dev/get-started/installation/)
2. Passo 2: [Segue o link para inicialização de um projeto.](https://docs.expo.dev/get-started/create-a-new-app/)

## 4. Configuração de workflow no github para uso conjunto com um servidor compartilhado
* Workflow github e Servidores
O workflow no github serve para executar tarefas no projeto logo após submetê-lo no repositório do github. Usaremos isso para executar os testes unitários e para sincronizar os arquivos com o servidor que utilizaremos no projeto.

O uso do workflow do github se dá através de uma configuração dentro do projeto. Para usá-lo basta criar uma pasta chamada `.github` na raíz do projeto, e dentro dela criar outra pasta chamada `.workflow`.

Após a criação dessas pastas, basta criar um arquivo com o nome das branchs que irão executar o workflow. No exemplo, criaremos o arquivo `master.yml` com o seguinte código:
```
name: Execução de testes unitários e deploy para produção

on: 
  pull_request:
    branches: [master]

jobs:
  web-deploy:
    name: 🎉 Test and Deploy for Pull Request to Master
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - uses: shivammathur/setup-php@15c43e89cdef867065b0213be354c2841860869e
      with:
        php-version: '7.4.13'
    - name: Copy ENV for CI
      run: php -r "file_exists('.env') || copy('.env.ci', '.env');"
    - name: Install Dependencies
      run: composer install -q --no-ansi --no-interaction --no-scripts --no-suggest --no-progress --prefer-dist
    - name: Directory Permissions
      run: chmod -R 777 storage bootstrap/cache
    - name: Create DB and schemas
      run: touch database/database.sqlite
    - name: Generate key
      run: php artisan key:generate
    - name: Execute tests (Unit and Feature tests) via PHPUnit
      run: vendor/bin/phpunit
    
    - name: Copy ENV for ENV-PRODUCTION
      run: php -r "copy('.env_production.ci', '.env');"
    - name: Generate key
      run: php artisan key:generate
    - name: Clear cache
      run: php artisan cache:clear
    - name: Clear config
      run: php artisan config:clear
    - name: Config storage link
      run: php artisan storage:link

    - name: 📂 Sync files
      uses: SamKirkland/FTP-Deploy-Action@4.1.0
      with:
        server: ${{ secrets.ftp_host }}
        username: ${{ secrets.ftp_user }}
        password: ${{ secrets.ftp_password }}
        server-dir: meucofo-api/production/
```

A maior observação nesse código é no trecho de sincronização com o servidor web, na linha `📂 Sync files`. Para executar esse passo, é necessário configurar no github, chaves secretas para fazer com que o github consiga se conectar via ftp com o servidor, atualizando então os arquivo no servidor. Para criar essas variáveis basta ir no repositório do github, acessar `settings`, na aba security acesse `secrets` e depois `Actions`. Nessa página, clique em `new repository secret` e no formulário informe um nome e insira a chave de acesso. No nosso caso, para usarmos a conexão com ftp do servidor, precisamos configurar o host_ftp, ftp_user e ftp_password. Após isso configurado, basta usar as variáveis como foi mostrado no exemplo acima.

## 5. Uso de API's de terceiros
* API de Mapas