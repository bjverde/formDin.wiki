[Baixe o formDin](https://github.com/bjverde/formDin/wiki/Baixando-o-formDin) e descompacte na pasta formDin_exemplo dentro do seu servidor web.

Considerando que os passos acima foram executados com sucesso, vamos dar um exemplo de como criar uma aplicação simples, com um menu e um formulário de entrada de dados sem acesso a banco de dados, somente a título de demonstração.
Crie um diretório chamado appteste/ dentro da pasta formDin_exemplo.

O endereço de acesso pelo browser será: http://localhost/formDin_exemplo/appteste/. 

A estrutura de pasta ficará semelhante a imagem abaixo. No lugar o sysgen terá appteste.

![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen11.png)

Nessa estrutura de pasta teremos uma pasta base única para varias aplicações. É possível ter uma pasta base por aplicação isso é uma escolha individual para resolver seu problema.

Crie as pastas
* includes
* modulos

Crie o arquivo `includes/menu.php` com o conteúdo baixo. É só copiar e colar, no futuro vamos detalhar.

```php
<?php
$menu = new TMenuDhtmlx();
$menu->add('1', null, 'Hello', 'modulos/hello.php');
$menu->getXml();
?>
```

Crie o arquivo `index.php` na raiz do projeto. É só copiar e colar, no futuro vamos detalhar.
```php
<?php
include ('../base/classes/webform/TApplication.class.php');

$app = new TApplication();
$app->setTitle('Hello');
$app->setSigla('hw');
$app->setVersionSystem('0.0.0');
$app->setLoginInfo('Bem-vindo');
$app->setMainMenuFile('includes/menu.php');
$app->run();
?>
```

Crie o arquivo `modulos/hello.php` na pasta modulos. É só copiar e colar, no futuro vamos detalhar.
```php
<?php
$primaryKey = 'COD_MUNICIPIO';
$frm = new TForm('Cadastro de Municípios',600);
$frm->setFlat(true);
$frm->setMaximize(true);
$frm->addHiddenField( $primaryKey ); // coluna chave da tabela
$frm->addHiddenField( 'whereGrid');
$dadosUf = UfDAO::selectAll('NOM_UF');
$frm->addSelectField('COD_UF','Estado:',true,$dadosUf,null,null,null,null,null,null,'-- selecione um item --',0);
$frm->addTextField('NOM_MUNICIPIO', 'Nome município:', 50, true);
$frm->addSelectField('SIT_ATIVO', 'Ativo:', true, 'S=Sim,N=Não', true,null,null,null,null,null,'-- selecione um item --',0);
$frm->addButton('Salvar', null, 'Salvar', null, null, false, false);
$frm->addButton('Limpar', null, 'Limpar', null, null, false, false);
$frm->show();
?>
```

**TUTORIAL NÃO ESTÁ COMPLETO**

Basta criá-lo no mesmo nível da(s) aplicação(ções) e alterar a referência no(s) includes do index.php adicinando “../” no caminho do diretório base/, veja o exemplo de como ficaria organizada a estrutura de diretórios para várias aplicações com a mesma base/:

# Automatizando a criação de aplicação

O *SysGen* é um gerador de sistemas em [FormDin](https://github.com/bjverde/formDin). Tem como objetivo: 

**Escreve menos, faça mais. Mas "Falar é fácil. Me mostre o código"!** 

O gerador de sistemas lê um banco de dados e gera uma tela crud para cada uma das tabelas montando o esqueleto do sistema. O código gerado é semelhante ao seu código escrito manualmente, é um código de fácil manutenção e modificação utilizando o como framework [FormDin](https://github.com/bjverde/formDin) para o novo sistema.

* Reconhece o tipo de campo do banco é cria o campo equivalente no formDin
* Reconhece se é um campo do banco obrigatório ou não, e deixa o campo no formDin da mesma forma.
* Reconhece as chaves estrangeiras do banco, e cria um campo select field no formDin
* todos os campos podem ser utilizados como parâmetro de busca

Veja o tutorial [Do Zero até Rodar](https://github.com/bjverde/sysgen/wiki/Do-Zero-at%C3%A9-Rodar) que irá te ajudar com o sysGen.

![Esquema do SysGen](https://raw.githubusercontent.com/bjverde/sysgen/master/images/2-code-gen-database-first.png)

## Funciona com o bancos
* SQLlite
* MySQL
* SQL Server
* PostGresSQL

# Próxima etapa ?
[[4 - Versões e versionamento | Versões-e-versionamento]]