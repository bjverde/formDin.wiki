Essa parte está em construção

O FormDin tem a funcionalidade de APIs REST, que são criadas utilizando o Slim FrameWork. Esse documento está em construção junto com a funcionalidade.

A escolha do [Slim Framework](http://www.slimframework.com/) aconteceu por se mais simples que o [Lumen do Laravel](https://lumen.laravel.com/) e apresentar uma menor incompatibilidade com o FormDin 4. Talvez em versões futuras isso mude. 

Se você não conhece nada sobre o [Slim Framework](http://www.slimframework.com/), no final tem vários links de referencia. Porém o destaque especial são as vídeos aulas do Renan Vieira Lima

1. O SLIM está na pasta VENDOR do base. Não precisa se preocupar em incluir.
1. Habilite o mod_rewrite do Apache
1. Utilize o SysGen para gerar a primeira versão da API

# Resultado gerado pelo SysGen

Todas as API gerados no SysGen seguem o padrão

`http://seu.domino/nome_sistema/api/nome_tabela`

O nome da tabela sempre será em minúsculo !!

# Habilitar mod_rewrite no Apache

## Windows + WAMP 3.+
Não precisa se preocupar já vem habilitador por padrão

## formDocker
Durante a construção desse documento estava disponível a [versão 1.0.0 do formDocker](https://github.com/bjverde/formDocker/releases/tag/v1.0.0). Inicialmente nenhum dos container tem o mod_rewrite habilitado.

## Debina e Ubuntu
Todo o texto abaixo vem do site [devfuria.com.br](http://www.devfuria.com.br/linux/apache-habilitar-mod_rewrite-no-apache-mod/).

Habilite o modulo
```bash
$ cd /etc/apache2/mods-available
a2enmod rewrite
```

Alteração no arquivo de configuração do Apache. Normalmente está no caminho abaixo, uma possível variação é o arquivo `000-default.conf`
```bash
/etc/apache2/apache2.conf
```

Altere DE 
```bash
<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None # <---- ATENÇÂO
        Require all granted
</Directory>
```

PARA
```bash
<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride All # <---- ATENÇÂO
        Require all granted
</Directory>
```

Reiniciar o Apache.
```bash
sudo /etc/init.d/apache2 restart
```

# Links de referencia sobre o SLIM e REST PHP
* O FrameWork Slim - http://www.slimframework.com/docs/
* Exemplo - https://github.com/slimphp/Slim-Skeleton
* Exemplo real - https://github.com/gothinkster/slim-php-realworld-example-app
* http://www.devfuria.com.br/php/hello-world-com-slimframework/
* https://tableless.com.br/php-slim-framework/
* https://imasters.com.br/back-end/aprenda-a-usar-o-restful-com-php-e-slim-framework

## JWT 
* https://www.youtube.com/watch?v=6aRzwgBij2Q
* Conhecendo o JWT - https://blog.codeexpertslearning.com.br/conhecendo-o-jwt-114afbfcad95
* Criando Primeiro Token JWT - https://blog.codeexpertslearning.com.br/criando-primeiro-token-jwt-4eab1b811400
* Usando JWT Token - https://blog.codeexpertslearning.com.br/usando-jwt-token-c858eee604fc
* https://www.codeofaninja.com/2018/09/rest-api-authentication-example-php-jwt-tutorial.html
* https://www.codeofaninja.com/2018/09/rest-api-authentication-example-php-jwt-tutorial.html

# Próxima etapa ?
23 - [[Arquitetura do FormDin]]