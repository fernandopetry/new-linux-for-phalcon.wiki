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

```JS
{
    "require": {
        "phalcon/devtools": "dev-master"
    }
}
```
