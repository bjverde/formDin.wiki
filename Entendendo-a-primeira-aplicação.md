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