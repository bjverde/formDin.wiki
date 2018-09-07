Xdebug é uma aprimorada extensão para a linguagem PHP que fornece funcionalidades de debug, profiling e trace. Atualmente desenvolver em PHP sem utilizar o Xdebug é quase querer ser amador[1]. 

Uma das ferramentas mais úteis no desenvolvimento de software é um depurador apropriado. Ele permite que você trace a execução do seu código e monitore os itens na pilha de execução. XDebug, um depurador de PHP, pode ser utilizado por várias IDEs para prover breakpoints e inspecionar a pilha. Ele também lhe permite que ferramentas como PHPUnit e KCacheGrind realizem análise de cobertura e perfis de código. [2]

````INI
[xdebug]
zend_extension ="D:/wamp/bin/php/php7.1.16/zend_ext/php_xdebug-2.6.0-7.1-vc14.dll"
xdebug.remote_enable=On
xdebug.remote_autostart = on
xdebug.remote_host="localhost"
xdebug.remote_port=9000
xdebug.remote_handler="dbgp"
xdebug.profiler_enable = off
xdebug.profiler_enable_trigger = Off
xdebug.profiler_output_name = cachegrind.out.%t.%p
xdebug.profiler_output_dir ="D:/wamp/tmp"
xdebug.show_local_vars=0
````


# Links de referencia 
* [1] Instalando e configurando o Xdebug no Wamp Server - https://www.devmedia.com.br/instalando-e-configurando-o-xdebug-no-wamp-server/28378
* [2] PHP Do Jeito Certo, Xdebug - http://br.phptherightway.com/#xdebug
* http://www.diogomatheus.com.br/blog/php/depuracao-de-aplicacoes-php-com-xdebug/

# Próxima etapa ?
[[4 - Informações técnicas | Informações-técnicas]]