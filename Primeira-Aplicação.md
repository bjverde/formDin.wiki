Esse capitulo irá te ajudar criar uma aplicação do zero, passando por cada etapa. Existem 4 aplicações de exemplos já feitas. Você pode olhar diretamente cada aplicação.

* appexemplo_form_alone - exemplo de uma pagina sem sistema.
* appexemplo_v1.0 - Exemplos simples de quase todos os recurso possíveis.
* appexemplo_v2.0 - Exemplo de uma sistema conectando no mysql com telas totalmente funcionais.
* appexemplo_v2.5 - Mesmo sistema que a versão 2.0 só que com o todo controle de acesso e segurança.

# Criando a Primeira Aplicação
[Baixe o formDin](https://github.com/bjverde/formDin/wiki/Baixando-o-formDin) e descompacte na pasta **`formDin`** dentro do seu servidor web. Exemplos:

* Se está usando Wamp com Windows ficará `d:\wamp\www\formDin`
* Se está usando Apache com Linux ficará `\var\www\formDin` (geralmente Debian \ Ubuntu)

Considerando que os passos acima foram executados com sucesso, é hora de criar uma aplicação simples para demonstração. Terá menu, um formulário de entrada de dados. Crie um diretório chamado `appteste/` dentro da pasta `formDin`.

**ATENÇÃO**: Arquivos e pastas devem ser criados com mesma estrutura de caracteres maiúsculos e minúsculos. Esse cuidado evitará problemas com servidores Linux / Unix / Mac

A estrutura de pasta ficará semelhante a imagem abaixo. No lugar o `sysgen` terá `appteste`e será `formDin` e não `formDin_exemplo`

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

$frm = new TForm('Hello, World!');
$frm->setFlat(true);
$frm->setMaximize(true);

$frm->addTextField('NOME', 'Seu nome:', 50, true);
$frm->addSelectField('SIT_ATIVO', 'Ativo:', true, 'S=Sim,N=Não', true,null,null,null,null,null,'-- selecione um item --',0);
$frm->addButton('Salvar');
$frm->addButton('Limpar');
$frm->show();
?>
```
# Vendo o resultado

1. Suba seu servidor 
1. Acesse pelo browser a url: http://localhost/formDin/appteste/. 
1. Clicar na palavra Hello no canto esquerdo 
1. Devera aparecer algo semelhante a imagem abaixo

![Screen Shot Appteste](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/appteste_tela00.png)

## Estrutura de uma aplicação feita com formDin
Toda aplicação criada com o FormDin, necessita do arquivo index.php e de três diretórios/pasta obrigatórias para o funcionamento da aplicação, sendo: 
* ../base/  - é onde fica o framework e seus arquivos não devem ser alterados, sob pena de em uma nova versão sobrescrever as suas alterações. Recomendável que fique fora da pasta da aplicação;
* includes/ - é onde deverá ficar o arquivo de configuração da conexão com o banco de dados, devendo ser também utilizado para outros arquivos de apoio, comuns a toda a aplicação;
* modulos/  - é onde deve ser criada toda a estrutura de formulários da aplicação, podendo ser organizado também em subdiretórios.

Para manter a organização dos arquivos da aplicação, é aconselhável criar os seguintes diretórios
quando necessário:

* ajuda/ - arquivos de ajuda, change log e arquivos diversos;
* classes/ - aqui podem ficar suas classes de regras de negocio;
* css/ - para armazenamento das folhas de estilos e;
* dao/ - classes DAO e VO;
* imagens/ - para armazenamento das imagens;
* js/ - para armazenamento de arquivos de códigos javascripts que forem necessários para o
funcionamento e customização da aplicação.

Veja a estrutura de pastas de arquivos das aplicações de exemplo
* [App 1](https://github.com/bjverde/formDin/tree/master/appexemplo_v1.0)
* [App 2](https://github.com/bjverde/formDin/tree/master/appexemplo_v2.0)




# Próxima etapa ?
[[5 - Entendendo a primeira aplicação | Entendendo-a-primeira-aplicação]]