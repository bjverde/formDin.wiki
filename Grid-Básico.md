Esse capitulo explica um dos componentes mais importantes do formDin.

O Grid é utilizado para mostra os resultados de uma determinada consulta. O Grid básico tem como características 

* dados ordenados via coluna
* ações padrão alterar e excluir registro
* exportar dados para planilha no formato .XLS
* não limita quantidade de linha

![Grid](https://raw.githubusercontent.com/bjverde/formDin/be94cd60e0934cc0f9c34a3d00d65e03453873e8/documents/img/appteste_grid.png)

````php
     * @param string $strName          - 1: ID do campo
     * @param string $strTitle         - 2: Titulo do campo
     * @param array $mixData           - 3: Array Data
     * @param mixed $strHeight         - 4: Altura 
     * @param mixed $strWidth          - 5: Largura
     * @param mixed $strKeyField       - 6: Chave primaria
     * @param array $mixUpdateFields   - 7: Campos do form origem que serão atualizados ao selecionar o item desejado. Separados por virgulas seguindo o padrão <campo_tabela> | <campo_formulario> , <campo_tabela> | <campo_formulario>
     * @param mixed $intMaxRows        - 8: Qtd Max de linhas
     * @param mixed $strRequestUrl     - 9: Url request do form
````

# Incrementando a Primeira Aplicação
`modulos/pedido.php`

````php
<?php

d($_REQUEST);
$frm = new TForm('Cadastro de Pedidos');
$frm->setFlat(true);
$frm->setMaximize(true);


$dados = Tb_pedidoDAO::selectAll();
$PK = 'ID_PEDIDO';
$gride = new TGrid('gdTeste' // id do gride
                  ,'Lista de Pedidos' // titulo do gride
                  , $dados   // array de dados
                  , null     // altura do gride
                  , null     // largura do gride
                  , $PK);    // chave primaria
        
$gride->addColumn($PK, 'id Pedido');
$gride->addColumn('NOME_COMPRADOR','Nome do Comprodor');
$gride->addColumn('DATA_PEDIDO', 'Data');
$gride->addColumn('FORMA_PAGAMENTO', 'Pagamento');

$frm->addHtmlField('gride', $gride);
    

$frm->show();
?>
````


# Próxima etapa ?
[[11 - Componentes Básicos | Componentes-Básicos]]