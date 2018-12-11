[[Chamar o formulário via GET da url | O-Formulário#chamando-um-formulário]] pode ser uma falha de segurança principalmente se o seu usuário precisa ser autenticado e autorizado. O formDin conta com uma proteção se setLoginFile foi informado no index e não tem uma sessão aberta, impedido o carregamento da tela. Mais informações em [[ Autenticando o usuário > alterando o index.php | Autenticando-o-usuário#alterando-o-indexphp]]

Chamar um formulário via url completa também não irá funcionar por dois motivos: 1 - Só no index tem a lista completa para carregas todos os módulos; 2 - Aplicações geradas com SysGen a primeira linha tem `defined('APLICATIVO') or die()`; Exemplo de chamada diretamente 

http://localhost/curso/appexemplo_v1.0/modulos/exe_campo_ajuda.php

**Um possível problema** é usuário **não** autorizados solicitar um formulário via GET.

# Resolvendo o problema do usuário não autorizado

[[Perfis de acesso]]

# Próxima etapa ?
21 - [[Layout e CSS]]