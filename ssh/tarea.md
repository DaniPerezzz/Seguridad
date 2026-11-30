# UP03 - Tarea 1: SSH
## Instalación
### Dani

```
sudo apt update
sudo apt install openssh-server
```

## Configuración en sshd_config

- Passwords en blanco deshabilitadas: `PermitEmptyPasswords no`
- Puerto cambiado: `Port 2222`
- Login de root deshabilitado: `PermitRootLogin no`
- Protocolo 1 deshabilitado: `Protocol 2`
- Tiempo de inactividad: `ClientAliveInterval 60` y `ClientAliveCountMax 2`
- Acceso solo a un usuario: `AllowUsers dani`
- Sin login por contraseña: `PasswordAuthentication no`
- Acceso con clave pública: `PubkeyAuthentication yes`

Aplicar los cambios:

```
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh
```

Servicio activo y escuchando en el puerto 2222:

![img](./img/4.png)

Configuración aplicada:

![img](./img/1.png)

## Clave pública y privada

Desde el cliente se genera el par de claves y se envía la pública al servidor:

```
ssh-keygen -t ed25519
ssh-copy-id -p 2222 dani@192.168.3.196
```

Después se desactivó `PasswordAuthentication` en el servidor.

## Comprobación

Con usuario y contraseña se rechaza la conexión, y con la clave se entra sin pedir contraseña:

```
ssh -p 2222 -o PubkeyAuthentication=no dani@192.168.3.196
ssh -p 2222 dani@192.168.3.196
```

![img](./img/3.png)

Se adjunta el fichero `sshd_config`.