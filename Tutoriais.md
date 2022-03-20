# Tutoriais

Nessa página apresentamos as principais configurações iniciais para o uso nesse projeto.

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

## 2. Instalação e inicialização do framework Laravel
* Laravel

A instalação do Laravel se dá através do Composer. [Segue o link para instalação.](https://laravel.com/docs/9.x#installation-via-composer)
Em suma, o único commando necessário será:
```
composer create-project laravel/laravel example-app
```

## 3. Instalação e inicialização do framework React
* React

## 4. Configuração de workflow no github para uso conjunto com um servidor compartilhado
* Workflow github e Servidores

## 5. Uso de API's de terceiros
* API de Mapas