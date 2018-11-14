Esse capitulo explica como fazer a conexão com banco de dados. O próximo capitulo irá explicar como acessar os dados.

A forma padrão é criar o arquivo `APLICACAO/includes/config_conexao.php`. O exemplo abaixo mostra como conectar no MySQL. **Todas as conexões do formDin são feitas via PDO**, então é possível conectar em diversos SGBDs relacionais.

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

SIM !! é possível. Porém isso será melhor abordado no futuro, o veja o capitulo [[Conectando com mais um Banco de Dados ao mesmo tempo | Conectando-com-mais-um-Banco-de-Dados-ao-mesmo-tempo]]

# Incrementando a Primeira Aplicação

Vamos conectar uma base SQLite. Os requisitos são
1. PDO e Drive para SQLite
1. Crie o arquivo `include/config_conexao.php`
1. Edite o arquivo e cole o conteúdo abaixo 

````php
<?php
define('BANCO', 'SQLITE');
define('DATABASE', '../appexemplo_v1.0/bancos_locais/bdApoio.s3db');
define('UTF8_DECODE', 0);
?>
````

# Próxima etapa ?
[[9 - Usando DAO e VO | Usando-DAO-e-VO]]