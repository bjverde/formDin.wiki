No capitulo [[Conectando no Banco de Dados]] vimos como são definidos os parâmetros para conectar em apenas um banco ou conexão default. Nessa situação não precisamos fazer nada, pois o formDin sabe que você deseja usar a conexão default.

# Conectando com mais um Banco de Dados ao mesmo tempo
Quando temos mais de uma conexão precisamos informar para cada método da [[DAO | Usando DAO e VO]] qual será a conexão usada.

# Conexão padrão
No exemplo abaixo mostra como informar que deseja usar conexão default. Lembrando a conexão default deve ser informada no `APLICACAO/includes/config_conexao.php` mais informações em [[Conectando no Banco de Dados]]. Para isso será utilizado método `parent::connect(null,true,null,null);`

````php
	public static function selectNovos( $datInicio, $datFim ) {
	    parent::connect(null,true,null,null);
	    $sql = self::getSqlSelectNovos($datInicio, $datFim);
	    $result = self::executeSql($sql);
	    return $result;
	}
````

## Conexão adicional 
Abaixo um código de exemplo, onde uma classe DAO utiliza outra conexão diferente da conexão default. 

Uma boa pratica é concentrar todas as configurações em um único ponto. Veja mais informações em [[ Usando arquivo de configuração ou arquivo INI. | Conectando-com-mais-um-Banco-de-Dados-ao-mesmo-tempo#usando-arquivo-de-configuração-ou-arquivo-ini ]], o método `ServidorConfig::getInstancia()->getPerfilAcesso()` procura fazer isso.

O método `getInfoConnect()` recebe as informações 

````php
    public static function getInfoConnect() {
        $perfilBancoAcesso  = ServidorConfig::getInstancia()->getPerfilAcesso();
        $configArray= array(
             'DBMS' => $perfilBancoAcesso['DBMS']
            ,'PORT' => $perfilBancoAcesso['PORT']
            ,'HOST' => $perfilBancoAcesso['HOST']
            ,'DATABASE' => $perfilBancoAcesso['DATABASE']
            ,'USERNAME' => $perfilBancoAcesso['USERNAME']
            ,'PASSWORD' => $perfilBancoAcesso['PASSWORD']
        );
        return $configArray;
    }

    public static function getUltimoArtigoModificadoJ3() {
        $configFile    = null;
        $boolRequired  = true;
        $boolUtfDecode = null;
        $configArray   = self::getInfoConnect();
        parent::connect($configFile,$boolRequired,$boolUtfDecode,$configArray);
        
        $sql = self::getSQLUltimoArtigoModificadoJ3();
        $result = self::executeSql($sql);
        $result = self::selectArtigoById( $result['ID'][0] );
        return $result;
    }
````

# Usando arquivo de configuração ou arquivo INI.
Uma boa pratica é usar um arquivo com todos os parâmetros de configuração. Assim será fácil achar e alterar as configurações. Entre as possíveis configurações está as informações de acesso ao banco de dados.

As opções mais comuns são:
* Arquivo texto do tipo INI. Geralmente `NOME.INI`
* Arquivo PHP retornando um Array PHP. Exemplos de como no caso do [Laravel FrameWork](https://laravel.com/docs/5.7/configuration), Joomla CMS ou WordPress

 ## Referencias 
* http://php.net/manual/pt_BR/function.parse-ini-file.php
* http://www.php.com.br/view_12?ler-o-conteudo-de-arquivos-ini
* http://rberaldo.com.br/arquivos-ini-processando-arquivos-de-configuracao-com-php/