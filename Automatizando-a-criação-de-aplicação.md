Se você chegou até aqui seguindo toda a sequencia deve estar se perguntando **POR QUE, SÓ agora me fala isso ?????**. A resposta é simples a automatização apenas irá facilitar a criação da aplicação, contudo você deverá ter o conhecimento do funcionamento básico.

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

Abaixo Vídeo de apresentação do SysGen, 10 minutos
[![SysGen](http://img.youtube.com/vi/GdPEt5H6l_Q/0.jpg)](http://www.youtube.com/watch?v=GdPEt5H6l_Q "SysGen vídeo no Youtube")

## Funciona com o bancos
* SQLlite
* MySQL
* SQL Server
* PostGresSQL

# Próxima etapa ?
20 - [[Segurança]]