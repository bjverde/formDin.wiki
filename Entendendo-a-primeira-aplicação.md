# Index.php

Tudo na vida começa do inicio, então vamos fazer assim. Toda aplicação feita com formDin inicia no `index.php` na raiz do projeto. Esse arquivo irá carregar o framework, o menu e por consequência seus módulos.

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

## O BASE

Na primeira linha temos o include para Core do formDin FrameWork na pasta base. É nessa pasta que tudo acontece. Para felicidade da maior parte dos desenvolvedores nem precisam saber como tudo funciona.
```php
include ('../base/classes/webform/TApplication.class.php');
```
### Um base único ou um para cada projeto.
A pasta base tem aproximadamente 35 MB, ter uma única pasta base para todos o projeto terá como vantagem imediata a economia de espaço em disco. Como vantagem adicionar é ter um único ponto para atualizar todos os sistemas. 

Ter uma pasta base por projeto dará a flexibilidade de utilizar mais de uma versão do formDin, inclusive utilizar uma versão customizada. O recomendável é não customizar o formDin, assim será mais fácil receber as atualizações.


## Nasce uma nova aplicação

Na linha abaixo nasce uma nova aplicação. É criado um objeto do tipo TApplication na variável $app
```php
$app = new TApplication();
```

Logo depois vamos setar o titulo principal da aplicação

```php
$app->setTitle('Hello');
```


A sigla da aplicação. Esse é um elemento importante caso deseje ter mais uma aplicação em formDin. A sigla irá ajudar separar as SESSION das aplicações, o numero da versão e informações sobre o Login

```php
$app->setSigla('hw');
```

O numero da versão, irá te ajudar saber qual versão do sistema está rodando. O texto sobre [Versionamento Semântico](https://semver.org/lang/pt-BR/) poderá te ajudar entender melhor essa questão caso não saiba.

```php
$app->setVersionSystem('0.0.0');
```