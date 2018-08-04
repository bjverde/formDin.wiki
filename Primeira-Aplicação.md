Considerando que os passos acima foram executados com sucesso, vamos dar um exemplo de como criar uma aplicação simples, com um menu e um formulário de entrada de dados sem acesso a banco de dados, somente a título de demonstração.
Crie um diretório chamado appteste/ no seu servidor web. O endereço de acesso pelo browser será: http://localhost/appteste/. 

Lembrando que esta aplicação é um novo diretório, fora do diretório minha_aplicacao/ que foi criado para explicar a estrutura de diretórios no tópico anterior. Não confundir.
Descompacte o arquivo do FormDin ou baixe do SVN dentro deste diretório appteste/ ficando com a seguinte estrutura: appteste/base/. Se você já tiver baixado o zip ou já tiver o diretório base do exemplo inicial “minha_aplicacao/” não precisa fazer novamente, basta copiá-lo para dentro do diretório appteste/.
Existe também a possibilidade de utilizar o diretório base/, único, para todas as aplicações.

Basta criá-lo no mesmo nível da(s) aplicação(ções) e alterar a referência no(s) includes do index.php adicinando “../” no caminho do diretório base/, veja o exemplo de como ficaria organizada a estrutura de diretórios para várias aplicações com a mesma base/:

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

## Funciona com o bancos
* SQLlite
* MySQL
* SQL Server
* PostGresSQL

# Próxima etapa ?
[[4 - Versões e versionamento | Versões-e-versionamento]]