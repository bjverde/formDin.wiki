Relatórios em PDF no formDin são gerados utilizando a classe TPDF que é um extensão da famosa classe [FPDF na versão 1.81](http://www.fpdf.org/) com alguns elementos para facilitar a criação de relatórios. 

**O FPDF 1.81 e não funciona corretamente com UTF-8. Os arquivos que geram o PDF podem ser UTF-8 porém deverá converta todas as string com utf8_decode ou similar.**


Na aplicação de exemplo v1.0 existem 5 exemplos de relatórios PDF funcionando.
1. [Formulário chamando um PDF](https://github.com/bjverde/formDin/blob/master/appexemplo_v1.0/modulos/pdf/exe_pdf01.php)
1. [Formulário com grid simples](https://github.com/bjverde/formDin/blob/master/appexemplo_v1.0/modulos/pdf/exe_pdf02.php)
1. [Formulário com grid embutido](https://github.com/bjverde/formDin/blob/master/appexemplo_v1.0/modulos/pdf/exe_pdf03.php)
1. [Formulário com PDF simples](https://github.com/bjverde/formDin/blob/master/appexemplo_v1.0/modulos/pdf/exe_pdf04.php)
1. [Formulário com dois grides](https://github.com/bjverde/formDin/blob/master/appexemplo_v1.0/modulos/pdf/exe_pdf05.php)

A grande vantagem de usar TPDF é o uso dos métodos abaixo que facilitam a criação de relatórios.
* setData($arrayFormDin) - inicia um grid em um PDF
* addColumn - informa quais colunas devem ser usadas semelhante ao grid do formDin
* cabecalho
* rodape

# O que pode ser feito ?
Tudo que pode ser feito com [FPDF na versão 1.81](http://www.fpdf.org/) pode ser feito com TPDF 

* Documentação do FPDF em PT-BR http://www.fpdf.org/en/dl.php?id=139
* Documentação do FPDF http://www.fpdf.org/en/doc/index.php
* Tutoriais do FPDF http://www.fpdf.org/en/tutorial/index.php
* Diversos Scripts prontos http://www.fpdf.org/en/script/index.php

# Próxima etapa ?
[[14 - Componentes Avançados | Componentes Avançados]]