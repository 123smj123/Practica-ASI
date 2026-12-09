# Estudio Experimental Práctica 6 - Windows Server 2022 (Active Directory y GPO)

**Entorno de referencia:** Windows Server 2022 y Cliente Windows 10

**Asignatura:** Administración de Sistemas de Información

## Datos de Configuración Base

* **Servidor (`uvus-dc`):**
  * Usuario local inicial: `Administrador` / Contraseña: `Win2k22`
  * IP: `192.168.1.10` | Máscara: `255.255.255.0` | Puerta de enlace: *(en blanco)* | DNS preferido: `192.168.1.10`
* **Cliente Windows 10:**
  * Usuario local inicial: `practicas` / Contraseña: `practicas`
  * IP: `192.168.1.20` | Máscara: `255.255.255.0` | Puerta de enlace: *(en blanco)* | DNS preferido: `192.168.1.10`

## Primera parte: Primeros pasos: vamos a cambiar nuestro nombre

### 5. Nombre inicial del servidor en "Todos los servidores"
* Al abrir el **Administrador del servidor** $\rightarrow$ **Todos los servidores**, aparece un único equipo con un nombre autogenerado durante la instalación de Windows (típicamente con el formato **`WIN-XXXXXXXXXXX`**, por ejemplo `WIN-7A9B2C4D1E3`).

### 6. Estado de "Windows Update" en "Servidor Local"
* En **Servidor Local**, la propiedad **Windows Update** aparece por defecto configurada como **"Descargar actualizaciones automáticamente e instalarlas manualmente"** (o **"No configurado"** / **"Manual"** según la plantilla base de Proxmox utilizada en el laboratorio, permitiendo gestionar las actualizaciones mediante `sconfig` o Configuración).

### 7. Cambio de nombre a `uvus-dc` y reinicio
* Se hace clic sobre el nombre actual del equipo junto a *Nombre de equipo*, se pulsa en **Cambiar...**, se escribe **`uvus-dc`** (donde `uvus` es el usuario virtual) y se acepta.
* **¿Es necesario reiniciar el servidor?:** **Sí, es obligatorio reiniciar** el equipo para que Windows aplique el cambio de nombre en el registro y en la red NetBIOS/DNS.

## Segunda parte: Un vistazo a otras herramientas

### 10. - 14. Instalación de roles y características
* Desde **Administrador del servidor** $\rightarrow$ **Administrar** $\rightarrow$ **Agregar roles y características**:
  1. Se selecciona el servidor `uvus-dc.`.
  2. En *Roles de servidor*, se marcan **Servicios de dominio de Active Directory** (aceptando la ventana emergente de agregar características requeridas, como las herramientas de administración de AD y la Consola de administración de directivas de grupo —GPMC—) y **Servicios de archivos y almacenamiento** $\rightarrow$ **Servicios de archivos e iSCSI** $\rightarrow$ **Servidor de archivos**.
  3. Se marca la casilla de reiniciar automáticamente si fuera necesario y se pulsa **Instalar**.

### 15. ¿Existe ahora mismo un Directorio Activo configurado?
* **No.** Al finalizar la instalación del rol *Servicios de dominio de Active Directory*, únicamente se han copiado en el sistema los binarios, servicios y herramientas administrativas necesarios, pero **todavía no se ha creado ningún bosque ni dominio**, ni el servidor actúa aún como controlador de dominio hasta que se ejecute el asistente de promoción (`Promover este servidor a controlador de dominio`).

### 16. - 17. Promoción a Controlador de Dominio
* Al pulsar en **Promover este servidor a controlador de dominio**:
  1. En *Configuración de implementación*, se selecciona la tercera opción: **Agregar un nuevo bosque** (ya que no existe ningún dominio previo en la red), y como *Nombre de dominio raíz* se escribe **`uvus.lab`**.
  2. En *Opciones del controlador de dominio*, se deja marcado **Servidor DNS** y **Catálogo global (GC)**, y se establece la contraseña del Modo de restauración de servicios de directorio (DSRM, p. ej., `Win2k22`).
  3. En *Opciones de DNS*, se ignora la advertencia de delegación DNS (normal al ser un dominio raíz nuevo).
  4. En *Opciones adicionales*, se deja el nombre de dominio NetBIOS propuesto por defecto (**`UVUS`** en mayúsculas).

### 18. Directorio del sistema donde se guardan las bases de datos de Active Directory
* En el paso *Rutas de acceso*, las rutas por defecto propuestas por Windows Server 2022 son:
  * **Carpeta de la base de datos (`ntds.dit`):** `C:\Windows\NTDS`
  * **Carpeta de archivos de registro (logs):** `C:\Windows\NTDS`
  * **Carpeta SYSVOL:** `C:\Windows\SYSVOL`

### 19. - 22. Revisión, script PowerShell e instalación
* El botón **Ver script** abre el Bloc de notas con el comando equivalente de PowerShell (`Install-ADDSForest -DomainName "uvus.lab" ...`). Tras cerrar el Bloc de notas, comprobar los requisitos previos y pulsar **Instalar**, el servidor promociona a controlador de dominio y se reinicia automáticamente.

## Tercera parte: Arrancando el sistema como parte del dominio

### 23. Cambio en la pantalla de inicio de sesión y tipo de usuario
* **¿Qué usuario aparece por defecto?:** Aparece **`UVUS\Administrador`** (o `Administrador` precedido del nombre NetBIOS del dominio `UVUS\`).
* **¿Usuario local o de dominio?:** Se inicia sesión como **usuario Administrador del dominio** (`UVUS\Administrador`). Al promover un servidor a Controlador de Dominio, la base de datos local de cuentas (SAM) queda deshabilitada para inicios de sesión interactivos y la antigua cuenta local `Administrador` pasa a ser la cuenta `Administrador` del dominio en la base de datos de Active Directory.

### 25. Estructuras en el Centro de Administración de Active Directory (ADAC)
* Al abrir **ADAC** (*Centro de Administración de Active Directory*) y pulsar en `uvus (local)`:
  * **¿De qué tipo es `Users`?:** Es de tipo **Contenedor** (`container`, icono de carpeta simple), **no** es una Unidad Organizativa. (Por defecto, las GPO no se pueden vincular directamente a contenedores como `Users` o `Computers`, solo a Unidades Organizativas, Dominios o Sitios).
  * **¿Existe alguna Unidad Organizativa (OU) ya creada por defecto?:** **Sí**, existe una Unidad Organizativa creada automáticamente llamada **`Domain Controllers`** (se distingue porque su icono de carpeta incluye un pequeño libro/esquema en su interior).

### 26. Contenido del contenedor `Users`
* **¿Contiene algún usuario llamado `Invitado`?:** **Sí**, existe la cuenta integrada **`Invitado`** (*Guest*), la cual aparece **deshabilitada** por defecto (icono con flecha hacia abajo).
* **¿Contiene algún grupo?:** **Sí**, contiene numerosos grupos integrados de seguridad y administración del dominio (como *Administradores de dominio*, *Usuarios del dominio*, *Administradores de empresa*, *Propietarios creadores de directivas de grupo*, etc.).

### 27. Grupo "Administradores de dominio": ¿es de tipo distribución?
* **No.** Es un grupo de tipo **Seguridad** (y ámbito *Global*). Los grupos de distribución solo sirven para listas de correo electrónico y no pueden usarse para asignar permisos ni derechos en Active Directory; los grupos administrativos deben ser de tipo *Seguridad*.

### 28. Grupos a los que pertenece el usuario `Administrador`
* Al abrir las propiedades de `Administrador` $\rightarrow$ sección **Miembro de**:
  * **Grupo principal (*Primary group*):** **`Usuarios del dominio`** (*Domain Users*).
  * **Otros 2 grupos a los que pertenece:** **`Administradores de dominio`** (*Domain Admins*) y **`Administradores de empresa`** (*Enterprise Admins*) *(también pertenece a `Administradores`, `Administradores de esquema` y `Propietarios creadores de directivas de grupo`)*.

### 31. Equipos en `Computers` y en `Domain Controllers`
* En **Usuarios y equipos de Active Directory** (*ADUC*):
  * **En `Computers`:** Hay **`0` ordenadores** (está vacío porque aún no se ha unido ningún equipo cliente al dominio).
  * **En `Domain Controllers`:** Hay **`1` ordenador**, cuyo nombre es **`UVUS-DC`** (el propio controlador de dominio).

### 32. - 33. Creación de la OU `Restringidos` y los usuarios `usu1` y `res1`
1. Clic derecho sobre **`uvus.lab`** $\rightarrow$ **Nuevo** $\rightarrow$ **Unidad organizativa** $\rightarrow$ Nombre: **`Restringidos`** $\rightarrow$ Aceptar.
2. Clic derecho sobre el contenedor **`Users`** $\rightarrow$ **Nuevo** $\rightarrow$ **Usuario** $\rightarrow$ Nombre de inicio de sesión: **`usu1`** $\rightarrow$ Siguiente $\rightarrow$ Establecer contraseña y **desmarcar** *"El usuario debe cambiar la contraseña en el siguiente inicio de sesión"* $\rightarrow$ Finalizar.
3. Clic derecho sobre la OU **`Restringidos`** $\rightarrow$ **Nuevo** $\rightarrow$ **Usuario** $\rightarrow$ Nombre de inicio de sesión: **`res1`** $\rightarrow$ Siguiente $\rightarrow$ Establecer contraseña y **desmarcar** *"El usuario debe cambiar la contraseña en el siguiente inicio de sesión"* $\rightarrow$ Finalizar.

## Cuarta parte: Uniendo clientes al dominio y creando GPO

### 35. Comprobación en Windows 10 antes de iniciar sesión
* **¿Es posible apagar el equipo sin iniciar sesión?:** **Sí.** En la pantalla de bloqueo / inicio de sesión de Windows 10 (esquina inferior derecha), aparece el icono de encendido/apagado con las opciones *Suspender*, *Apagar* y *Reiniciar*.

### 37. - 40. Configuración de red en Windows 10 y unión al dominio con `usu1`
* Tras configurar la IP estática `192.168.1.20` (máscara `255.255.255.0` y DNS preferido **`192.168.1.10`** —imprescindible para que el cliente pueda resolver los registros SRV del controlador de dominio `uvus.lab`—), se abre **Sistema** $\rightarrow$ **Cambiar el nombre de este equipo (avanzado)** $\rightarrow$ **Cambiar...**, se marca **Dominio**, se escribe **`uvus.lab`** y se pulsa Aceptar.
* **¿Funciona unir el ordenador al dominio usando el usuario `usu1`?:** **Sí, funciona perfectamente.** Como indica el enunciado, en Active Directory el atributo `ms-DS-MachineAccountQuota` tiene por defecto el valor `10`, lo que permite a cualquier usuario autenticado estándar del dominio (`usu1`) unir hasta 10 equipos cliente al dominio sin necesidad de ser administrador.

### 41. Comprobación en el contenedor `Computers` del servidor
* Al actualizar (`F5` o *Acción* $\rightarrow$ *Actualizar*) el contenedor **`Computers`** en *Usuarios y equipos de Active Directory* en Windows Server 2022, aparece un **nuevo objeto de tipo Equipo** correspondiente al cliente Windows 10 recién unido al dominio.

### 42. Inicio de sesión en Windows 10 con `usu1` del dominio
* Se pulsa en **Otro usuario** (esquina inferior izquierda) y se inicia sesión usando el formato **UPN** (*User Principal Name*) o NetBIOS:
  * **`usu1@uvus.lab`** (o bien **`UVUS\usu1`**) y su contraseña.

### 44. Tipo de directiva (equipo o usuario) para los apartados `a` y `b`
* **Apartado `a` (Impedir apagar el sistema desde la pantalla de inicio cuando no hay sesión iniciada):** Es una directiva de **Configuración del equipo** (*Computer Configuration*), ya que afecta al comportamiento global de la máquina física antes de que ningún usuario se autentique.
* **Apartado `b` (Impedir que los usuarios de la OU `Restringidos` apaguen el sistema desde su escritorio):** Es una directiva de **Configuración de usuario** (*User Configuration*), ya que debe aplicarse selectivamente según la identidad y ubicación en AD del usuario que inicia sesión (y no del ordenador desde el que lo haga).

### 46. Políticas de grupo definidas por defecto en el dominio
* Al abrir **Administración de directivas de grupo** (*GPMC*) y desplegar `Bosque: uvus.lab` $\rightarrow$ `Dominios` $\rightarrow$ `uvus.lab` $\rightarrow$ `Objetos de directiva de grupo`, hay definidas **`2` políticas de grupo** por defecto:
  1. **`Default Domain Policy`**
  2. **`Default Domain Controllers Policy`**

### 47. ¿A quién se aplica cada política y cómo se comprueba?
* **`Default Domain Policy`:** Se aplica a **todo el dominio (`uvus.lab`)**, lo que incluye por herencia a todos los equipos y usuarios del dominio (tanto estaciones cliente como controladores de dominio y todas las OUs hijas).
* **`Default Domain Controllers Policy`:** Se aplica **únicamente a la Unidad Organizativa `Domain Controllers`** (es decir, solo afecta a los controladores de dominio, como `UVUS-DC`).
* **¿Cómo se sabe más allá del nombre?:** Seleccionando cada GPO en GPMC y revisando la pestaña **Ámbito (*Scope*)** en el panel derecho, apartado **Vínculos (*Links*)**, donde se muestra exactamente en qué contenedor/nivel de Active Directory está vinculada cada directiva (`uvus.lab` frente a `ou=Domain Controllers,dc=uvus,dc=lab`).

### 48. Filtro de seguridad de la política por defecto
* En la pestaña **Ámbito (*Scope*)** de `Default Domain Policy`, apartado **Filtrado de seguridad (*Security Filtering*)**, aparece el grupo **`Usuarios autentificados` (*Authenticated Users*)**.
* **¿A qué usuarios/objetos se aplica?:** Se aplica a **todos los usuarios y equipos que hayan iniciado sesión autenticada en el dominio** (en Active Directory, los objetos de equipo también forman parte de *Authenticated Users* para poder descargar las directivas de equipo al arrancar).

### 49. Edición de la GPO del dominio para el apartado `a`
* **Pasos realizados:**
  1. En *Administración de directivas de grupo*, clic derecho sobre **`Default Domain Policy`** $\rightarrow$ **Editar...**
  2. Navegar a: `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Configuración de Windows` $\rightarrow$ `Configuración de seguridad` $\rightarrow$ `Directivas locales` $\rightarrow$ `Opciones de seguridad`.
  3. Hacer doble clic sobre la directiva **`Apagado: permitir apagar el sistema sin tener que iniciar sesión`**.
  4. Marcar la casilla **Definir esta configuración de directiva**, seleccionar el valor **`Deshabilitada`** y pulsar **Aceptar**.

### 51. Creación de la GPO `"GPO para Restringidos"` para el apartado `b`
* **Pasos realizados:**
  1. Clic derecho sobre la Unidad Organizativa **`Restringidos`** $\rightarrow$ **Crear un GPO en este dominio y vincularlo aquí...**
  2. Nombre: **`GPO para Restringidos`** $\rightarrow$ Aceptar.
  3. Clic derecho sobre `GPO para Restringidos` $\rightarrow$ **Editar...**
  4. Navegar a: `Configuración de usuario` $\rightarrow$ `Directivas` $\rightarrow$ `Plantillas administrativas` $\rightarrow$ `Menú Inicio y barra de tareas`.
  5. Doble clic sobre **`Quitar y evitar el acceso a los comandos Apagar, Reiniciar, Suspender e Hibernar`**.
  6. Establecer el valor en **`Habilitada`** y pulsar **Aceptar**. *(Nota: Al ser una directiva restrictiva, "Habilitada" activa la prohibición de acceso a los comandos de apagado).*

### 54. - 57. Verificación de políticas en Windows 10 tras `gpupdate /force`
* **55. ¿Puede el usuario `usu1` apagar el sistema desde su escritorio?:** **Sí.** `usu1` está en el contenedor `Users` y no pertenece a la OU `Restringidos`, por lo que no recibe la `GPO para Restringidos` y conserva el botón de apagar en el menú Inicio.
* **56. Comprobación en la pantalla de inicio tras cerrar sesión:** Al cerrar sesión de `usu1`, en la pantalla de inicio de sesión el botón de encendido/apagado muestra el mensaje **"No hay opciones de energía disponibles"**, impidiendo apagar el equipo sin iniciar sesión (funciona la directiva de equipo).
* **57. Inicio de sesión con `res1` (`res1@uvus.lab`):** Al iniciar sesión como `res1` y pulsar el botón de Inicio $\rightarrow$ Inicio/Apagado, aparece **"No hay opciones de energía disponibles"**, comprobando que **sí funciona** la restricción de usuario aplicada a la OU `Restringidos`.

## Extra time: Quinta parte: Perfiles móviles o remotos

### 59. Seguridad de compartir `C:\Remoto` con permisos de Lectura/Escritura para `Todos`
* **¿Pone en peligro los datos de los perfiles de los usuarios?:** **No necesariamente, siempre que se configuren adecuadamente los permisos NTFS de la carpeta raíz (o se deje que Windows cree las subcarpetas de perfil automáticamente).**
  * En Windows, el acceso efectivo a una carpeta compartida en red es la **intersección más restrictiva** entre los permisos del recurso compartido (*Share permissions*, donde se da Control total / Lectura y escritura a `Todos`) y los permisos del sistema de ficheros **NTFS**.
  * Cuando el sistema operativo crea automáticamente la carpeta de perfil móvil de un usuario (`\\uvus-dc\Remoto\usu1.V6`), Windows le asigna permisos NTFS exclusivos (ACL) donde **solo ese usuario concreto (`usu1`) y `SYSTEM` tienen acceso**, bloqueando el acceso al resto de usuarios (incluidos los administradores por defecto). *(Como buena práctica de seguridad adicional, en permisos NTFS avanzados de `C:\Remoto` se restringe "Esta carpeta" para que los usuarios solo puedan crear carpetas pero no listar ni leer carpetas ajenas).*

### 61. - 63. Configuración de perfiles móviles mediante GPO excluyendo al Controlador de Dominio
* **Pasos realizados:**
  1. **Evitar que afecte al Controlador de Dominio:** Para que `UVUS-DC` no intente cargar perfiles móviles sobre sí mismo (o crear bucles), en `Default Domain Controllers Policy` (vinculada a la OU `Domain Controllers`, que tiene mayor precedencia por nivel jerárquico LSDOU que `Default Domain Policy`), se edita `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Plantillas administrativas` $\rightarrow$ `Sistema` $\rightarrow$ `Perfiles de usuario` $\rightarrow$ **`Establecer ruta de acceso de perfil móvil para todos los usuarios que inicien sesión en este equipo`** y se establece explícitamente en **`Deshabilitada`** (o bien se mueve el cliente Windows 10 a una OU específica como `Equipos` y se vincula ahí la GPO de perfiles móviles, que es el diseño más limpio).
  2. **Configurar la GPO general (`Default Domain Policy`):** Se edita `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Plantillas administrativas` $\rightarrow$ `Sistema` $\rightarrow$ `Perfiles de usuario` $\rightarrow$ **`Establecer ruta de acceso de perfil móvil para todos los usuarios que inicien sesión en este equipo`**, se marca como **`Habilitada`** y en *Ruta de acceso* se introduce:
     ```text
     \\uvus-dc\Remoto\%username%
     ```

### 64. - 65. Comprobación del perfil móvil tras reiniciar/recargar directivas en Windows 10
* Tras ejecutar `gpupdate /force`, reiniciar Windows 10 (las directivas de perfiles de equipo requieren reinicio/nuevo inicio de sesión), iniciar sesión como `usu1@uvus.lab`, crear una carpeta en el escritorio y cerrar sesión (momento en que Windows sincroniza el perfil local hacia el servidor):
* **¿Se ha creado un directorio en `C:\Remoto`?:** **Sí.**
* **¿Qué nombre tiene?:** **`usu1.V6`** (en Windows 10 / Windows 11 / Server 2022, el sistema añade automáticamente el sufijo de versión de perfil **`.V6`** al nombre de usuario).

## Extra time: Sexta parte y De todo un poco (Guía rápida de resolución)

* **67. - 72. Despliegue de software MSI por GPO:**
  1. Copiar el instalador `.msi` (ej. `googlechromestandaloneenterprise64.msi`) en `C:\Remoto` (asegurando permiso de lectura para *Usuarios autentificados*).
  2. Crear/editar una GPO vinculada al dominio/OU $\rightarrow$ `Configuración de usuario` $\rightarrow$ `Directivas` $\rightarrow$ `Configuración de software` $\rightarrow$ `Instalación de software` $\rightarrow$ Clic derecho $\rightarrow$ **Nuevo** $\rightarrow$ **Paquete...**
  3. Introducir siempre la **ruta de red UNC**: `\\uvus-dc\Remoto\googlechromestandaloneenterprise64.msi` (nunca `C:\Remoto\...`, porque los clientes buscarían el fichero en su propio disco `C:` local).
  4. Elegir **Avanzadas** $\rightarrow$ pestaña *Implementación* $\rightarrow$ marcar **Asignada** e **Instalar esta aplicación al iniciar sesión**.
* **73. Clonación de Windows 10 con `sysprep`:**
  * Ejecutar `C:\Windows\System32\sysprep\sysprep.exe`, seleccionar **Iniciar la Configuración rápida (OOBE)**, marcar la casilla **Generalizar** (para regenerar el SID único del equipo) y elegir **Apagar** en opciones de apagado antes de clonar la máquina virtual.
* **75. Impedir que un usuario normal pueda unir equipos al dominio:**
  * En `Default Domain Controllers Policy` $\rightarrow$ `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Configuración de Windows` $\rightarrow$ `Configuración de seguridad` $\rightarrow$ `Directivas locales` $\rightarrow$ `Asignación de derechos de usuario` $\rightarrow$ **`Agregar estaciones de trabajo al dominio`**, definir la directiva asignándola exclusivamente al grupo **`Administradores de dominio`** (eliminando *Usuarios autentificados*).
* **76. Registros DNS de Active Directory:**
  * Abrir el administrador de **DNS** en Windows Server 2022 $\rightarrow$ *Zonas de búsqueda directa* $\rightarrow$ `uvus.lab` $\rightarrow$ carpeta `_msdcs` / `_tcp`, donde se encuentran los registros de servicio **`SRV`** (`_ldap`, `_kerberos`, `_kpasswd`, `_gc`) que permiten a los clientes localizar el controlador de dominio.