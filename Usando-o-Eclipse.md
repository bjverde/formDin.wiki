Esse capitulo serve apenas para ajudar quem pretende utilizar o [Eclipse PDT](https://www.eclipse.org/pdt/) para desenvolver. Em junho de 2018 foi disponibilizado para [Download Eclipse PDT Photon](https://www.eclipse.org/pdt/), todas as dicas e procedimentos são para essa versão do Eclipse. Provavelmente deve funcionar com versões mais antigas


# Configurando as preferenciais do PHP no Eclipse
Esse procedimento será utilizado em vários outros procedimentos.

1. Abrir o Eclipse, no Menu: Window > Preferences > PHP > Installed PHPs
1. Se tiver apenas uma versão do PHP (maioria dos casos) Clicar em Add. Se tiver mais de uma versão do PHP, clique em Clicar em Search apontando para o diretório que tem os executáveis.
1. Recomendo selecionar a versão mais nova **CLI**


# Criando o Projeto
1. Vc já clonou o formDin na pasta www do servidor web.
1. Na Perspectiva PHP (Menu > Windows > Perspective > Open > PHP )
1. Na Aba Project Explorer clicar com botão direito New.. > Project
1. Na Janela selecionar PHP Project
1. No campo  Project Name informa formDin e clicar Next, depois finesh
1. Com o projeto criado, no titulo clicar com botão direito Propriedades. Não use o alt+enter
1. Clicar em Resoucer, na caixa Text File encoding escolha UTF-8. Em New Text File informe Unix. A Justificativa é respeitar a [PSR-2](https://www.php-fig.org/psr/psr-2/)
1. Para respeitar a [PSR-2](https://www.php-fig.org/psr/psr-2/), usar espaços e não usar TAB. Menu > Windows > Preferences. Na janela clicar em General > Editors > Text Editor. Diplayed tab with = 4 e marcar "Insertt spaces for tabs"


# Configurando PHP e XDebug
**[[pré-requisito ter o XDebug instalado e configurado | Usando-XDebug]].**


1. Clicar duas vezes, ir na aba Debugger
1. Escolher XDebug
1. Clicar OK
1. Clicar na linha Debug, na lista a esquerda
1. Desmarcar "Break at Frist Line", isso vai deixar sua vida um pouco menos chata.
1. Clicar Apply e Close


# Como usar o XDebug modo básico 
1. Abra o arquivo que deseja debugar
1. Na Lateral esquerda ao lado do numero basta clicar 2x até para aparecer uma bolinha
1. Vá ao navegador e rode o que deseja debugar
1. Nesse instante o Eclipse deverá piscar informando que vai mudar para o modo debug

# Links de referencia 
* https://imasters.com.br/back-end/xdebug-instalacao-configuracao-e-utilizacao-com-wamp-server
* https://imasters.com.br/back-end/xdebug-debugger-para-php-rodando-100
* https://www.vivaolinux.com.br/artigo/Debugando-aplicacoes-PHP-com-Xdebug-e-Eclipse-PDT/

# Configurando PHPUnit
**[[pré-requisito ter o PHPUnit instalado e configurado | Usando-o-PHPUnit]].** Lembrando o procedimento abaixo funcionam com PHPUnit instalado via PHAR, não foi testado com a instalação via composer e nem em ambiente em Docker. Tudo foi testado em abril de 2019 com PHP 7.2.14 e PHPUnit 7.2.4

1. [[Verifique se já fez as configurações iniciais | Usando-o-Eclipse#configurando-as-preferenciais-do-php-no-eclipse]]
1. Na Janela de preferência PHP > Tools > PHPUnit
1. Informe o caminho do arquivo PHAR 


## Eclipse + PHPUnit modo básico 
1. Clicar com botão direito na pasta que contem os testes unitários
1. RUN AS > PHPunit Test ou ALT+SHIT+X, U

Se tudo deu certo deverá aparecer uma imagem semelhante a imagem abaixo
![PHPUnit Eclipse](https://www.eclipse.org/community/eclipse_newsletter/2018/march/images/image3.png)

## Eclipse + PHPUnit modo **Debug**
Você pode Debug os testes assim como qualquer código. Para isso o PHP precisa:
1. [[Configurar XDebug para habilitar o Debug | Usando-XDebug#configurar-xdebug-para-habilitar-o-debug]].
1. [[Configurando as preferenciais do PHP no Eclipse | Usando-o-Eclipse#configurando-as-preferenciais-do-php-no-eclipse]]


Se estiver usando o Wamp deverá editar o arquivo php.ini na <DIR INSTALAÇÃO WAMP>\bin\php\<VERSAO DO PHP>\php.ini
Esclarecendo o Apache no wamp utiliza o arquivo phpForApache.ini