Esse capitulo serve apenas para ajudar quem pretende utilizar o VS Code para desenvolver. Em outubro de 2018 foi disponibilizado para Download o VS Code 1.28.1, todas as dicas e procedimentos são para essa versão. Provavelmente deve funcionar com versões mais antigas.

# Configurando XDebug
**[[pré-requisito ter o XDebug instalado e configurado | Usando-XDebug]].**

No VS Code:
1. Instalar a extensão PHP Extension Pack (Felix Becker), que contém o IntelliSense e o Debugger. Reiniciar o VS Code.
1. Clicar no quarto ícone da lateral esquerda (Debug ou CTRL+SHIT+D)
1. Clicar no ícone da engrenagem ou Configuração ("Configure or Fix 'launch.json'). Escolher a opção PHP, que vai gerar um arquivo json dentro da pasta .vscode do projeto.
1. "No Configurations" ficará "Listen for XDebug"

Dica by José Barbosa de Macedo Junior

# Como usar o XDebug

1. Em um código PHP, clicar ao lado do número de qualquer linha para adicionar o breakpoint.
1. Só teclar F5 para iniciar o debug do código. (a barra status vai mudar de azul para laranja). Caminho alternativo: clicar no ícone de Debug depois no play verde
1. Acessar sua aplicação via URL

Dica by José Barbosa de Macedo Junior