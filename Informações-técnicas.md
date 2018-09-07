Esse capitulo apresenta algumas informações técnicas básica sobre o formDin. Se você é um desenvolver mais experiente ou deseja se aprofundar no funcionamento do formDin recomendo o capítulo  [[ Arquitetura do formDin | Arquitetura-do-formDin]]

# Sobre as branchs
* [Master](https://github.com/bjverde/formDin) - tem as modificações e novidades
* [copyLEB](https://github.com/bjverde/formDin/tree/copyLEB) - copia de versão original, congelada e sem alterações. Conforme copia fornecida por Luís Eugênio Barbosa em setembro de 2017.
* JQUERY19- Branch temporária, Migração para JQuery 1.9
* UTF8 - Outra Branch temporária, foi utilizada para migrar o FormDin para UTF8. Agora é utilizada para outros testes

# Informações

* arquivos do projeto
    * UTF8 sem BOM
    * retorno do carro formato Windows
* PHP 5.6.x ou superior (compatível como 7.2.0)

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
* fPDF 1.81
* CaptchaSecurityImages 
* JQuery 1.6
* [jQuery UI Layout Plug-in](http://layout.jquery-dev.com/demos.cfm)
* Ckeditor 3.6
* TinyMCE 3.3.4 (2010-04-27)
* [Font Awesome Icons 5.0.6](https://fontawesome.com/icons?d=gallery) 
* PHPUnit - para o testes unitários
* Composer - para gerenciamento de dependências. Veja mais detalhes abaixo




# Próxima etapa ?
[[5 - Primeira Aplicação | Primeira-Aplicação]]