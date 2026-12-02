# Estudio Experimental Práctica 1 - Soluciones

**Entorno de referencia:** Debian 13 (Trixie)

**Asignatura:** Administración de Sistemas de Información

## Primera parte: Instalación del SO en una máquina virtual

### 1. - 2. Configuración inicial de la máquina virtual e instalación

* **Nombre de la máquina virtual:** `<uvus>-desktop` (ej. `alumno-desktop`).

* **Parámetros del instalador de Debian 13 (modo texto):**

  * **Idioma de instalación:** English.

  * **Ubicación (Location):** Spain (Other $\rightarrow$ Europe $\rightarrow$ Spain).

  * **Locale:** United States (`en_US.UTF-8`).

  * **Mapa de teclado (Keymap):** Spanish.

  * **Hostname:** `<uvus>-desktop`.

  * **Usuario no privilegiado:** `<uvus>` (con su correspondiente contraseña, además de la de `root`).

  * **Zona horaria (Timezone):** Madrid (Europe/Madrid).

### 3. Particionado guiado por defecto (sin LVM, todo en una partición)

Al elegir *Guided - use entire disk* y seleccionar el esquema *All files in one partition* en Debian 13, el instalador sugiere crear únicamente **dos particiones** sobre el disco virtual (`/dev/sda`):

1. **Partición primaria 1 (`/dev/sda1`):**

   * **Tipo de sistema de ficheros:** `ext4` (montada en la raíz `/`, marcada como arrancable *bootable*).

   * **Tamaño:** Ocupa casi la totalidad del disco virtual disponible (todo el espacio excepto el reservado para memoria de intercambio). Por ejemplo, en un disco virtual de $20\text{ GB}$, ocupará aproximadamente $19\text{ GB}$ (el tamaño total menos la partición swap).

2. **Partición lógica/primaria 2 (`/dev/sda5` en tabla MBR o `/dev/sda2` en GPT):**

   * **Tipo:** `swap` (área de intercambio).

   * **Tamaño:** Aproximadamente $1\text{ GB}$ (Debian 13 calcula dinámicamente el tamaño de swap en función de la memoria RAM asignada a la máquina virtual y del tamaño del disco, típicamente en torno a $1\text{ GiB}$ o equivalente a la RAM en máquinas pequeñas).

### 4. - 5. Confirmación del particionado

* Se selecciona *Finish partitioning and write changes to disk* y se confirma con *Yes* para escribir la tabla de particiones y formatear los sistemas de ficheros.

### 6. Réplicas (mirrors) de Debian en España

* Se selecciona **Spain** y el servidor **`ftp.cica.es`**.

* **Otras 3 opciones disponibles dentro de España en el instalador de Debian:**

  1. `deb.debian.org` (redirige automáticamente al servidor espejo más cercano/rápido).

  2. `ftp.es.debian.org`

  3. `debian.rediris.es` (o `ftp.caliu.cat` / `ftp.udc.es`).

### 7. Encuesta de uso de paquetes (*popularity-contest*)

* Seleccionar **`No`** en *Participate in the package usage survey?*.

### 8. - 9. Selección de paquetes (*Software selection / tasksel*)

* **Paquetes señalados por defecto en Debian 13:**

  * `Debian desktop environment` (entorno de escritorio por defecto)

  * `... GNOME` (interfaz gráfica GNOME)

  * `standard system utilities` (herramientas básicas del sistema)

* **Configuración solicitada:** Se desmarcan todos los entornos gráficos pulsando la barra espaciadora y se deja seleccionada **únicamente** la última opción: **`standard system utilities`**.

### 10. Instalación del gestor de arranque GRUB

* Confirmar la instalación del cargador de arranque GRUB en el registro principal de arranque (*Master Boot Record* / dispositivo principal): **`/dev/sda`**.

## Segunda parte: La consola, entrando en el sistema

### 11. - 12. Arranque e inicio de sesión en modo texto

* Al arrancar sin entorno gráfico aparece el mensaje de login en consola (`<uvus>-desktop login:`).

* Tras introducir usuario y contraseña, el **prompt del sistema** muestra:

  ```
  <uvus>@<uvus>-desktop:~$ 
  
  ```

  * **Significado:** `<uvus>` es el nombre del usuario actual, `<uvus>-desktop` es el nombre de la máquina (*hostname*), `~` indica que el directorio actual de trabajo es el directorio personal (`$HOME`, es decir, `/home/<uvus>`), y el símbolo **`$`** indica que se trata de un **usuario normal** sin privilegios (si fuese `root`, terminaría en `#`).

### 13. Comprobar usuarios conectados en `tty1`

* **Comandos válidos vistos en clase:** `w`, `who` o `users`.

* **Salida típica de `w` o `who`:**

  ```
  <uvus>   tty1         2026-12-02 10:05
  
  ```

* **Información que aparece:** Se muestra **1 único usuario** conectado, indicando su nombre de usuario (`<uvus>`), el terminal asociado (`tty1`), la fecha y hora de inicio de sesión, y (en el caso de `w`) el tiempo de inactividad (*IDLE*), uso de CPU y el comando que está ejecutando actualmente (`w`).

### 14. Cambio a `tty2` (`Alt+F2`) e inicio de segunda sesión

* Al pulsar `Alt+F2` (o `Ctrl+Alt+F2`), iniciar sesión con el mismo usuario y ejecutar `w` o `who`:

  ```
  <uvus>   tty1         2026-12-02 10:05
  <uvus>   tty2         2026-12-02 10:07
  
  ```

* **Diferencias observadas:** Ahora aparecen **dos sesiones simultáneas** del mismo usuario, diferenciadas por la columna **`TTY`** (`tty1` y `tty2`) y por la hora de inicio de sesión de cada una.

### 15. Número de terminales virtuales disponibles

* Probando las combinaciones `Alt+F1`, `Alt+F2`, ..., `Alt+F6`, Debian 13 ofrece por defecto **6 terminales virtuales en modo texto (`tty1` a `tty6`)** gestionados dinámicamente por `systemd-logind` / `getty`. *(Nota: `Alt+F7` en adelante quedan libres o reservados para sesiones gráficas X11/Wayland si se instalaran).*

## Tercera parte: Funcionamiento básico. Órdenes básicas

### 16. Salida del comando `pwd`

* Al teclear `pwd` (*Print Working Directory*), muestra la **ruta absoluta** del directorio actual de trabajo:

  ```
  /home/<uvus>
  
  ```

### 21. Crear el directorio `Lab1/Fase1` mediante una sola orden

```
mkdir -p Lab1/Fase1

```

* **Justificación:** La opción `-p` (*parents*) crea tanto el directorio padre (`Lab1`) como el subdirectorio (`Fase1`) en una sola instrucción sin dar error porque `Lab1` no existiera previamente.

### 22. Situarse en `Lab1/Fase1` y copiar ficheros de `/etc` que empiecen por `h` sin cambiar de directorio

```
cd Lab1/Fase1
cp /etc/h* .

```

* **Justificación:** Con `cd Lab1/Fase1` entramos al directorio (ruta relativa). Luego `cp /etc/h* .` copia todos los ficheros cuyo nombre comience por `h` en `/etc` hacia el directorio actual (`.`). *(Nota: Si en `/etc` hubiera algún subdirectorio que empezase por `h`, `cp` sin `-r` mostraría un aviso omitiendo el directorio, copiando todos los ficheros regulares).*

### 23. Situarse en el directorio raíz (`/`) usando `cd` sin escribir `cd /`

* **Alternativas usando rutas relativas desde `/home/<uvus>/Lab1/Fase1`:**

  ```
  cd ../../../..
  
  ```

  *(Desde `Fase1`* $\rightarrow$ *`..` sube a `Lab1`, `../..` sube a `<uvus>`, `../../..` sube a `/home`, y `../../../..` llega a `/`).*

* **Alternativa universal desde cualquier ubicación (abusando de `..`):**

  ```
  cd ../../../../../../../..
  
  ```

  *(En sistemas UNIX/Linux, el directorio padre `..` de la raíz `/` apunta a la propia raíz `/`, por lo que encadenar múltiples `..` siempre termina situándonos en `/`).*

### 24. ¿Hay algún fichero en `/`? ¿Cómo descubrirlo?

* **Cómo descubrirlo:** Ejecutando en `/` el comando:

  ```
  ls -la /
  
  ```

  (o `ls -l /`).

* **Qué se observa:** En una instalación estándar de Debian 13, prácticamente todas las entradas en `/` son **directorios** (primer carácter `d` en los permisos: `bin`, `boot`, `dev`, `etc`, `home`, `lib`, `media`, `mnt`, `opt`, `proc`, `root`, `run`, `sbin`, `srv`, `sys`, `tmp`, `usr`, `var`) o **enlaces simbólicos** (primer carácter `l`: en Debian 13, debido a *usrmerge*, `bin -> usr/bin`, `lib -> usr/lib`, `lib64 -> usr/lib64`, `sbin -> usr/sbin`). **No suele haber ficheros regulares** (primer carácter `-`) directamente en `/`, salvo que el administrador haya creado alguno manualmente (como un `/swapfile` en instalaciones personalizadas).

### 25. - 26. Ir a `/etc/init.d` y copiar su contenido en `~/Lab1/Fase2` sin usar `cd`

```
cd /etc/init.d
cp -r . ~/Lab1/Fase2

```

*(O bien: `mkdir -p ~/Lab1/Fase2 && cp * ~/Lab1/Fase2/` —si `Fase2` no existía aún, `cp -r . ~/Lab1/Fase2` crea directamente el directorio `Fase2` dentro de `~/Lab1` y copia todo el contenido de `/etc/init.d` en él).*

### 27. Teclear `cd` sin argumentos

```
cd

```

* **Directorio actual tras ejecutarlo:** **`/home/<uvus>`** (el directorio `$HOME` del usuario). Cuando `cd` se invoca sin parámetros, siempre lleva al directorio personal del usuario actual.

### 28. Uso de `du` (`-k`, `-s`) y espacio ocupado por el directorio de usuario

* **Significado de las opciones (según `man du`):**

  * **`-k`**: Muestra los tamaños en bloques de $1024\text{ bytes}$ **(**$1\text{ KiB}$**)** (equivalente a `--block-size=1K`).

  * **`-s`** (*summarize*): Muestra **únicamente el total resumido** para cada argumento pasado, sin desglosar subdirectorio por subdirectorio.

* **Comando para conocer el espacio total ocupado por todos los ficheros de su directorio de usuario:**

  ```
  du -sk ~
  
  ```

  *(O `du -sh ~` si se prefiere en formato legible con unidades KB/MB, o `du -sk /home/<uvus>`).*

## Cuarta parte: Complicando un poco el tema. Uso de caracteres especiales de la shell

### 30. Explicación de las salidas de `ls -d /b*`, `ls -d /b?`, `ls -d /b??`, `ls -d /b???`

La opción `-d` hace que `ls` liste el propio nombre de los directorios coincidentes en lugar de mostrar su contenido. La shell expande los comodines antes de ejecutar `ls`:

1. **`ls -d /b*`**: El comodín `*` sustituye a **cero o más caracteres cualesquiera**. Por tanto, lista todas las entradas en `/` que empiecen por `b` sin importar su longitud:

   ```
   /bin  /boot
   
   ```

2. **`ls -d /b?`**: El comodín `?` sustituye a **exactamente un único carácter**. Busca entradas en `/` que empiecen por `b` y tengan exactamente **2 caracteres** de longitud. Como no existe ninguna, `ls` recibe literalmente `/b?` y devuelve un error:

   ```
   ls: cannot access '/b?': No such file or directory
   
   ```

3. **`ls -d /b??`**: Busca entradas en `/` que empiecen por `b` y tengan exactamente **3 caracteres** (`b` + 2 caracteres). Coincide únicamente con `/bin`:

   ```
   /bin
   
   ```

4. **`ls -d /b???`**: Busca entradas en `/` que empiecen por `b` y tengan exactamente **4 caracteres** (`b` + 3 caracteres). Coincide únicamente con `/boot`:

   ```
   /boot
   
   ```

### 31. Crear un fichero vacío cuyo nombre sea el carácter asterisco (`*`)

* **Comando (usando escape `\` o comillas simples):**

  ```
  touch \*
  
  ```

  *(También válido: `touch '*'` o `touch "*"`).*

* **Comprobación:**

  ```
  ls -la \*
  
  ```

  Se comprobará que existe un fichero regular de 0 bytes cuyo nombre literal es `*`. *(Nota: Para borrarlo posteriormente, hay que tener mucho cuidado de ejecutar `rm \*` y **nunca** `rm *`, ya que `rm *` borraría todos los ficheros del directorio actual).*