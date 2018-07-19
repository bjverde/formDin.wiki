# Baixando.

O GitHub permite baixar um projeto de duas formas clonando ou baixando o ZIP.

Para fazer o download do Zip. Siga o que está na imagem
![Download do formDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen01.png)

# O que é cada pasta e arquivo ?

* appexemplo_form_alone - exemplo de uma pagina sem sistema.
* appexemplo_v1.0 - Exemplos simples de quase todos os recurso possíveis.
* appexemplo_v2.0 - Exemplo de uma sistema conectando no mysql com telas totalmente funcionais. EM CONSTRUÇÃO
* appexemplo_v2.5 - Mesmo sistema que a versão 2.0 só que com o todo controle de acesso e segurança. EM CONSTRUÇÃO
* base - é o local onde toda a mágica acontece. Aqui tem o FormDin propriamente dito. *É CORE do formDin*
* documents - Documentos e informações complementares
* modelo_banco_exemplos - todos os scripts do MySQL para funcionar os exemplos 2.0 e 2.5
* phpunit-code-coverage - html com a cobertura dos testes unitários do PHPUnit
* .gitignore  - arquivo do git para ignorar 
* CONTRIBUTING.md - como contribuir com o projeto
* LICENSE - licença de uso
* README.md - Leia-me com uma visão geral

# Instalação.

## Uma Visão geral da instalação

1. Instalar um Servidor xAMP (x = sistema operacional, A = Apache, M = MySQL, P = PHP).
2. Descompactar o projeto em um pasta.
3. Acessar via navegador a pasta appexemplo_v1.0 para ver exemplos dos possíveis componentes

[Manual antigo para instalação](https://github.com/bjverde/formDin/blob/master/documents/Manual_Instalacao_FormDin.pdf)

# Exemplos



## Ambiente Win 7 + Apache + PHP 7 + MySQL 5.7

Para Windows os servidores mais famosos são XAMPP e WAMP. Em novembro de 2017 o **WAMP** mostrou ser uma escolha mais interessante por já vir com o xDebug instalado por padrão. 

* Instalar [wampserver3.1.0_php5.6.30_x86.exe](http://wampserver.aviatechno.net/). Caso ocorra o erro: "... está faltando VCRUNTIME140.DLL" veja a dica [Stackoverflow](https://stackoverflow.com/questions/34215395/wamp-wont-turn-green-and-the-vcruntime140-dll-error)
* Alterar a versão do PHP. Click esquerdo no wamp > PHP > versão > escolher 7.0.23 ou 7.1.9
* Fechar o Wamp
* Instalar [wampserver3_x86_x64_update3.1.1.exe](http://wampserver.aviatechno.net/) para atualizar a versão do wamp
* Instalar [wampserver3_x86_addon_php7.2.2.exe](http://wampserver.aviatechno.net/) para ter a ultima versão do PHP 7.2.2
* Instalar [wampserver3_x86_update_xdebug_2.6.0.exe](http://wampserver.aviatechno.net/) para o xdebug funcionar corretamente com php 7.0.23 e 7.1.9



### Instalar o Driver 4.3 da Microsoft.
        Para PHP 7.0.23. Copiar os 2 arquivos abaixo De Diretório padrão\driver_4.3_ms_para_sqlserver_php7.0-superior para <diretorio padrado do PHP>\ext .exemplo D:\wamp\bin\php\php7.0.23\ext. Alternativa é baixar Microsoft Drivers for PHP for SQL Server Version versão 4.3 veja link em Driver de banco de dados para PHP
            php_pdo_sqlsrv_7_ts_x86.dll
            php_sqlsrv_7_ts_x86.dll 
        Para PHP 7.1.19. Copiar os 2 arquivos abaixo De Diretório padrão\driver_4.3_ms_para_sqlserver_php7.0-superior para <diretorio padrado do PHP>\ext .exemplo D:\wamp\bin\php\php7.0.23\ext. Alternativa é baixar Microsoft Drivers for PHP for SQL Server Version versão 4.3 veja link em Driver de banco de dados para PHP
            php_pdo_sqlsrv_71_ts_x86.dll
            php_sqlsrv_71_ts_x86.dll 
    Alterar o arquivo PHP.INI.
        Para PHP 7.0.23. Click esquerdo no wamp > php 7.0.23 > php.ini e incluindo as 2 linhas abaixo na seção "Dynamic Extensions". ATENÇÃO nao edite o php.ini via D:\wamp\bin\php\php7.0.23, não irá funcionar para php-web somente para php-cli
            extension=php_pdo_sqlsrv_7_ts_x86.dll
            extension=php_sqlsrv_7_ts_x86.dll 
        Para PHP 7.1.19.Click esquerdo no wamp > php 7.1.19 > php.ini e incluindo as 2 linhas abaixo na seção "Dynamic Extensions". ATENÇÃO nao edite o php.ini via D:\wamp\bin\php\php7.1.19, não irá funcionar para php-web somente para php-cli
            extension=php_pdo_sqlsrv_71_ts_x86.dll
            extension=php_sqlsrv_71_ts_x86.dll 
    Instalar msodbcsql.msi ou baixar o Microsoft ODBC Driver 11 for SQL Server page veja link em Driver de banco de dados para PHP
    Fechar o Wamp. SAIR mesmo ! Só parar e reiniciar do servidor não funciona
    Iniciar o servidor Wamp. Se tudo estiver certo deve aparecer o ícone verde, execute também PHP > Verificando a instalação 

Atenção por padrão o WAMP não é um servidor com acesso liberado a todos. Para liberar veja PHP > Liberar acesso na Rede local


Link 01 : wampserver.aviatechno.net
Link 02 : https://stackoverflow.com/questions/34215395/wamp-wont-turn-green-and-the-vcruntime140-dll-error