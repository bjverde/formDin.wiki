# Informações técnicas

## Sobre as branchs
* [Master](https://github.com/bjverde/formDin) - tem as modificações e novidades
* [copyLEB](https://github.com/bjverde/formDin/tree/copyLEB) - copia de versão original, congelada e sem alterações. Conforme copia fornecida por Luís Eugênio Barbosa em setembro de 2017.
* JQUERY19- Branch temporária, Migração para JQuery 1.9
* UTF8 - Outra Branch temporária, foi utilizada para migrar o FormDin para UTF8. Agora é utilizada para outros testes

## Informações

* arquivos do projeto
    * UTF8 sem BOM
    * retorno do carro formato Windows
* PHP 5.6.x ou superior (compatível como 7.2.0)

### Banco de Dados
Devido o PHP-PDO o formDin é compatível com a maior parte do banco relacionais.

* SQLite
* MySQL
* Microsoft SQL Server
* PostgreSQL
* MongoBD - NoSQL via [mongo-php-library](https://github.com/mongodb/mongo-php-library)
* Oracle
* MsAcess

### Bibliotecas utilizadas
* fPDF 1.81
* CaptchaSecurityImages 
* JQuery 1.6
* [jQuery UI Layout Plug-in](http://layout.jquery-dev.com/demos.cfm)
* Ckeditor 3.6
* TinyMCE 3.3.4 (2010-04-27)
* [Font Awesome Icons 5.0.6](https://fontawesome.com/icons?d=gallery) 
* PHPUnit - para o testes unitários
* Composer - para gerenciamento de dependências. Veja mais detalhes abaixo


# Arquitetura
O FormDin compõe-se por um conjunto de componentes de software, que proveem uma arquitetura básica para o desenvolvimento de aplicações web baseadas em um menu principal,  formulários de entrada de dados e relatórios.

* [Tela exemplo formDin 4.1.5 App01](https://raw.githubusercontent.com/bjverde/formDin/utf8/documents/img/screenshot-2018-2-4_APPEV1_01.png)
* [Tela exemplo formDin 4.1.5 App02](https://raw.githubusercontent.com/bjverde/formDin/utf8/documents/img/screenshot-2018-2-4_APPEV2_01.png)


A estrutura da aplicação utilizada pelo FormDin é composta por três classes a saber: TApplication, TForm e TPDOConnection. Elas são responsáveis pela implementação do padrão MVC ( Model, View e Controller):

* TApplication (controller) é a responsável por receber as requisições e executar as ações pertinentes.
* TForm ( view ) é a responsável pela criação dos formulários de entrada de dados.
* TPDOConnection (model) é a responsável em recuperar e gravar as informações no banco de dados.

![Diagrama da Arquitetura Utilizada pelo FormDin](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/arquitetura.png)

![Fluxo](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/fluxo.png)

## Estrutura da uma aplicação feita com formDin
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

# Composer - 0 Gerenciamento de dependências
Composer é uma ferramenta para gerenciamento de dependências para o PHP que vem ganhando espaço e se tornando cada vez mais indispensável. Está na lista de dicas do [PHP DO JEITO CERTO](http://br.phptherightway.com/)

Informações sobre o composer
* https://getcomposer.org/
* https://tableless.com.br/composer-para-iniciantes/
* http://desenvolvimentoparaweb.com/php/composer-a-evolucao-php/
* http://desenvolvimentoparaweb.com/php/composer-php-5-macetes/


## Composer - comandos básicos

install
` D:/wamp/bin/php/php7.1.9/php.exe D:/wamp/bin/php/composer1.6.5/composer.phar install`


Update
`D:/wamp/bin/php/php7.1.9/php.exe D:/wamp/bin/php/composer1.6.5/composer.phar install`


pronto para a Produção
` D:/wamp/bin/php/php7.1.9/php.exe D:/wamp/bin/php/composer1.6.5/composer.phar dump-autoload --optimize`


# Próxima etapa ?
[[3 - Primeira Aplicação | Primeira-Aplicação]]