Para este projeto estarei utilizando o Linux Mint 18.1

# Passo a Passo

### 1 Instalar o sistema normalmente

```shell
sudo apt-get update
sudo apt-get dist-upgrade
```

### 2 Instalando o Phalcon PHP
```SHELL
curl -s "https://packagecloud.io/install/repositories/phalcon/stable/script.deb.sh" | sudo bash
sudo apt-get install php7.0-phalcon

# Se der erro ao instalar, Editar o arquivo
sudo nano /etc/apt/sources.list.d/phalcon_stable.list

# de: 
# deb https://packagecloud.io/phalcon/stable/linuxmint/ sarah main # ( or serena for LM 18.1)
# deb-src https://packagecloud.io/phalcon/stable/linuxmint/ sarah main # ( or serena for LM 18.1)
# Para:
# deb https://packagecloud.io/phalcon/stable/ubuntu/ xenial main
# deb-src https://packagecloud.io/phalcon/stable/ubuntu/ xenial main

sudo apt update
sudo apt install php7.0-phalcon -y
sudo service apache2 restart
```

### 2.1 Instalando agora as ferramentas do Phalcon para desenvolvedores

Criar um arquivo chamado composer.json de preferencia na pasta do usuario, contendo o código abaixo.

```JS
{
    "require": {
        "phalcon/devtools": "dev-master"
    }
}
```

Depois executar o composer para instalar o Phalcon Dev Tools

```SHELL
# Instalar o pacote
composer install

# Criar um link simbolico para acessar globalmente
ln -s ~/vendor/bin/phalcon.php /usr/bin/phalcon

# Dar permissão para que o link seja executado
chmod ugo+x /usr/bin/phalcon
```

### Instalando o PhpStorm EAP
- Download: https://confluence.jetbrains.com/display/PhpStorm/PhpStorm+Early+Access+Program
- Manual de Instalação: http://www.edivaldobrito.com.br/ide-phpstorm-no-linux/
