Tutorial Docker + Laravel

1 - Instalar o Docker 
[link](	https://www.itzgeek.com/how-tos/linux/debian/how-to-install-docker-on-debian-9.html)

2 - Comando básicos do docker que serão necessários: 

	$ docker start nome_container - liga um container
	$ docker stop nome_container - desliga um container
	$ docker exec -it nome_container /bin/bash - acessa o container por um terminal bash

3 - Criar um container laravel com o comando:

	$ docker run -p 80:80 -p 443:443 -v /home/felipe/site:/home/user/laravel -it --name d3  eboraas/laravel

-p 80:80 ->> está mapeando a porta 80 à porta 80 do container
-p 443:443 ->> está mapeando a porta 443 à porta 443 do container
-v /home/nome_usuario/site:/home/user/laravel ->> mapeia a pasta /home/felipe/site na pasta /home/user/laravel dentro do container


4 - Acesse o container e crie o usuário `user` e mude as propriedades da pasta `/home/user`:
	
	# adduser user
	# chown -R user /home/user 
5 - Abra o arquivo `/etc/apt/source.list`, substitua seu conteúdo e pelo conteúdo a seguir:

 `deb http://ftp.br.debian.org/debian/ jessie main non-free contrib`

`deb-src http://ftp.br.debian.org/debian/ jessie main non-free contrib`


`deb http://ftp.br.debian.org/debian/ jessie-updates main non-free contrib`

`deb-src http://ftp.br.debian.org/debian/ jessie-updates main non-free contrib`


`deb http://ftp.br.debian.org/debian/ jessie-backports main non-free contrib`

`deb-src http://ftp.br.debian.org/debian/ jessie-backports main non-free contrib`


`deb http://security.debian.org/ jessie/updates main contrib non-free`

`deb-src http://security.debian.org/ jessie/updates main contrib non-free`

`

5.1 - Instale o git (o container já terá o git instalado, pule para o passo 6):
	
	# apt update && apt install git -y


6 - clonar o repositório, com o usuário `user`:
	# su - user
	$ cd /home/user/laravel
	$ git clone https://github.com/flpdias14/projetoGCA.git

7 - Instalar arquivos laravel dentro do projeto:
	
	$ cd projetoGCA/
	$ composer install 
8 - Editar o arquivo sites do apache, com o usuario root:

	# cd /etc/apache2/sites-available/
	# nano 000-laravel.conf

com o conteúdo:

`<VirtualHost *:80>
ServerName exemplo.dev
DocumentRoot /home/user/laravel/projetoGCA/public
<Directory "/home/user/laravel/projetoGCA/public">
Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Order allow,deny
        allow from all
        Require all granted
</Directory>
</VirtualHost>
`

9 - Aterar grupo e as permissões de escrita e leitura de /home/user/laravel/projetoGCA:

	# cd /home/user/laravel/projetoGCA
	# chgrp -R www-data /home/user/laravel/projetoGCA
	# chmod -R 775 /home/user/laravel/projetoGCA

10 - Copiar o arquivo .env.example como .env: 
       
        # cd /home/user/laravel/projetoGCA
	# cp .env.example .env
	

11 - Criar uma chave aleatória:

       # php artisan key:generate

Testar no navegador 

** Adicionando Dependências 

Atualize os repositórios e instale:

       # apt install php5-gd php5-intl php5-xsl


** Banco de dados
       # docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres