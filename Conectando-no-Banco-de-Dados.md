A forma padrão é criar o arquivo `APLICACAO/includes/config_conexao.php` com o conteúdo abaixo para conectar no MySQL

````php
<?php
define('BANCO','MYSQL');<br>
define('HOST','192.168.0.132');<br>
define('PORT','3306');<br>
define('DATABASE','exemplo');<br>
define('UTF8_DECODE',0);<br>
define('USUARIO','root');<br>
define('SENHA','root');<br><br>";
?>
````

# Para outros SGBDs
De forma geral altera apenas o SGBD ou BANCO. Veja lista completa em [[Informações Técnicos > Banco de dados  | Informações-técnicas#banco-de-dados]]

Veja a lista completa em `TPDOConnection()-> showExemplo` ou `base/classes/webform/TPDOConnection.class.php`


# É possível conectar em mais de SGBD ao mesmo tempo ?

SIM !! é possível no futuro isso será colocado.