Esse capítulo depende do capitulo de conexão com banco de dados. 

# O que é DAO ?
Objeto de acesso a dados (ou simplesmente DAO, acrônimo de Data Access Object), é um padrão para persistência de dados que permite separar regras de negócio das regras de acesso a banco de dados. Numa aplicação que utilize a arquitetura MVC, todas as funcionalidades de bancos de dados, tais como obter as conexões, mapear objetos com relacional (tipos de dados SQL) ou executar comandos SQL, devem ser feitas por classes DAO. 

Mais informações https://pt.wikipedia.org/wiki/Objeto_de_acesso_a_dados

# O que é VO ?

É um objeto usado basicamente para exibir dados na camada de apresentação. Uma noção formal do que é de fato um “value object”

Mais informações https://www.devmedia.com.br/diferenca-entre-os-patterns-po-pojo-bo-dto-e-vo/28162

# Padrão formDin

* Todo os arquivos de DAO e VO devem ficar na pasta `dao` da sua aplicação
* Todos os arquivos de DAO devem terminar com `DAO.class.php`
* Os arquivo DAO geralmente são apenas atributos e métodos get e set
* Todos os arquivos de VO devem terminar com `VO.class.php`
* Os arquivo VO geralmente são apenas atributos e métodos get e set

**O formDin não utiliza ferramentas para ORM, tudo é feito via PDO com SQL na classe DAO.**

# Incrementando a Primeira Aplicação

Vamos incrementar a primeira aplicação. 
1. Crie a pasta `dao` dentro do appteste
1. Crie os arquivos `Tb_pedidoDAO.class.php` e `Tb_pedidoVO.class.php`

## Criando a VO
Edite o arquivo `Tb_pedidoVO.class.php`, cole o conteúdo abaixo


````php
<?php
class Tb_pedidoVO
{
    private $id_pedido = null;
    private $data_pedido = null;
    private $nome_comprador = null;
    private $forma_pagamento = null;
    public function __construct($id_pedido = null, $data_pedido = null, $nome_comprador = null, $forma_pagamento = null)
    {
        $this->setId_pedido($id_pedido);
        $this->setData_pedido($data_pedido);
        $this->setNome_comprador($nome_comprador);
        $this->setForma_pagamento($forma_pagamento);
    }
    //--------------------------------------------------------------------------------
    function setId_pedido($strNewValue = null)
    {
        $this->id_pedido = $strNewValue;
    }
    function getId_pedido()
    {
        return $this->id_pedido;
    }
    //--------------------------------------------------------------------------------
    function setData_pedido($strNewValue = null)
    {
        $this->data_pedido = $strNewValue;
    }
    function getData_pedido()
    {
        return is_null($this->data_pedido) ? date('Y-m-d') : $this->data_pedido;
    }
    //--------------------------------------------------------------------------------
    function setNome_comprador($strNewValue = null)
    {
        $this->nome_comprador = $strNewValue;
    }
    function getNome_comprador()
    {
        return $this->nome_comprador;
    }
    //--------------------------------------------------------------------------------
    function setForma_pagamento($strNewValue = null)
    {
        $this->forma_pagamento = $strNewValue;
    }
    function getForma_pagamento()
    {
        return $this->forma_pagamento;
    }
    //--------------------------------------------------------------------------------
}
````