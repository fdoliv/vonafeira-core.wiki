Passo 1:
	
	$  docker run -p 80:80 -p 443:443 -v /home/felipe/site3:/home/user/laravel -d --name gca flpdias/projetogca:v1

Passo 2:

	# chown -R user /home/user 
	# su - user
	$ cd /home/user/laravel
	$ git clone https://github.com/flpdias14/projetoGCA.git
Passo 3:

	$ cd projetoGCA/
	$ composer install 

Passo 4:

	# su - user
	# cd /home/user/laravel/projetoGCA
	# chgrp -R www-data /home/user/laravel/projetoGCA
	# chmod -R 775 /home/user/laravel/projetoGCA

Passo 5:

        # su - user
        $ cd /home/user/laravel/projetoGCA
        $ cp .env.example .env
        $ php artisan key:generate


(Após fazer as configurações de conexão com banco de dados no .env, Testar no navegador)

