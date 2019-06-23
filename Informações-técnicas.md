Esse capitulo apresenta algumas informações técnicas básica sobre o formDin. Se você é um desenvolver mais experiente ou deseja se aprofundar no funcionamento do formDin recomendo o capítulo  [[ Arquitetura do formDin | Arquitetura-do-formDin]]

# Sobre as branchs
* [Master](https://github.com/bjverde/formDin) - tem as modificações e novidades
* [copyLEB](https://github.com/bjverde/formDin/tree/copyLEB) - copia de versão original, congelada e sem alterações. Conforme copia fornecida por Luís Eugênio Barbosa em setembro de 2017.
* JQUERY19- Branch temporária, Migração para JQuery 1.9
* UTF8 - Outra Branch temporária, foi utilizada para migrar o FormDin para UTF8. Agora é utilizada para outros testes

O Próxima grande versão do FormDin está em um projeto separado veja em [FormDin 5](https://github.com/bjverde/formDin5)

# Informações

* Arquivos do projeto
    * UTF8 sem BOM
    * retorno do carro formato Windows
* PHP 5.6.x ou superior (compatível como 7.2.X)



# Importância de atualizar o PHP

**Procure usar a versão 7.3.X** por questões de desempenho e atualizações de segurança. 

* Site oficial sobre o suporte - http://php.net/supported-versions.php
* Novidades do PHP 7.3 e desempenho - https://king.host/blog/2018/12/php-7-3-disponivel/
* PHP 7: até 9 vezes mais rápido que o PHP 5.6 - https://imasters.com.br/back-end/php-7-ate-9-vezes-mais-rapido-que-o-php-5-6
* Os Benchmarks Definitivos para PHP 5.6, 7.0, 7.1, 7.2 & HHVM (2018) - https://kinsta.com/pt/blog/php-7-hhvm-benchmarks/
* Performance e velocidade no PHP7, vale apena migrar? - https://www.isbrasil.info/blog/performance-e-velocidade-no-php7-vale-apena-migrar.html


## Banco de Dados
Devido o PHP-PDO o formDin é compatível com a maior parte do banco relacionais.

* SQLite
* MySQL
* Microsoft SQL Server
* PostgreSQL
* MongoBD - NoSQL via [mongo-php-library](https://github.com/mongodb/mongo-php-library)
* Oracle
* MsAcess

## Bibliotecas utilizadas
Veja a lista instalada via [Composer.json](https://github.com/bjverde/formDin/blob/master/base/composer.json)

* CaptchaSecurityImages 
* Ckeditor 3.6
* Composer - para gerenciamento de dependências. Veja mais detalhes abaixo
* [Font Awesome Icons 5.0.6](https://fontawesome.com/icons?d=gallery) 
* fPDF 1.81
* JQuery 1.6
* [jQuery UI Layout Plug-in](http://layout.jquery-dev.com/demos.cfm)
* TinyMCE 3.3.4 (2010-04-27)
* PHPUnit - para o testes unitários
* Slim FrameWork 3.0 - [Para API Rest](https://github.com/bjverde/formDin/wiki/API-REST)



# Próxima etapa ?
[[5 - Primeira Aplicação | Primeira-Aplicação]]