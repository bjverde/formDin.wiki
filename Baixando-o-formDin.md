[Manual antigo para instalação](https://github.com/bjverde/formDin/blob/master/documents/Manual_Instalacao_FormDin.pdf)

# Visão Geral
O GitHub permite baixar um projeto de duas formas clonando ou baixando o ZIP. A primeira forma está relacionada ao controle de versão e permissões. A Segunda é um zip normal.

# Clonando.

Para clonar de forma rápida e direta basta usar o comando abaixo.

`git clone https://github.com/bjverde/formDin.git`

Usar o clone é semelhante a frase do Tio Ben "Com grandes poderes, vem grandes responsabilidades". É possível contribuir com o projeto (se tiver permissão), receber as ultimas atualizações e muito mais. Para isso é necessário conhecimento sobre o git, recomendo o [Livro do Git](https://git-scm.com/book/pt-br/v1/Git-Essencial-Obtendo-um-Reposit%C3%B3rio-Git) 


# Baixando o Zip.
O download do Zip, é uma forma mais simples direita para obter uma copia.

Siga o que está na imagem para obter a ultima versão ALFA.
![Download do formDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen01.png)

Para obter uma versão fechada
1. Clique em releases
1. Escolha uma versão, clicando na tag da versão na coluna da esquerda.
1. Depois é só seguir o que está na imagem


# O que é cada pasta e arquivo ?

* appexemplo_form_alone - exemplo de uma pagina sem sistema.
* appexemplo_v1.0 - Exemplos simples de quase todos os recurso possíveis.
* appexemplo_v2.0 - Exemplo de uma sistema conectando no mysql com telas totalmente funcionais.
* appexemplo_v2.5 - Mesmo sistema que a versão 2.0 só que com o todo controle de acesso e segurança.
* base - é o local onde toda a mágica acontece. Aqui tem o FormDin propriamente dito. ***É CORE do formDin***
* documents - Documentos e informações complementares
* modelo_banco_exemplos - todos os scripts do MySQL para funcionar os exemplos 2.0 e 2.5
* phpunit-code-coverage - html com a cobertura dos testes unitários do PHPUnit
* .gitignore  - arquivo do git para ignorar 
* CONTRIBUTING.md - como contribuir com o projeto
* LICENSE - licença de uso
* README.md - Leia-me com uma visão geral

# Próxima etapa ?
[[2 - Instalado e Configurando Ambiente de Desenvolvimento | Instalado-e-Configurando-o-Ambiente-de-Desenvolvimento]]