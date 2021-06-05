Esse pagina é dedicada a configuração do PHP com Drive para o Microsoft  SQL Server

Siga as instruções abaixo caso queria conectar no banco Microsoft  SQL Server

* Baixar o Drive e o msodbcsql.msi [https://docs.microsoft.com/en-us/sql/connect/php/system-requirements-for-the-php-sql-driver?view=sql-server-2017 link da Microsoft]
* Para PHP 7.1.19. Copiar os 2 arquivos abaixo De Diretório padrão\driver_4.3_ms_para_sqlserver_php7.0-superior para <diretorio padrado do PHP>\ext .exemplo D:\wamp\bin\php\php7.0.23\ext. Alternativa é baixar Microsoft Drivers for PHP for SQL Server Version versão 4.3 veja link em Driver de banco de dados para PHP
** php_pdo_sqlsrv_71_ts_x86.dll
** php_sqlsrv_71_ts_x86.dll 
* Alterar o arquivo PHP.INI. Para PHP 7.1.19.Click esquerdo no wamp > php 7.1.19 > php.ini e incluindo as 2 linhas abaixo na seção "Dynamic Extensions". ATENÇÃO nao edite o php.ini via D:\wamp\bin\php\php7.1.19, não irá funcionar para php-web somente para php-cli
** extension=php_pdo_sqlsrv_71_ts_x86.dll
** extension=php_sqlsrv_71_ts_x86.dll 
* Instalar msodbcsql.msi ou baixar o Microsoft ODBC Driver 11 for SQL Server page veja link em Driver de banco de dados para PHP
* Fechar o Wamp. SAIR mesmo ! Só parar e reiniciar do servidor não funciona
* Iniciar o servidor Wamp. Se tudo estiver certo deve aparecer o ícone verde, execute também PHP > Verificando a instalação 
* Atenção por padrão o WAMP não é um servidor com acesso liberado a todos. Veja [[Instalado-e-Configurando-o-Ambiente-de-Desenvolvimento#Liberar_acesso_na_Rede_local | Liberar acesso na Rede local]]
Link 01 : wampserver.aviatechno.net
Link 02 : https://stackoverflow.com/questions/34215395/wamp-wont-turn-green-and-the-vcruntime140-dll-error
