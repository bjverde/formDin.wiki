O Formulário é que dá nome do formDin (Formulário Dinâmico), lembrando o formDin iniciou em 2004 em uma época que a web era praticamente paginas estáticas. Então criar um formulário para envio de dados eram algo não trivial. Se esse formulário fosse dinâmico era algo muito desejado.

Todo formulário é criado com a classe TForm que é uma das classes mais importantes do formDin. Veja a lista completa [[das principais classes por tamanho | Arquitetura-do-formDin#principais-classes-php-do-formdin-por-tamanho]]

# Chamando um formulário

A forma padrão de chamar um formulário é via menu 

Porém é possível chamar um formulário diretamente via URL como no exemplo abaixo 
http://localhost/formDin/appteste/index.php?modulo=pedido

Lembrando a variável modulo segue o mesmo principio do parâmetro strUrl na criação do menu. Veja mais detalhes em [[O quarto parâmetro strUrl | Menu-Básico#o-quarto-parâmetro-strurl]]


# Da tela ao banco
Durante o desenvolvimento e manutenção de sistemas é importante saber qual tela o usuário estava usando. Uma das formas é olhar no canto direito inferior da tela onde a seta está apontando.
![Screen Shot Appteste pedido](https://raw.githubusercontent.com/bjverde/formDin/master/documents/img/appteste_tela01_indicacao_modulo.png)

Uma vez com o código aberto deve ser observado no switch de ações qual método é chamado.

# Próxima etapa ?
[[12 - Autenticando o usuário | Autenticando-o-usuário]]