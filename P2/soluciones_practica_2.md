# Estudio Experimental Práctica 2 - Soluciones

**Entorno de referencia:** Debian 13 (Trixie)

**Asignatura:** Administración de Sistemas de Información

## Primera parte: Uso de redirecciones

### 3. Ejecución de `echo "Hola" > fich1`

* **¿Se imprime algo por pantalla?:** **No.** La salida estándar (`stdout`, descriptor 1) se ha redirigido al fichero `fich1`, por lo que no aparece nada en el terminal.

* **¿Se ha creado algún fichero?:** **Sí**, se crea el fichero `fich1` en el directorio actual.

* **Comprobación (`cat fich1`):** Contiene exactamente la línea `Hola`.

### 4. Redirección con sobrescritura (`>`) frente a añadido (`>>`)

* **Tras ejecutar `echo "Adios" > fich1`:** El operador `>` trunca (vacía) el fichero antes de escribir. Al ejecutar `cat fich1`, el fichero contendrá únicamente:

  ```
  Adios
  
  ```

* **Tras ejecutar `echo "Otra cosa" >> fich1`:** El operador `>>` abre el fichero en modo *append* (añadir al final sin borrar lo existente). Al ejecutar `cat fich1`, contendrá:

  ```
  Adios
  Otra cosa
  
  ```

### 7. Ejecución de `find / -name .bashrc > /tmp/salida1.txt`

* **¿Qué se muestra por pantalla?:** Se muestran **únicamente los mensajes de error** (`stderr`, descriptor 2), como por ejemplo `find: '/root': Permission denied` o errores al intentar entrar en directorios restringidos de `/proc`, `/etc/ssl/private` o `/var/log`.

* **¿Qué contiene `/tmp/salida1.txt`?:** Contiene exclusivamente la **salida estándar (`stdout`)**, es decir, las rutas de los ficheros `.bashrc` encontrados en los directorios donde el usuario tiene permiso de lectura (por ejemplo `/home/<uvus>/.bashrc`).

### 8. Ejecución de `find / -name .bashrc 2> /tmp/salida2.txt`

* **¿Qué se muestra por pantalla?:** Se muestra **únicamente la salida estándar (`stdout`)**, es decir, las rutas donde se ha encontrado el fichero `.bashrc`.

* **¿Qué contiene `/tmp/salida2.txt`?:** Contiene exclusivamente los **mensajes de error (`stderr`)** generados por `find` al intentar acceder a directorios sin permisos.

### 9. Combinación de ambas redirecciones en una misma orden

```
find / -name .bashrc > /tmp/salida1.txt 2> /tmp/salida2.txt

```

*(O si se desea enviar ambos flujos a un mismo fichero de forma estándar POSIX: `find / -name .bashrc > /tmp/todo.txt 2>&1`).*

### 10. Ejecución de `find / -name .bashrc &> /tmp/salida3.txt`

* **¿Qué se muestra por pantalla?:** **Nada.** Tanto la salida estándar como la salida de errores son capturadas y enviadas al fichero.

* **¿Qué contiene `/tmp/salida3.txt`?:** Contiene **ambas salidas mezcladas** (tanto los resultados encontrados por `stdout` como los mensajes de `Permission denied` por `stderr`).

* **Significado del carácter `&`:** En `bash`, la sintaxis `&>` (equivalente a `> fichero 2>&1`) indica a la shell que debe redirigir **simultáneamente los dos descriptores de salida** (`1` - `stdout` y `2` - `stderr`) hacia el mismo fichero destino.

## Segunda parte: Complicando un poco el tema. Órdenes avanzadas

### 11. Convertir `/etc/passwd` a mayúsculas en `Convertido.txt`

```
tr 'a-z' 'A-Z' < /etc/passwd > Convertido.txt

```

*(O bien: `cat /etc/passwd | tr '[:lower:]' '[:upper:]' > Convertido.txt`).*

### 12. Crear `vacio.txt` y buscar ficheros modificados hace menos de 1 minuto

```
touch vacio.txt
find . -mmin -1

```

* **Justificación:** La condición `-mmin -1` selecciona ficheros cuya última modificación (`mtime`) ocurrió hace **menos de 1 minuto** (`< 1`). Al repetir la orden transcurridos 60 segundos desde el `touch`, `vacio.txt` dejará de aparecer en el listado.

### 13. Buscar ficheros accedidos hace más de 1 minuto

```
find . -amin +1

```

* **Justificación:** La condición `-amin +1` selecciona ficheros cuyo último acceso (`atime`) se produjo hace **más de 1 minuto** (`> 1`).

### 14. Buscar ficheros de tipo `pipe` en todo el sistema, formatear salida, ocultar errores y guardar en `/tmp/Paso33.txt`

```
find / -type p -exec echo "El fichero {} es del tipo pipe" \; 2> /dev/null | tee /tmp/Paso33.txt

```

*(Alternativa usando `sed` en lugar de `-exec`: `find / -type p 2> /dev/null | sed 's/.*/El fichero & es del tipo pipe/' | tee /tmp/Paso33.txt`).*

* **Justificación:**

  * `-type p`: Filtra únicamente ficheros de tipo tubería con nombre (*FIFO / named pipe*).

  * `-exec echo "El fichero {} es del tipo pipe" \;`: Imprime el mensaje exacto sustituyendo `{}` por cada ruta encontrada.

  * `2> /dev/null`: Descarta todos los errores de permiso denegado para que no aparezca ningún otro mensaje en pantalla.

  * `| tee /tmp/Paso33.txt`: Muestra el resultado por pantalla y simultáneamente lo guarda en `/tmp/Paso33.txt`.

* **Último fichero que suele aparecer en Debian 13:** Típicamente una tubería interna de `systemd` o `initctl` bajo `/run/` (por ejemplo, `/run/systemd/inhibit/...` o `/run/initctl` si existe).

### 15. Contar líneas de `/etc/passwd` que contienen la palabra `nologin`

```
grep -c "nologin" /etc/passwd

```

*(O bien: `grep "nologin" /etc/passwd | wc -l`).*

* **Justificación:** `grep -c` cuenta directamente el número de líneas que coinciden con el patrón `nologin` (en una instalación base de Debian 13 suelen ser alrededor de **15 a 18** cuentas del sistema).

### 16. Contar ocurrencias del último campo de `/etc/passwd` (separador `:`)

```
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -nr

```

* **Justificación:**

  * `cut -d: -f7 /etc/passwd`: Extrae el 7º campo (la shell de inicio de sesión) delimitado por `:`.

  * `sort`: Ordena las líneas alfabéticamente (requisito indispensable para que `uniq` agrupe todas las repeticiones contiguas).

  * `uniq -c`: Cuenta las ocurrencias de cada shell única.

  * `sort -nr`: Ordena el conteo numéricamente de mayor a menor.

* **Valor más repetido en Debian 13:** **`/usr/sbin/nologin`** (suele aparecer unas **15-18 veces**, correspondiente a los usuarios de servicios/demonios del sistema que no deben tener shell interactiva).

### 17. Sustituir usuario por `practica` y pasar vocales a mayúsculas en `~/Parte35.txt`

Suponiendo que el usuario actual está en la variable `$USER` (o escribiendo su nombre explícitamente):

```
sed "s/^$USER:/practica:/" /etc/passwd | tr 'aeiou' 'AEIOU' > ~/Parte35.txt

```

*(Nota: Si el directorio home en `/etc/passwd` también incluye el nombre de usuario y se desea reemplazar todas sus apariciones en la línea, se añadiría el modificador global `g`: `sed "s/$USER/practica/g" /etc/passwd | tr 'aeiou' 'AEIOU' > ~/Parte35.txt`).*

### 18. Empaquetar el directorio de usuario con `tar` y mostrarlo con `cat`

* **Comando para crear el archivo tar:**

  ```
  tar -cvf /tmp/copia.tar ~
  
  ```

  *(O situados en `~`: `tar -cvf /tmp/copia.tar .`).*

* **Qué se observa al ejecutar `cat /tmp/copia.tar`:** Se observa una mezcla del contenido de texto plano de los ficheros empaquetados junto con **caracteres extraños/no imprimibles y bloques de ceros binarios** correspondientes a las cabeceras de metadatos de formato `tar` (nombre, permisos, propietario, tamaño, checksum de cada fichero), pudiendo incluso desconfigurar temporalmente los caracteres del terminal si contiene ficheros binarios.

### 19. Desempaquetar `/tmp/copia.tar` en `/tmp`

```
tar -xvf /tmp/copia.tar -C /tmp

```

*(O bien: `cd /tmp && tar -xvf /tmp/copia.tar`).*

## Tercera parte: Shell scripts

### 20. Script `/tmp/saludo.sh` usando `$LOGNAME`

* **Creación y permisos:**

  ```
  cat << 'EOF' > /tmp/saludo.sh
  #!/bin/bash
  echo "Hola, $LOGNAME"
  EOF
  chmod +x /tmp/saludo.sh
  /tmp/saludo.sh
  
  ```

* **Contenido del fichero creado (`/tmp/saludo.sh`):**

  ```
  #!/bin/bash
  echo "Hola, $LOGNAME"
  
  ```

### 21. Hacer que el mensaje se muestre siempre que inicie sesión el usuario `normal`

* **Pasos necesarios:**

  1. Como superusuario (`root` o `sudo`), copiar el script a una ruta permanente del sistema (ya que `/tmp` se borra al reiniciar), por ejemplo `/usr/local/bin/saludo.sh`, asegurándose de que tenga permisos `755` (`chmod 755 /usr/local/bin/saludo.sh`).

  2. Editar el fichero de inicio de sesión del usuario `normal` (`/home/normal/.profile`, o bien `/etc/profile` si se quiere para todos los usuarios del sistema) y añadir al final la invocación al script:

     ```
     /usr/local/bin/saludo.sh
     
     ```

  * **Justificación:** Cuando el usuario `normal` inicia sesión (*login shell*), `bash` ejecuta automáticamente `~/.profile` (y `/etc/profile`), mostrando el saludo en pantalla.

### 22. Salida de `ls` y `echo $?`

* **`$?` muestra:** **`0`**.

* **Significado:** La variable especial `$?` almacena el código de retorno (*exit status*) del último comando ejecutado. En sistemas UNIX/Linux, el valor **`0`** indica que el comando `ls` **finalizó correctamente sin ningún error**.

### 23. Salida de `ls este_fichero_seguro_que_no_existe` y `echo $?`

* **`$?` muestra:** **`2`** (un número entero distinto de `0`).

* **Significado:** Un código de salida **distinto de `0`** indica que el comando **terminó con un error** (en GNU `ls`, el código `2` corresponde a un error grave en línea de comandos, como intentar listar un fichero inexistente).

### 24. Ejecución de `bash -x /tmp/saludo.sh`

* **¿Qué ocurre?:** Se activa el modo de **depuración / traza (*xtrace*)**. La shell imprime por la salida de errores (`stderr`) cada comando **después de expandir las variables y comodines** (precedido por el símbolo `+`) justo antes de ejecutarlo, seguido de la salida normal del comando:

  ```
  + echo 'Hola, <uvus>'
  Hola, <uvus>
  
  ```

### 25. Script que imprime el número de parámetros o un mensaje si no hay ninguno

* **Contenido del fichero (`cuenta_params.sh`):**

  ```
  #!/bin/bash
  
  if [ $# -eq 0 ]; then
      echo "No se han puesto parámetros"
  else
      echo "Se han pasado $# parámetros"
  fi
  
  ```

### 26. Análisis del script con `shift` y `while [ X$1 != X"" ]`

* **¿Para qué sirve `shift`?:** Desplaza todos los parámetros posicionales una posición hacia la izquierda: el valor de `$2` pasa a `$1`, `$3` pasa a `$2`, y así sucesivamente, descartando el antiguo `$1` y decrementando en 1 el valor de `$#`. Permite recorrer todos los argumentos en un bucle leyendo siempre `$1`.

* **¿Qué hace la `X` en `while [ X$1 != X"" ]`?:** Es una técnica defensiva clásica de programación en shell para evitar errores de sintaxis cuando `$1` está vacío (al acabarse los parámetros) o si `$1` comienza por un guion (por ejemplo `-n` o `-f`), lo que confundiría al comando `[` (`test`) haciéndole creer que es un operador en lugar de una cadena. Al anteponer una letra (`X`), cuando `$1` está vacío la comparación se evalúa de forma segura como `[ X != X ]` (falso) sin producir un error de sintaxis. *(En `bash` moderno también se resuelve entrecomillando: `[ -n "$1" ]`).*

* **¿Qué pasa con `$#` en cada iteración?:** Su valor **va disminuyendo de 1 en 1** en cada ejecución de `shift` (desde su valor inicial hasta llegar a `0`, momento en el que `$1` queda vacío y termina el bucle `while`).

### 27. Script `cambia` (`-M` para mayúsculas, `-m` para minúsculas)

* **Contenido del fichero (`cambia`):**

  ```
  #!/bin/bash
  
  if [ $# -ne 1 ]; then
      echo "Error: Debe indicar exactamente una opción." >&2
      echo "Uso: $0 [-M | -m]" >&2
      echo "  -M : Convierte la entrada estándar a MAYÚSCULAS" >&2
      echo "  -m : Convierte la entrada estándar a minúsculas" >&2
      exit 1
  fi
  
  case "$1" in
      -M)
          tr '[:lower:]' '[:upper:]'
          ;;
      -m)
          tr '[:upper:]' '[:lower:]'
          ;;
      *)
          echo "Error: Opción '$1' no válida." >&2
          echo "Uso: $0 [-M | -m]" >&2
          exit 2
          ;;
  esac
  
  ```

  *(Nota: Usar las clases POSIX `[:lower:]` y `[:upper:]` en `tr` garantiza que en Debian 13 también se conviertan correctamente vocales acentuadas y la `ñ`/`Ñ` según el locale).*

### 28. ¿Funciona el script `cambia` con tuberías? Prueba

* **Respuesta:** **Sí, funciona perfectamente.** Al no especificar ningún fichero de entrada al comando `tr` dentro del script, `tr` hereda directamente el descriptor `0` (`stdin`) del propio script `cambia`, leyendo todo lo que llegue a través de la tubería.

* **Prueba de funcionamiento:**

  ```
  echo "Hola Mundo desde Debian 13" | ./cambia -M
  
  ```

  **Salida obtenida:**

  ```
  HOLA MUNDO DESDE DEBIAN 13
  
  ```

### 29. Script de búsqueda de cadena en fichero usando `grep` y `$?`

* **Contenido del fichero (`busca_cadena.sh`):**

  ```
  #!/bin/bash
  
  if [ $# -ne 2 ]; then
      echo "Error: Número de parámetros incorrecto." >&2
      echo "Uso: $0 <cadena> <fichero>" >&2
      exit 1
  fi
  
  CADENA="$1"
  FICHERO="$2"
  
  if [ ! -f "$FICHERO" ]; then
      echo "Error: El fichero '$FICHERO' no existe." >&2
      exit 2
  fi
  
  grep -q -- "$CADENA" "$FICHERO" 2> /dev/null
  
  if [ $? -eq 0 ]; then
      echo "La cadena $CADENA existe en el fichero $FICHERO"
  else
      echo "La cadena $CADENA no existe en el fichero $FICHERO"
  fi
  
  ```

* **Justificación:**

  * Se valida que se reciban exactamente 2 parámetros (`$# -ne 2`), mostrando la ayuda en caso contrario.

  * Se utiliza `grep -q` (*quiet/silent*) y `2> /dev/null` para que `grep` no imprima ninguna línea coincidente ni mensajes de error en la salida, limitándose a devolver su código de estado en `$?` (`0` si encontró la cadena, `1` si no la encontró).

  * El doble guion `--` evita que `grep` interprete `$CADENA` como una opción si esta empezara por `-`.