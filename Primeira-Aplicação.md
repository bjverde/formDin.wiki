Considerando que os passos acima foram executados com sucesso, vamos dar um exemplo de como criar uma aplicação simples, com um menu e um formulário de entrada de dados sem acesso a banco de dados, somente a título de demonstração.
Crie um diretório chamado appteste/ no seu servidor web. O endereço de acesso pelo browser será: http://localhost/appteste/. 

Lembrando que esta aplicação é um novo diretório, fora do diretório minha_aplicacao/ que foi criado para explicar a estrutura de diretórios no tópico anterior. Não confundir.
Descompacte o arquivo do FormDin ou baixe do SVN dentro deste diretório appteste/ ficando com a seguinte estrutura: appteste/base/. Se você já tiver baixado o zip ou já tiver o diretório base do exemplo inicial “minha_aplicacao/” não precisa fazer novamente, basta copiá-lo para dentro do diretório appteste/.
Existe também a possibilidade de utilizar o diretório base/, único, para todas as aplicações.

Basta criá-lo no mesmo nível da(s) aplicação(ções) e alterar a referência no(s) includes do index.php adicinando “../” no caminho do diretório base/, veja o exemplo de como ficaria organizada a estrutura de diretórios para várias aplicações com a mesma base/:

# Próxima etapa ?
[[3 - Versões e versionamento | Versões-e-versionamento]]