# Tarea 1: Hash e integridad en Linux
## Dani Perez 
### ASIR 2


---
---

## Apartado 1. Fundamentos del hash

### 1.1 Creación del fichero

```bash
echo -n "Me gustan las hamburguesas" > mensaje.txt
```

Uso `-n` para que no se añada el salto de línea al final.

### 1.2 Hash con distintos algoritmos

```bash
md5sum mensaje.txt
sha1sum mensaje.txt
sha256sum mensaje.txt
sha512sum mensaje.txt
b2sum mensaje.txt
```

![](img/1.png)

Resultados y longitud de cada uno:

```
MD5     (32 caracteres)   2c7d4fa0056925783eaf075d2936dd3f
SHA-1   (40 caracteres)   cff34c2d8fb2c7e67929434571ba3f05c3bb2217
SHA-256 (64 caracteres)   3b3c1a1d6319561bd1ebf8c214cd77833e6cd6531fa41c47d2cb6dc5ce2152ba
SHA-512 (128 caracteres)  e85df8c5e96e4ce0bdbc02448ba883e8d380bff653151e7b4386e439da22c250e5e665a08033b1798d985e584e4f7affef935dca11a854c880ef4e6023d5bbb6
BLAKE2b (128 caracteres)  c43aff1937b269d77e8c2f5076a97b903c7c4b262ffa02cbfb2579380f743c90ad3f5251fea5e920f57f5f0daaf6a273ad93e90ea954096489b0b0aee9fefd6c
```

Cada carácter hexadecimal son 4 bits, así que MD5 tiene 128 bits, SHA-1 160, SHA-256 256, y SHA-512 y BLAKE2b 512. La longitud no depende del tamaño del fichero: da igual que hagas el hash de una palabra o de una ISO entera, siempre sale igual de largo

### 1.3 SHA-256 con OpenSSL

```bash
openssl dgst -sha256 mensaje.txt
```

![](img/2.png)

Sale **el mismo hash que con `sha256sum`** porque los dos programas usan el mismo algoritmo y solo cambia la forma de mostrar el resultado

### 1.4 Modificación de un carácter

Añadí un punto al final del texto y volví a calcular el hash:

```bash
echo -n "Me gustan las hamburguesas." > mensaje.txt
cat mensaje.txt
sha256sum mensaje.txt
```

![](img/3.png)

```
Antes:   3b3c1a1d6319561bd1ebf8c214cd77833e6cd6531fa41c47d2cb6dc5ce2152ba
Después: 2bf001586dca0df949a2c833169a9b2281f75d6e8043044cf214bb1e846e3909
```

Comparando posición por posición solo **coinciden 6 de los 64 caracteres**, y es pura casualidad. Esto demuestra el **efecto avalancha** que con cambiar un solo carácter el hash cambia por completo, y mirando el resultado no se puede saber si los textos se parecían ni qué se ha cambiado.

### 1.5 `echo` frente a `echo -n`

```bash
echo -n "Holaa" | sha256sum
echo "Holaa" | sha256sum
```

![](img/4.png)

Salen diferentes porque `echo` sin `-n` mete un salto de línea al final. En el segundo caso se está calculando el hash de `Holaa\n` y no de `Holaa`, y con un byte de diferencia ya cambia todo. Al principio me pasó esto al crear `mensaje.txt` sin el `-n` y me salían otros hashes.

### Preguntas

**a) ¿Es posible "descifrar" un hash?**

No, porque un hash no es un cifrado. No hay clave ni manera de hacer la operación al revés, y además se pierde información, ya que una entrada de cualquier tamaño se queda en una salida de tamaño fijo. Lo único que se puede hacer es ir probando entradas hasta que una dé el mismo hash fuerza bruta o diccionario. Eso funciona con contraseñas débiles, pero es adivinar, no descifrar.

**b) ¿Qué es una colisión y por qué MD5 y SHA-1 se consideran inseguros?**

Una colisión es cuando dos entradas distintas dan el mismo hash. En un buen algoritmo encontrar una debería ser prácticamente imposible. En MD5 se pueden generar en muy poco tiempo con un ordenador normal. Esto significa que un atacante podría preparar un fichero malicioso con el mismo hash que uno legítimo, y por eso ya no sirven para comprobar que algo no se ha modificado. Ahora se usa SHA-256 o superior.

---

## Apartado 2. Verificación de ficheros con ficheros de sumas

### 2.1 y 2.2 Ficheros y fichero de sumas

```bash
mkdir practica
echo "..." > a.txt
echo "..." > b.txt
echo "..." > c.txt
sha256sum a.txt b.txt c.txt > SUMAS.sha256
cat SUMAS.sha256
```

![](img/5.png)

El fichero de sumas guarda una línea por fichero con el hash y el nombre.

### 2.3 Verificación

```bash
sha256sum -c SUMAS.sha256
```

![](img/6.png)

**Los tres coinciden**, porque no se ha tocado nada desde que se generaron las sumas.

### 2.4 Modificación de b.txt

```bash
echo "otra cosa" >> b.txt
sha256sum -c SUMAS.sha256
```

![](img/7.png)

**b.txt ya no coincide.** Al cambiar su contenido cambia el hash, y al final sale un aviso de que una suma no coincidió.

### 2.5 Borrado de c.txt

```bash
rm c.txt
sha256sum -c SUMAS.sha256
```

![](img/8.png)

Para c.txt sale que **no existe el archivo** y `FAILED open or read`, y al final un aviso aparte de que no se pudo leer un fichero. La diferencia con b.txt es que b.txt existe y se puede calcular su hash, pero no coincide porque está **modificado**. En cambio, c.txt ni siquiera se puede leer porque **falta**

### 2.6 Opción `--ignore-missing`

```bash
sha256sum -c --ignore-missing SUMAS.sha256
```

Con esta opción los ficheros que no existen se ignoran, así que no sale nada de c.txt y solo se comprueban a.txt y b.txt.

Es útil cuando el fichero de sumas incluye muchos ficheros y solo te has descargado alguno. Por ejemplo, el SHA256SUMS de Debian tiene los hashes de todas las ISO, y tú normalmente solo te bajas una. Sin esta opción saldría un error por cada imagen que no tienes. Lo usé así en el apartado 3.

---

## Apartado 3. Verificación de una descarga real

He elegido **Debian 13.7.0**.

### 3.1 Descarga

URLs utilizadas:

- Imagen: https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso
- Sumas: https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/SHA256SUMS
- Firma: https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/SHA256SUMS.sign

### 3.2 Verificación de integridad

```bash
sha256sum -c --ignore-missing sum.sha256
```

![](img/9.png)

sum.sha256 es el SHA256SUMS oficial.
 **La suma coincide**, así que la ISO se ha descargado bien y está completa.

### 3.3 Verificación de la firma

Debian firma el fichero de sumas con su clave GPG. Con keyring.debian.org el comando se quedaba pensando y no hacía nada, así que bajé la clave del servidor de Ubuntu por HTTPS:

```bash
gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys DF9B9C49EAA9298432589D76DA87E80D6294BE9B
gpg --verify SHA256SUMS.sign SHA256SUMS
```

![](img/10.png)

Sale **"Firma correcta"** de la Debian CD signing key, así que el fichero de sumas es de Debian y no se ha modificado. El aviso de que la clave no está certificada es normal, porque yo no la he firmado.

### 3.4 Simulación de ataque

```bash
ISO=debian-13.7.0-amd64-netinst.iso
cp $ISO copia.iso
printf 'X' | dd of=copia.iso bs=1 seek=1000 conv=notrunc
ls -l $ISO copia.iso
cmp $ISO copia.iso
grep "$ISO" SHA256SUMS | sed "s/$ISO/copia.iso/" > copia.sha256
sha256sum -c copia.sha256
sha256sum $ISO copia.iso
```

![](img/26.png)

![](img/11.png)

Los dos ficheros tienen exactamente el mismo tamaño y cmp dice que solo se diferencian en el byte 1001, pero al verificar sale **"La suma no coincide"**. El hash de la original (`a7ef94ac...`) es el que aparece en SHA256SUMS, mientras que el de la copia (`8c94a18e...`) no tiene nada que ver, y todo por un byte de casi 800 millones.

Mirando el tamaño o probando la ISO no se notaría nada, pero el hash lo detecta. Y si el atacante cambiara también el SHA256SUMS, fallaría la firma, porque no tiene la clave privada de Debian.

### Preguntas

**a) ¿Por qué no basta con comprobar el hash si lo has descargado del mismo servidor que el fichero?**

Porque si alguien controla ese servidor puede cambiar la ISO y el fichero de sumas a la vez, poniendo el hash de su versión manipulada. La comprobación saldría bien y no te enterarías. Por eso hace falta la firma: el atacante puede cambiar ficheros, pero no puede firmar sin la clave del proyecto.

**b) Diferencia entre integridad y autenticidad. ¿Qué garantiza cada paso?**

La integridad es que el fichero no se ha modificado y la autenticidad es que viene de quien dice venir.

- El `sha256sum -c` comprueba la **integridad** de la ISO, pero no dice quién hizo el fichero de sumas.
- La firma GPG comprueba la **autenticidad** del SHA256SUMS: lo ha firmado Debian y nadie lo ha tocado.
- Juntando las dos cosas sé que la ISO es la original de Debian.
- La simulación del punto 4 demuestra que cualquier cambio, por pequeño que sea, se detecta.

---

## Apartado 4. Verificación de paquetes

### 4.1 Repositorio y cadena de confianza (APT)

#### 4.1.1 Ficheros InRelease

```bash
sudo apt update
ls -l /var/lib/apt/lists/*InRelease
```

![](img/12.png)

Hay un InRelease por cada repositorio: noble, noble-updates, noble-security, noble-backports y uno de MongoDB que tenía instalado. El de noble tiene fecha de abril de 2024, que es cuando salió esta versión de Ubuntu, porque ese ya no cambia.

```bash
head -n 20 /var/lib/apt/lists/es.archive.ubuntu.com_ubuntu_dists_noble_InRelease
```

![](img/13.png)

Empieza con `BEGIN PGP SIGNED MESSAGE`, o sea que **está firmado** (la firma va al final del propio fichero). Después vienen los datos de la versión (Ubuntu 24.04 noble) y las listas de hashes de los índices de paquetes.

Funciona igual que en el apartado 3, pero automático: la clave de Ubuntu firma el InRelease, el InRelease tiene los hashes de los índices, y los índices tienen el hash de cada paquete. APT lo comprueba todo cada vez que haces un update o instalas algo.

#### 4.1.2 Tamaño y SHA-256 del paquete

```bash
apt-cache show tree | grep -E '^(Package|Version|Size|SHA256):'
```

![](img/14.png)

Salen dos versiones. Me quedo con la 2.1.1-2ubuntu3.24.04.2, que es la de noble-updates y la que se instala:

- Tamaño: 47360 bytes
- SHA-256: `56edc302c11b1d35975ded0a38d52e98e82280b12a7a1c7a1b03e4772061731e`

#### 4.1.3 Descarga y comprobación

```bash
apt download tree
ls -l tree_*.deb
sha256sum tree_*.deb
```

![](img/15.png)

**Sí coincide**, tanto el tamaño 47360 como el hash. El paquete es exactamente el que aparece en el índice firmado del repositorio. Si no coincidiera, APT no lo instalaría.

### 4.2 Verificación de paquetes instalados

#### 4.2.1 Instalación

```bash
sudo apt install debsums tree
```

Me dio problemas porque la maquina virtual tenía dependencias rotas: el paquete gpgv estaba mal instalado y no dejaba instalar nada. Lo arreglé descargándolo e instalándolo a mano:

```bash
cd /tmp
apt download gpgv
sudo dpkg -i gpgv_*.deb
sudo dpkg --configure -a
sudo apt --fix-broken install
sudo apt install debsums
```


#### 4.2.2 Verificación inicial

```bash
debsums tree
```

![](img/27.png)

**Todos los ficheros salen OK**: el binario, el manual y la documentación.

#### 4.2.3 Modificación del binario

```bash
cp /usr/bin/tree ~/tree.bak
printf 'X' | sudo tee -a /usr/bin/tree > /dev/null
ls -l /usr/bin/tree
```

![](img/16.png)

El binario pasa de 85400 a 85401 bytes, porque se le ha añadido un byte al final.

```bash
debsums tree
```

![](img/17.png)

```bash
dpkg --verify tree
```

![](img/18.png)

**debsums marca /usr/bin/tree como FAILED** y **dpkg --verify saca `??5??????`**. Cada posición es una comprobación: el 5 significa que el hash no coincide, y los `?` son comprobaciones que dpkg no hace.

Lo que pasa es que cuando se instala un paquete, dpkg guarda el hash de cada fichero en `/var/lib/dpkg/info/tree.md5sums`. Las dos herramientas vuelven a calcular el hash y lo comparan con ese. El programa seguía funcionando igual, así que sin estas comprobaciones no te darías cuenta del cambio.

#### 4.2.4 Restauración

```bash
sudo apt install --reinstall tree
ls -l /usr/bin/tree
debsums tree
```

![](img/19.png)

Vuelve a tener 85400 bytes y **todo sale OK otra vez**. Preferí reinstalar en vez de usar la copia porque así el fichero viene de un paquete verificado por APT.

#### 4.2.5 Ficheros modificados en el sistema

```bash
sudo debsums -c
sudo debsums -ca
```

![](img/20.png)

Solo me sale **un fichero modificado**: `/lib/systemd/system/cloud-init.service`. No es de configuración, es un servicio de systemd. Creo que es porque el sistema tenía muchas actualizaciones pendientes y paquetes a medio instalar. Uso también `-a` porque si no debsums no revisa los ficheros de configuración.


### 4.3 Preguntas

**a) ¿Por qué usar `[trusted=yes]` en un repositorio es una mala práctica?**

Porque APT deja de comprobar la firma de ese repositorio. Si alguien lo manipula o intercepta la conexión, puede meter paquetes con sus propios hashes y se instalarían sin ningún aviso, y encima como root. Lo correcto es descargar la clave del repositorio, comprobar su huella y usar `signed-by` en la línea del repositorio.

**b) ¿Qué limitación tiene debsums frente a un atacante que ya tiene acceso root?**

Que los hashes con los que compara están guardados en el propio sistema y no están firmados. Un atacante con root puede cambiar un fichero y también su hash, y debsums diría que todo está bien. También podría cambiar el propio debsums. Además usa MD5 y no detecta ficheros nuevos que no sean de ningún paquete. Para eso habría que comprobar desde fuera del sistema

---

## Apartado 5. Hashes de contraseñas en Linux

> Ubuntu 24.04 usa yescrypt por defecto (`$y$`), así que le indiqué SHA-512 a chpasswd para que saliera `$6$` como pide la práctica. La contraseña va entre comillas simples porque con dobles bash da error por el `!`.

### 5.1 Creación del usuario

```bash
sudo apt install whois
sudo useradd -m alumno_hash
echo 'alumno_hash:Hash2026!' | sudo chpasswd -c SHA512
sudo grep '^alumno_hash:' /etc/shadow
```

El paquete whois es el que trae mkpasswd, que lo uso más adelante. La captura está en el siguiente punto.

### 5.2 Partes del hash

```bash
sudo grep '^alumno_hash:' /etc/shadow | cut -d: -f2 | tr '$' '\n'
```

![](img/21.png)

- **6** → el algoritmo, en este caso SHA-512.
- **ZK1umizSXFprkQvm** → la sal, una cadena aleatoria que se genera al poner la contraseña. Se guarda en claro porque hace falta para comprobar la contraseña cuando inicias sesión.
- **0jufW3oAL2XiZ...** → el hash, que se calcula con la sal y la contraseña juntas.

El resto de campos de la línea son el día del último cambio de contraseña, los días mínimos y máximos para cambiarla y los días de aviso.

### 5.3 Dos hashes de la misma contraseña

```bash
mkpasswd -m sha-512 'Hash2026!'
openssl passwd -6 'Hash2026!'
mkpasswd -m sha-512 'Hash2026!'
```

![](img/22.png)

**Salen tres hashes distintos** de la misma contraseña. Es porque cada vez se genera una sal aleatoria diferente, que se ve en la parte entre el segundo y el tercer `$`. Como el hash se calcula con la sal y la contraseña, si cambia la sal cambia todo el resultado.

### 5.4 Hash con la misma sal

```bash
SAL=$(sudo grep '^alumno_hash:' /etc/shadow | cut -d: -f2 | cut -d'$' -f3)
echo "Sal: $SAL"
GUARDADO=$(sudo grep '^alumno_hash:' /etc/shadow | cut -d: -f2)
CALCULADO=$(mkpasswd -m sha-512 -S "$SAL" 'Hash2026!')
echo "Guardado:  $GUARDADO"
echo "Calculado: $CALCULADO"
[ "$GUARDADO" = "$CALCULADO" ] && echo "SON IDÉNTICOS" || echo "SON DISTINTOS"
```

![](img/23.png)

Con la misma sal **sale exactamente el mismo hash** que el guardado. La primera vez no me salía porque la variable SAL estaba vacía y mkpasswd generaba otra sal aleatoria.

Esto es lo que hace el sistema cuando inicias sesión: coge la sal de /etc/shadow, calcula el hash de lo que escribes y lo compara con el guardado. Así nunca necesita guardar la contraseña.

### 5.5 Segundo usuario con la misma contraseña

```bash
sudo useradd -m alumno_hash2
echo 'alumno_hash2:Hash2026!' | sudo chpasswd -c SHA512
sudo grep -E '^alumno_hash2?:' /etc/shadow
```

![](img/24.png)

Aunque los dos tienen la misma contraseña, **la sal y el hash son totalmente distintos**, porque a cada usuario se le genera su propia sal. Gracias a esto, alguien que consiga el /etc/shadow no puede saber qué usuarios comparten contraseña, y si saca la de uno no se entera de la del otro. Sin sal, las dos líneas tendrían el mismo hash.

### 5.6 Eliminación de los usuarios

```bash
sudo userdel -r alumno_hash
sudo userdel -r alumno_hash2
sudo grep -E '^alumno_hash2?:' /etc/shadow || echo "Usuarios eliminados"
```

![](img/25.png)

Los usuarios se han borrado. El aviso del mail spool sale porque no tenían buzón de correo, no es un error.

### Preguntas

**a) ¿Por qué se usan algoritmos como yescrypt o bcrypt en lugar de SHA-256 para contraseñas?**

Porque SHA-256 está pensado para ser rápido, y con una tarjeta gráfica se pueden probar miles de millones de contraseñas por segundo. yescrypt y bcrypt son lentos a propósito y se puede ajustar cuánto tardan, y yescrypt además necesita bastante memoria, lo que hace mucho más difícil atacar con GPU. Al usuario que inicia sesión no le afecta tardar unos milisegundos, pero a un atacante que quiere probar millones de contraseñas sí.

**b) ¿Qué es una rainbow table y cómo lo neutraliza la sal?**

Es una tabla con los hashes ya calculados de muchísimas contraseñas, para que en vez de calcular hashes durante el ataque solo haya que buscar el hash robado. La sal la neutraliza porque el hash depende también de la sal: una tabla hecha sin sal no sirve, y habría que hacer una tabla para cada sal posible, cosa imposible en la práctica. Así el atacante tiene que atacar cada hash por separado.

---

## Apartado 6. Reflexión final y caso práctico

Que el MD5 coincida solo quiere decir que el fichero que te has bajado es el mismo del que el foro sacó el hash, o sea, que la descarga no se ha corrompido. Pero no dice nada de quién ha hecho el programa ni de si es seguro. Si alguien ha manipulado el foro o el enlace, puede cambiar el instalador y el MD5 a la vez y la comprobación saldría bien. Además un foro no es una fuente oficial.

Encima MD5 está roto: se pueden generar colisiones fácilmente, así que alguien podría hacer un instalador malicioso con el mismo hash que uno legítimo.

Yo lo descargaría de la web oficial del programa o, mejor, del repositorio de la distribución. Comprobaría el SHA-256 y sobre todo la firma GPG con la clave del proyecto, comparando la huella con la de su web. Antes de ponerlo en producción lo probaría en una máquina de pruebas.
