# O que é o Docker

Primeiro temos que definir o que não é Docker. Docker não é um sistema de virtualização tradicional. Enquanto em um ambiente de virtualização tradicional nós temos um S.O. completo e isolado, dentro do Docker nós temos recursos isolados que utilizando bibliotecas de kernel em comum (entre host e container), isso é possível pois o Docker utiliza como backend o nosso conhecido LXC.

fonte: https://www.mundodocker.com.br/o-que-e-docker/

# Existe um ambiente FormDin para Docker ?
Existem diversas imagens Docker prontas para rodar. Algumas imagens
* [Debian 10, com PHP 7.4 e Drive para SQL Server](https://github.com/bjverde/formDocker/tree/master/debian10_php7.4_mssql)
* [Debian 9, com PHP 7.3 e Drive para SQL Server](https://github.com/bjverde/formDocker/tree/master/debian9_php7.3_mssql)
* [Debian 8, com PHP 7.1 e Drive para MonboDB](https://github.com/bjverde/formDocker/tree/master/debian_php7.1_mongo)

A lista completa pode ser vista em https://github.com/bjverde/formDocker

# Instalado o Docker

## Instalação no Windows 10
Antes de instalar o Docker é muito recomendavel que instale o [WSL2 no Windows 10](https://docs.microsoft.com/pt-br/windows/wsl/install-win10) só depois [instale o Docker](https://docs.docker.com/docker-for-windows/install/)



## Instalação no Linux
* Debian - https://docs.docker.com/engine/install/debian/
* Ubuntu - https://docs.docker.com/engine/install/ubuntu/
### Docker Desktop no Linux
https://computingforgeeks.com/install-docker-desktop-on-ubuntu/