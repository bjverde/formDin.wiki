# Informações técnicas

## Sobre as branchs
* Master - tem as modificações e novidades
* copyLEB - copia de versão original, congelada e sem alterações. Conforme Luís Eugênio Barbosa
* PHP7 - Branch temporária, Tornar compatível com PHP7 
* JQUERY19- Branch temporária, Migração para JQuery 1.9 

## Informações

* arquivos do projeto
    * ANSI
    * retorno do carro formato Windows
* PHP 5.4.x ou superior

### Bibliotecas utilizadas
* fPDF 1.81
* Ckeditor 3
* JQuery 1.6

# Arquitetura
O FormDin compõe-se por um conjunto de componentes de software, que proveem uma arquitetura básica para o desenvolvimento de aplicações web baseadas em um menu principal,  formulários de entrada de dados e relatórios.
A estrutura da aplicação utilizada pelo FormDin é composta por três classes a saber: TApplication, TForm e TPDOConnection. Elas são responsáveis pela implementação do padrão MVC ( Model, View e Controller).

A classe TApplication (controller) é a responsável por receber as requisições e executar as ações pertinentes.
A classe TForm ( view ) é a responsável pela criação dos formulários de entrada de dados.
A classe TPDOConnection (model) é a responsável em recuperar e gravar as informações no banco de dados.

![Diagrama da Arquitetura Utilizada pelo FormDin](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/arquitetura.png)

![Fluxo](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/fluxo.png)