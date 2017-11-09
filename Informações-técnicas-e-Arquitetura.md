# Informações técnicas

## Sobre as branchs
* Master - tem as modificações e novidades
* copyLEB - copia de versão original, congelada e sem alterações. Conforme Luís Eugênio Barbosa
* UTF-8 - Um tentativa para deixar o projeto com o formato UTF-8. 
* ANSI - Uma copia do master

## Informações

* arquivos do projeto
    * ANSI
    * retorno do carro formato Windows
* PHP 5.4.x ou superior

### Bibliotecas utilizadas
* fPDF 1.81
* Ckeditor 3
* JQuery 1.6

## Versões
* [4.1.2 - 06/11/2017 tag v4.1.2](https://github.com/bjverde/formDin/releases/tag/v4.1.2)
   * :bug: correção Bug critico no gerador crud com paginação via SQL para MSSQL
* [4.1.1 - 06/11/2017 tag v4.1.1](https://github.com/bjverde/formDin/releases/tag/v4.1.1)
   * paginação via SQL para MS SQL Server 2012 ou superior
   * gerador crud para paginação via SQL para MySQL e MSSQL
   * correção do bug do zebrado no grid paginado
* 4.1.0 - 31/10/2017 tag v4.1.0 com paginação via SQL para o MySQL
* 4.0.0 - Versão orignal, Brach copyLEB 

# Arquitetura
O FormDin compõe-se por um conjunto de componentes de software, que proveem uma arquitetura básica para o desenvolvimento de aplicações web baseadas em um menu principal,  formulários de entrada de dados e relatórios.
A estrutura da aplicação utilizada pelo FormDin é composta por três classes a saber: TApplication, TForm e TPDOConnection. Elas são responsáveis pela implementação do padrão MVC ( Model, View e Controller).

A classe TApplication (controller) é a responsável por receber as requisições e executar as ações pertinentes.
A classe TForm ( view ) é a responsável pela criação dos formulários de entrada de dados.
A classe TPDOConnection (model) é a responsável em recuperar e gravar as informações no banco de dados.

![Diagrama da Arquitetura Utilizada pelo FormDin](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/arquitetura.png)

![Fluxo](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/fluxo.png)