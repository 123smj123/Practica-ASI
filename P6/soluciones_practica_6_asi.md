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

### 1. Comprensión de la práctica
* Atender a la explicación inicial sobre la arquitectura cliente-servidor con Active Directory (AD DS), resolución DNS integrada y aplicación de Directivas de Grupo (GPO).

### 2. Arranque de Windows Server 2022
* Desde la interfaz web de Proxmox, seleccionar la máquina virtual de Windows Server 2022, pulsar **Start** y abrir la consola **NoVNC**.
* Pulsar la pestaña lateral izquierda de NoVNC $\rightarrow$ icono de teclado/teclas especiales $\rightarrow$ enviar **Ctrl-Alt-Del**.
* Iniciar sesión con el usuario **`Administrador`** y contraseña **`Win2k22`**.

### 3. Configuración IP del servidor
1. Hacer clic derecho (o izquierdo) en el icono de red de la bandeja del sistema (esquina inferior derecha) $\rightarrow$ abrir **Configuración de Red e Internet**.
2. Pulsar en **Cambiar opciones del adaptador**.
3. Hacer doble clic sobre el adaptador **Ethernet** $\rightarrow$ pulsar en **Propiedades**.
4. Seleccionar **Protocolo de Internet versión 4 (TCP/IPv4)** $\rightarrow$ pulsar en **Propiedades**.
5. Marcar **Usar la siguiente dirección IP** y rellenar:
   * **Dirección IP:** `192.168.1.10`
   * **Máscara de subred:** `255.255.255.0`
   * **Puerta de enlace predeterminada:** *(dejar en blanco)*
   * **Servidor DNS preferido:** `192.168.1.10`
6. Pulsar **Aceptar** y **Cerrar**.

### 4. Cierre de ventanas
* Cerrar las ventanas de propiedades de red y del Panel de control, dejando abierta únicamente la ventana del **Administrador del servidor** (*Server Manager*).

### 5. Comprobación en "Todos los servidores"
* En el panel izquierdo del **Administrador del servidor**, hacer clic en **Todos los servidores**.
* **Respuesta:** Aparece un único servidor listado con el nombre autogenerado por Windows durante la instalación (con el formato **`WIN-XXXXXXXXXXX`**, por ejemplo `WIN-7A9B2C4D1E3`).

### 6. Comprobación de "Windows Update" en "Servidor Local"
* En el panel izquierdo del **Administrador del servidor**, pulsar en **Servidor Local**.
* **Respuesta:** En el resumen de propiedades del equipo, el hipervínculo junto a **Windows Update** muestra por defecto **"Descargar actualizaciones automáticamente e instalarlas manualmente"** (o **"No configurado"** / **"Manual"** según la plantilla de laboratorio).

### 7. Cambio de nombre del servidor a `uvus-dc` y reinicio
1. En **Servidor Local**, hacer clic en el enlace azul situado junto a **Nombre de equipo** (ej. `WIN-XXXXXXXXXXX`).
2. En la ventana *Propiedades del sistema*, pulsar el botón **Cambiar...**.
3. En el cuadro *Nombre de equipo*, escribir **`uvus-dc`** (sustituyendo `uvus` por su usuario virtual de la US) y pulsar **Aceptar**.
4. Aparecerá un cuadro de diálogo avisando de que debe reiniciar el equipo para aplicar los cambios. Pulsar **Aceptar**, **Cerrar** y confirmar **Reiniciar ahora**.
* **Respuesta:** **Sí, es necesario reiniciar el servidor** para que Windows actualice el nombre del host en el registro y en los servicios de red.

## Segunda parte: Un vistazo a otras herramientas

### 8. Nuevo inicio de sesión y menú Inicio
* Enviar `Ctrl-Alt-Del` desde NoVNC, iniciar sesión como `Administrador` (`Win2k22`) y hacer clic en el botón **Inicio** (icono de Windows en la esquina inferior izquierda) para verificar el acceso directo a las herramientas administrativas y de sistema.

### 9. Acceso a "Herramientas Administrativas" desde el Panel de Control
1. Pulsar en el menú Inicio $\rightarrow$ abrir **Panel de control** (o buscar `Panel de control`).
2. Si está en *Vista por categoría*, cambiar *Ver por:* a **Iconos grandes** o **Iconos pequeños**.
3. Abrir **Herramientas administrativas** (en inglés *Windows Administrative Tools*).
4. Comprobar que aún **no existe** ninguna herramienta de Active Directory (*Usuarios y equipos de Active Directory*, *ADAC*, *DNS*, etc.) porque el rol todavía no está instalado.
5. Cerrar las dos ventanas abiertas.

### 10. Iniciar el asistente "Agregar roles y características"
1. En el **Administrador del servidor**, ir a **Panel** $\rightarrow$ pulsar en **Agregar roles y características** (o menú superior **Administrar** $\rightarrow$ **Agregar roles y características**).
2. En *Antes de comenzar*, pulsar **Siguiente**.
3. En *Tipo de instalación*, dejar seleccionada **Instalación basada en características o en roles** y pulsar **Siguiente**.
4. En *Selección del servidor*, comprobar que aparece seleccionado **`uvus-dc`** (`192.168.1.10`) y pulsar **Siguiente**.

### 11. Selección de roles ("AD DS" y "Servidor de archivos")
1. En *Roles de servidor*, marcar la casilla **Servicios de dominio de Active Directory**.
2. En la ventana emergente que pregunta si desea agregar las características requeridas para Servicios de dominio de Active Directory, pulsar **Agregar características**.
3. Desplegar **Servicios de archivos y almacenamiento** $\rightarrow$ desplegar **Servicios de archivos e iSCSI** $\rightarrow$ marcar **Servidor de archivos**.
4. Pulsar **Siguiente**.

### 12. Verificación de características seleccionadas
* En la pantalla **Características**, comprobar que automáticamente se ha marcado **Administración de directivas de grupo** (*Group Policy Management*) junto con las herramientas de administración remota de AD DS. Pulsar **Siguiente**.

### 13. - 14. Confirmación e instalación de roles
1. En la pantalla informativa de *Servicios de dominio de Active Directory*, pulsar **Siguiente**.
2. En *Confirmación*, marcar la casilla **Reiniciar automáticamente el servidor de destino en caso necesario** (confirmar con **Sí**) y pulsar **Instalar**.
3. Esperar a que la barra de progreso complete la instalación sin cerrar la ventana.

### 15. Enlace de promoción y estado del Directorio Activo
* Cuando la barra finaliza, aparece el mensaje *"Se requiere configuración. Instalación correcta en uvus-dc"* junto con el enlace azul **Promover este servidor a controlador de dominio**.
* **Respuesta:** **No, todavía no existe un Directorio Activo configurado.** Únicamente se han instalado los binarios y herramientas del rol; el dominio y su base de datos no se crean hasta ejecutar el asistente de promoción.

### 16. Configuración del nuevo bosque/dominio `uvus.lab` y DNS
1. Pulsar en **Promover este servidor a controlador de dominio**.
2. En *Configuración de implementación*, seleccionar la tercera opción: **Agregar un nuevo bosque**.
3. En *Nombre de dominio raíz*, escribir **`uvus.lab`** (sustituyendo `uvus` por su usuario virtual) y pulsar **Siguiente**.
4. En *Opciones del controlador de dominio*:
   * Dejar niveles funcionales en **Windows Server 2016** (máximo disponible).
   * Comprobar que están marcadas las casillas **Servidor DNS** y **Catálogo global (GC)**.
   * Escribir una contraseña para el Modo de restauración de servicios de directorio (DSRM), por ejemplo **`Win2k22`**, confirmarla y pulsar **Siguiente**.
5. En *Opciones de DNS*, ignorar el aviso sobre delegación DNS (es normal al crear un dominio raíz nuevo) y pulsar **Siguiente**.

### 17. Nombre de dominio NetBIOS
* En *Opciones adicionales*, comprobar que el sistema asigna automáticamente el nombre NetBIOS **`UVUS`** (en mayúsculas). Dejarlo por defecto y pulsar **Siguiente**.

### 18. Rutas de acceso de Active Directory
* En *Rutas de acceso*, anotar las rutas por defecto propuestas por Windows Server 2022 y pulsar **Siguiente**:
  * **Carpeta de la base de datos (`ntds.dit`):** `C:\Windows\NTDS`
  * **Carpeta de archivos de registro:** `C:\Windows\NTDS`
  * **Carpeta SYSVOL:** `C:\Windows\SYSVOL`

### 19. - 20. Revisar opciones y botón "Ver script"
* En *Revisar opciones*, pulsar el botón **Ver script**.
* Se abrirá el Bloc de notas mostrando el código **PowerShell** exacto (`Import-Module ADDSDeployment`, `Install-ADDSForest -DomainName "uvus.lab" ...`) que Windows ejecutará internamente para desplegar el bosque y el controlador de dominio.

### 21. - 22. Comprobación de requisitos previos, instalación y reinicio
1. Cerrar el Bloc de notas y pulsar **Siguiente** en el asistente.
2. Esperar a que finalice la comprobación de requisitos previos (aparecerá el mensaje verde *"Todas las comprobaciones de requisitos previos se realizaron correctamente"* junto con advertencias informativas normales).
3. Pulsar **Instalar**.
4. Al terminar el despliegue, el servidor se **reiniciará automáticamente** para arrancar como Controlador de Dominio.

## Tercera parte: Arrancando el sistema como parte del dominio

### 23. Inicio de sesión en el nuevo dominio
* Enviar `Ctrl-Alt-Del` desde NoVNC.
* **Respuesta:** En la pantalla de inicio de sesión aparece por defecto **`UVUS\Administrador`**. Al iniciar sesión, se entra como **usuario Administrador del dominio** (en un controlador de dominio ya no existen inicios de sesión con cuentas locales SAM; la cuenta local `Administrador` fue migrada a cuenta de dominio).

### 24. - 25. Apertura de ADAC y revisión de estructuras
1. En el **Administrador del servidor**, esperar unos segundos a que carguen los servicios y hacer clic en **AD DS** en el menú izquierdo.
2. En el panel derecho, hacer clic derecho sobre el servidor `UVUS-DC` $\rightarrow$ seleccionar **Centro de Administración de Active Directory** (o desde el menú superior *Herramientas* $\rightarrow$ *Centro de Administración de Active Directory*).
3. En el panel izquierdo de ADAC, hacer clic en **`uvus (local)`** para ver los objetos raíz del dominio.
* **Respuestas:**
  * **`Users`:** Es de tipo **Contenedor** (`container`, icono de carpeta simple), **no** es una Unidad Organizativa.
  * **Unidad Organizativa existente por defecto:** **Sí**, existe una OU creada automáticamente llamada **`Domain Controllers`** (se distingue porque el icono de su carpeta contiene un pequeño libro/esquema).

### 26. Revisión del contenido de `Users`
* Hacer doble clic sobre el contenedor **`Users`** en ADAC.
* **Respuestas:**
  * **¿Contiene algún usuario llamado `Invitado`?:** **Sí**, aparece la cuenta integrada **`Invitado`** (*Guest*), deshabilitada por defecto.
  * **¿Y algún grupo?:** **Sí**, contiene los grupos de seguridad predefinidos del dominio (*Administradores de dominio*, *Usuarios del dominio*, *Administradores de empresa*, etc.).

### 27. Propiedades del grupo "Administradores de dominio"
* Hacer doble clic sobre el grupo **`Administradores de dominio`**.
* **Respuesta:** **No es de tipo distribución.** Es un grupo de tipo **Seguridad** (y ámbito *Global*), necesario para poder asignar permisos y privilegios administrativos en Active Directory. Cerrar la ventana del grupo.

### 28. - 29. Propiedades del usuario `Administrador` y cierre de ADAC
* Hacer doble clic sobre el usuario **`Administrador`** $\rightarrow$ en el menú izquierdo de su ficha, pulsar en **Miembro de**.
* **Respuestas:**
  * **Grupo principal (*Primary group*):** **`Usuarios del dominio`** (*Domain Users*).
  * **2 grupos adicionales a los que pertenece:** **`Administradores de dominio`** (*Domain Admins*) y **`Administradores de empresa`** (*Enterprise Admins*).
* Cerrar las ventanas de ADAC.

### 30. - 31. Apertura de "Usuarios y equipos de Active Directory" y revisión de equipos
1. En el **Administrador del servidor**, menú superior **Herramientas** $\rightarrow$ abrir **Usuarios y equipos de Active Directory** (*ADUC*).
2. Desplegar el árbol izquierdo **`uvus.lab`**.
3. Hacer clic en **`Computers`** y luego en **`Domain Controllers`**.
* **Respuestas:**
  * **En `Computers`:** Hay **`0` ordenadores** (vacío).
  * **En `Domain Controllers`:** Hay **`1` ordenador**, llamado **`UVUS-DC`**.

### 32. Creación de la Unidad Organizativa `Restringidos`
1. En *Usuarios y equipos de Active Directory*, hacer clic derecho directamente sobre **`uvus.lab`**.
2. Seleccionar **Nuevo** $\rightarrow$ **Unidad organizativa**.
3. Escribir como nombre **`Restringidos`** y pulsar **Aceptar**.

### 33. - 34. Creación de los usuarios `usu1` y `res1`
1. **Crear `usu1` en `Users`:**
   * Hacer clic derecho sobre el contenedor **`Users`** $\rightarrow$ **Nuevo** $\rightarrow$ **Usuario**.
   * *Nombre de pila:* `usu1` | *Nombre de inicio de sesión de usuario:* **`usu1`** (`@uvus.lab`) $\rightarrow$ pulsar **Siguiente**.
   * Escribir una contraseña (que cumpla requisitos de complejidad, ej. `Alumno2026!`) y confirmarla.
   * **Desmarcar** la casilla *"El usuario debe cambiar la contraseña en el siguiente inicio de sesión"* $\rightarrow$ **Siguiente** $\rightarrow$ **Finalizar**.
2. **Crear `res1` en `Restringidos`:**
   * Hacer clic derecho sobre la OU **`Restringidos`** $\rightarrow$ **Nuevo** $\rightarrow$ **Usuario**.
   * *Nombre de pila:* `res1` | *Nombre de inicio de sesión de usuario:* **`res1`** (`@uvus.lab`) $\rightarrow$ pulsar **Siguiente**.
   * Escribir una contraseña (ej. `Alumno2026!`) y confirmarla.
   * **Desmarcar** *"El usuario debe cambiar la contraseña en el siguiente inicio de sesión"* $\rightarrow$ **Siguiente** $\rightarrow$ **Finalizar**.
3. Avisar al profesor para revisión.

## Cuarta parte: Uniendo clientes al dominio y creando GPO

### 35. Arranque de Windows 10 y comprobación de apagado sin iniciar sesión
* Arrancar la máquina virtual **Windows 10** en Proxmox y abrir su consola NoVNC.
* **Respuesta:** En la pantalla de bloqueo / inicio de sesión, pulsando en el icono de encendido/apagado (esquina inferior derecha), **sí es posible apagar el equipo sin iniciar sesión** (aparecen las opciones *Suspender*, *Apagar* y *Reiniciar*).

### 36. Inicio de sesión local en Windows 10
* Iniciar sesión con el usuario local **`practicas`** y contraseña **`practicas`**.

### 37. Configuración IP del cliente Windows 10
1. Abrir **Configuración de Red e Internet** $\rightarrow$ **Cambiar opciones del adaptador**.
2. Clic derecho sobre **Ethernet** $\rightarrow$ **Propiedades** $\rightarrow$ doble clic en **Protocolo de Internet versión 4 (TCP/IPv4)**.
3. Configurar manualmente:
   * **Dirección IP:** `192.168.1.20`
   * **Máscara de subred:** `255.255.255.0`
   * **Puerta de enlace predeterminada:** *(en blanco)*
   * **Servidor DNS preferido:** `192.168.1.10`
4. Pulsar **Aceptar** y **Cerrar**. *(Se puede verificar conectividad haciendo `ping 192.168.1.10` y `nslookup uvus.lab` en CMD).*

### 38. - 40. Unión de Windows 10 al dominio `uvus.lab` usando `usu1`
1. En la barra de búsqueda de Windows 10, escribir `Sistema` y abrir la aplicación **Sistema** (*Configuración $\rightarrow$ Sistema $\rightarrow$ Acerca de*).
2. Pulsar en **Cambiar el nombre de este equipo (avanzado)** (o *Configuración avanzada del sistema*).
3. En la pestaña *Nombre de equipo*, pulsar el botón **Cambiar...**.
4. En el apartado *Miembro de*, seleccionar **Dominio**, escribir **`uvus.lab`** y pulsar **Aceptar**.
5. Cuando pida credenciales con permiso para unirse al dominio, introducir usuario **`usu1`** (o `usu1@uvus.lab`) y su contraseña, y pulsar **Aceptar**.
* **Respuesta:** **Sí, funciona.** Por defecto, Active Directory permite a cualquier usuario autenticado normal (`usu1`) unir hasta 10 estaciones de trabajo al dominio (`ms-DS-MachineAccountQuota = 10`).
6. Pulsar **Aceptar** en el mensaje *"Se unió correctamente al dominio uvus.lab"* y aceptar el reinicio de Windows 10.

### 41. Comprobación en `Computers` de Windows Server 2022
* Mientras Windows 10 se reinicia, volver a Windows Server 2022 $\rightarrow$ *Usuarios y equipos de Active Directory* $\rightarrow$ seleccionar **`Computers`** $\rightarrow$ menú superior **Acción** $\rightarrow$ **Actualizar** (o `F5`).
* **Resultado:** Aparece registrado el **nuevo objeto de equipo** correspondiente a la máquina cliente Windows 10.

### 42. Inicio de sesión en Windows 10 con `usu1` del dominio
1. En la pantalla de inicio de sesión de Windows 10, pulsar en **Otro usuario** (esquina inferior izquierda).
2. Introducir el nombre de usuario en formato **UPN**: **`usu1@uvus.lab`** (o en formato NetBIOS `UVUS\usu1`) y su contraseña, y pulsar Enter.

### 43. - 44. Clasificación de las dos directivas (Equipo vs. Usuario)
* **Respuesta:**
  * **Apartado `a` (impedir apagar desde la pantalla de inicio sin sesión iniciada):** Es una directiva de **Configuración del equipo**, ya que se aplica a la máquina globalmente antes de que ningún usuario inicie sesión.
  * **Apartado `b` (impedir apagar desde el escritorio solo a los usuarios de la OU `Restringidos`):** Es una directiva de **Configuración de usuario**, ya que depende de la cuenta de usuario que inicia sesión y de la Unidad Organizativa donde está ubicada.

### 45. - 46. Apertura de GPMC y conteo de GPOs del dominio
1. En Windows Server 2022, abrir **Panel de control** $\rightarrow$ **Herramientas administrativas** $\rightarrow$ **Administración de directivas de grupo** (*GPMC*).
2. Desplegar `Bosque: uvus.lab` $\rightarrow$ `Dominios` $\rightarrow$ `uvus.lab` $\rightarrow$ hacer clic en **Objetos de directiva de grupo**.
* **Respuesta:** Hay definidas **`2` políticas de grupo**:
  1. **`Default Domain Policy`**
  2. **`Default Domain Controllers Policy`**

### 47. Ámbito de aplicación de cada política por defecto
* **Respuestas:**
  * **`Default Domain Policy`:** Se aplica a **todo el dominio (`uvus.lab`)** y se hereda a todos los equipos, usuarios y Unidades Organizativas inferiores.
  * **`Default Domain Controllers Policy`:** Se aplica **exclusivamente a la Unidad Organizativa `Domain Controllers`** (solo a los controladores de dominio).
  * **Cómo comprobarlo:** Seleccionando cada GPO en GPMC y consultando en el panel derecho la pestaña **Ámbito (*Scope*)**, en el cuadro superior **Vínculos (*Links*)**, donde se indica exactamente la ruta del dominio u OU a la que está vinculada cada directiva.

### 48. Filtro de seguridad de `Default Domain Policy`
* En la pestaña **Ámbito (*Scope*)** de `Default Domain Policy`, apartado **Filtrado de seguridad (*Security Filtering*)**:
* **Respuestas:** Tiene configurado el grupo **`Usuarios autentificados` (*Authenticated Users*)**, lo que significa que la directiva se aplica a **todos los usuarios y equipos que se autentican en el dominio**.

### 49. Edición de `Default Domain Policy` para impedir apagar sin iniciar sesión
1. En *Administración de directivas de grupo*, expandir `uvus.lab`, hacer clic derecho sobre **`Default Domain Policy`** y pulsar **Editar...**.
2. En el Editor de administración de directivas de grupo, navegar por el árbol izquierdo a:
   `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Configuración de Windows` $\rightarrow$ `Configuración de seguridad` $\rightarrow$ `Directivas locales` $\rightarrow$ `Opciones de seguridad`.
3. En el panel derecho, hacer doble clic sobre **`Apagado: permitir apagar el sistema sin tener que iniciar sesión`**.
4. Marcar la casilla **Definir esta configuración de directiva**, seleccionar el valor **`Deshabilitada`** y pulsar **Aceptar**.
5. Cerrar el Editor de directivas.

### 50. - 52. Creación y edición de `"GPO para Restringidos"` en la OU `Restringidos`
1. En *Administración de directivas de grupo*, hacer clic derecho sobre la Unidad Organizativa **`Restringidos`** (bajo `uvus.lab`) y seleccionar **Crear un GPO en este dominio y vincularlo aquí...**.
2. Asignar el nombre **`GPO para Restringidos`** y pulsar **Aceptar**.
3. Desplegar la OU `Restringidos`, hacer clic derecho sobre **`GPO para Restringidos`** y pulsar **Editar...**.
4. Navegar por el árbol izquierdo a:
   `Configuración de usuario` $\rightarrow$ `Directivas` $\rightarrow$ `Plantillas administrativas` $\rightarrow$ `Menú Inicio y barra de tareas`.
5. Hacer doble clic sobre **`Quitar y evitar el acceso a los comandos Apagar, Reiniciar, Suspender e Hibernar`**.
6. Seleccionar el valor **`Habilitada`** (al habilitar esta política restrictiva se activa la prohibición) y pulsar **Aceptar**.
7. Cerrar el Editor y avisar al profesor.

### 53. - 57. Actualización de directivas en Windows 10 (`gpupdate /force`) y comprobaciones
1. En Windows 10 (con sesión iniciada como `usu1@uvus.lab`), abrir **Símbolo del sistema** (`cmd`).
2. Ejecutar:
   ```cmd
   gpupdate /force
   ```
   Esperar a que confirme que la actualización de la directiva de equipo y de usuario se completó correctamente.
3. **Paso 55 (`usu1` en el escritorio):** Pulsar en el menú **Inicio** $\rightarrow$ icono de **Inicio/Apagado**. **Sí puede apagar el sistema**, porque `usu1` está en `Users` y no en la OU `Restringidos`.
4. **Paso 56 (Pantalla de inicio sin sesión):** Pulsar en el icono de usuario en el menú Inicio $\rightarrow$ **Cerrar sesión**. En la pantalla de bloqueo/login, pulsar el icono de encendido/apagado: ahora aparece **"No hay opciones de energía disponibles"**, confirmando que **no es posible apagar el equipo sin iniciar sesión**.
5. **Paso 57 (Sesión con `res1`):** Pulsar en **Otro usuario**, iniciar sesión como **`res1@uvus.lab`** con su contraseña. Una vez en el escritorio, abrir el menú **Inicio** $\rightarrow$ pulsar en **Inicio/Apagado**: muestra **"No hay opciones de energía disponibles"**, confirmando que **funciona** la GPO aplicada a la OU `Restringidos`.

## Extra time: Quinta parte: Perfiles móviles o remotos

### 59. Creación y compartición de `C:\Remoto` y análisis de seguridad
1. En Windows Server 2022, abrir el Explorador de archivos $\rightarrow$ ir a **`C:\`** $\rightarrow$ crear una nueva carpeta llamada **`Remoto`**.
2. Clic derecho sobre `C:\Remoto` $\rightarrow$ **Conceder acceso a** (*Compartir con*) $\rightarrow$ **Usuarios específicos...**.
3. En el desplegable, escribir o seleccionar **`Todos`** (*Everyone*), pulsar **Agregar**, cambiar su nivel de permiso de *Lectura* a **Lectura y escritura** y pulsar **Compartir** $\rightarrow$ **Listo**.
* **Respuesta sobre seguridad:** **No pone en peligro los datos de los perfiles**, porque en Windows el acceso efectivo combina los permisos del recurso compartido con los permisos **NTFS** subyacentes. Cuando Windows crea automáticamente la carpeta de perfil móvil de un usuario dentro de `\\uvus-dc\Remoto\`, asigna permisos NTFS exclusivos (ACL) a esa subcarpeta para que únicamente el propietario de ese perfil y `SYSTEM` puedan leer o modificar su contenido, denegando el acceso al resto de usuarios.

### 60. - 63. Configuración de perfiles móviles por GPO excluyendo el Controlador de Dominio
* **Pasos realizados:**
  1. **Excluir explícitamente al Controlador de Dominio (antes de activar la directiva global):**
     * Abrir *Administración de directivas de grupo* (*GPMC*) $\rightarrow$ desplegar `uvus.lab` $\rightarrow$ `Domain Controllers` $\rightarrow$ clic derecho sobre **`Default Domain Controllers Policy`** $\rightarrow$ **Editar...**.
     * Navegar a: `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Plantillas administrativas` $\rightarrow$ `Sistema` $\rightarrow$ `Perfiles de usuario`.
     * Doble clic en **`Establecer ruta de acceso de perfil móvil para todos los usuarios que inicien sesión en este equipo`** $\rightarrow$ marcar **`Deshabilitada`** $\rightarrow$ **Aceptar**. *(Al estar vinculada directamente a `Domain Controllers`, prevalece sobre `Default Domain Policy` por jerarquía LSDOU).*
  2. **Habilitar los perfiles móviles en la GPO del dominio:**
     * En GPMC, clic derecho sobre **`Default Domain Policy`** $\rightarrow$ **Editar...**.
     * Navegar a: `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Plantillas administrativas` $\rightarrow$ `Sistema` $\rightarrow$ `Perfiles de usuario`.
     * Doble clic en **`Establecer ruta de acceso de perfil móvil para todos los usuarios que inicien sesión en este equipo`**.
     * Marcar **`Habilitada`**, escribir en *Ruta de acceso* **`\\uvus-dc\Remoto\%username%`** y pulsar **Aceptar**.

### 64. - 66. Verificación de creación del perfil móvil en el servidor
1. En Windows 10, abrir `cmd`, ejecutar **`gpupdate /force`** y **reiniciar** el equipo (las directivas de perfiles móviles de equipo requieren reinicio para aplicarse en el siguiente inicio de sesión).
2. Iniciar sesión como **`usu1@uvus.lab`**, crear una carpeta de prueba en el Escritorio (ej. `PruebaPerfil`) y **cerrar sesión** (momento en el que Windows sincroniza el perfil hacia el servidor).
3. En Windows Server 2022, abrir `C:\Remoto`.
* **Respuestas:**
  * **¿Se ha creado un directorio en el recurso compartido?:** **Sí.**
  * **¿Qué nombre tiene?:** **`usu1.V6`** (Windows 10 y Server 2022 añaden automáticamente el sufijo de versión **`.V6`** a los perfiles móviles).
4. Avisar al profesor.

## Extra time: Sexta parte: Instalación de software usando GPO

### 67. - 72. Despliegue automático de Chrome (`.msi`) mediante GPO
1. **Paso 68 - 69:** Descargar el paquete instalador MSI (`googlechromestandaloneenterprise64.msi`) y copiarlo dentro de **`C:\Remoto`** en Windows Server 2022 (verificando que *Usuarios autentificados* tenga permiso de lectura).
2. **Paso 70:** Abrir *Administración de directivas de grupo* $\rightarrow$ clic derecho sobre `uvus.lab` $\rightarrow$ **Crear un GPO en este dominio y vincularlo aquí...** $\rightarrow$ nombrarla **`GPO Instalar Chrome`** $\rightarrow$ clic derecho sobre ella $\rightarrow$ **Editar...**.
   * Navegar a: `Configuración de usuario` $\rightarrow$ `Directivas` $\rightarrow$ `Configuración de software` $\rightarrow$ **Instalación de software**.
   * Clic derecho en el panel derecho $\rightarrow$ **Nuevo** $\rightarrow$ **Paquete...**.
   * En la ventana de selección de archivo, escribir en la barra de ruta la **ruta de red UNC**:
     ```text
     \\uvus-dc\Remoto\googlechromestandaloneenterprise64.msi
     ```
     *(Nunca seleccionar `C:\Remoto\...`, ya que el cliente buscaría el MSI en su propio disco duro local).*
3. **Paso 71:** En el cuadro *Implementar software*, seleccionar **Avanzadas** $\rightarrow$ **Aceptar**. En la pestaña **Implementación**, marcar **Asignada** y activar la casilla **Instalar esta aplicación al iniciar sesión** $\rightarrow$ **Aceptar**.
4. **Paso 72 (Comprobación):** En Windows 10, ejecutar `gpupdate /force`, cerrar sesión (o reiniciar) e iniciar sesión como un usuario del dominio (`usu1@uvus.lab`). Antes de cargar el escritorio aparecerá *"Aplicando directiva de instalación de software"* y Google Chrome quedará instalado automáticamente.

## Extra time: De todo un poco (Pasos de resolución)

### 73. Clonación de Windows 10 usando `sysprep`
1. Apagar completamente la máquina virtual Windows 10.
2. Clonar la máquina virtual desde Proxmox (o copiar los discos virtuales y registrar una nueva VM).
3. Arrancar **únicamente** la nueva máquina virtual clonada (con la original apagada para evitar conflictos de IP/SID en la red) e iniciar sesión como el usuario local `practicas`.
4. Abrir `cmd` como Administrador y ejecutar:
   ```cmd
   cd C:\Windows\System32\sysprep
   sysprep.exe
   ```
5. En la ventana de *Herramienta de preparación del sistema*, seleccionar **Iniciar la Configuración rápida (OOBE)**, marcar la casilla **Generalizar**, elegir **Apagar** en *Opciones de apagado* y pulsar **Aceptar**.
6. Al arrancar de nuevo, tendrá un nuevo SID único de seguridad y se le podrá asignar una nueva IP (`192.168.1.21`) y un nuevo nombre de equipo (`pc2-win10`).

### 74. Desinstalar la interfaz gráfica en Windows Server 2022 y administración remota (RSAT)
* En Windows Server 2022 (nota: a partir de Server 2016/2019/2022 Microsoft no permite alternar dinámicamente entre *Desktop Experience* y *Server Core* tras instalar, pero se puede probar en una VM instalada en modo *Server Core* donde arranca únicamente con `cmd`/`powershell` y `sconfig`).
* En Windows 10, abrir **Configuración** $\rightarrow$ **Aplicaciones** $\rightarrow$ **Características opcionales** $\rightarrow$ **Agregar una característica** $\rightarrow$ instalar **RSAT: Herramientas de Active Directory Domain Services y Lightweight Directory Services** y **RSAT: Herramientas de administración de directivas de grupo** para administrar el dominio remotamente desde el cliente.

### 75. Impedir que un usuario normal pueda unir equipos al dominio
1. En *Administración de directivas de grupo*, editar **`Default Domain Controllers Policy`**.
2. Navegar a: `Configuración del equipo` $\rightarrow$ `Directivas` $\rightarrow$ `Configuración de Windows` $\rightarrow$ `Configuración de seguridad` $\rightarrow$ `Directivas locales` $\rightarrow$ **Asignación de derechos de usuario**.
3. Doble clic en **`Agregar estaciones de trabajo al dominio`**.
4. Marcar **Definir esta configuración de directiva**, pulsar **Agregar usuario o grupo...**, añadir únicamente a **`Administradores de dominio`** (asegurándose de que no esté *Usuarios autentificados*) y pulsar **Aceptar**.

### 76. Comprobación de registros DNS creados por Active Directory
1. En Windows Server 2022, abrir **Administrador del servidor** $\rightarrow$ **Herramientas** $\rightarrow$ **DNS**.
2. Desplegar `UVUS-DC` $\rightarrow$ **Zonas de búsqueda directa** $\rightarrow$ **`uvus.lab`**.
3. Verificar que existe un registro de host **`A`** (`uvus-dc` $\rightarrow$ `192.168.1.10`) y desplegar las subcarpetas **`_msdcs`**, **`_sites`**, **`_tcp`** y **`_udp`**, donde se encuentran los registros de servicio **`SRV`** (`_ldap`, `_kerberos`, `_kpasswd`, `_gc`) que permiten a los clientes encontrar los servicios del dominio.

### 77. - 78. Unir el segundo cliente al dominio y verificar perfil móvil
1. En el segundo Windows 10 (generalizado con `sysprep`), configurar IP `192.168.1.21` / máscara `255.255.255.0` / DNS `192.168.1.10`, cambiar su nombre a `win10-2` y unirlo al dominio `uvus.lab` usando credenciales de `Administradores de dominio` (si se aplicó el paso 75).
2. Iniciar sesión como `usu1@uvus.lab` en este segundo ordenador y comprobar que aparece automáticamente en el Escritorio la carpeta `PruebaPerfil` creada en el primer equipo gracias al perfil móvil almacenado en `\\uvus-dc\Remoto\usu1.V6`.

### 79. - 80. Despliegue selectivo de Firefox y Chrome por grupos de usuarios
1. Descargar el instalador oficial **Firefox Extended Support Release / Enterprise `.msi`** y guardarlo en `\\uvus-dc\Remoto\`.
2. En *Usuarios y equipos de Active Directory*, crear dos grupos de seguridad globales: **`Grupo_Chrome`** y **`Grupo_Firefox`**, y añadir distintos usuarios a cada grupo.
3. En *Administración de directivas de grupo*, crear dos GPOs separadas vinculadas a `uvus.lab`: **`GPO_Chrome`** (asignando el MSI de Chrome en *Configuración de usuario*) y **`GPO_Firefox`** (asignando el MSI de Firefox en *Configuración de usuario*).
4. Seleccionar **`GPO_Chrome`** $\rightarrow$ pestaña **Ámbito** $\rightarrow$ en **Filtrado de seguridad**, quitar *Usuarios autentificados* y añadir exclusivamente **`Grupo_Chrome`** (y en la pestaña *Delegación*, comprobar que *Usuarios autentificados* o *Equipos del dominio* conservan permiso de **Lectura** para poder procesar la GPO). Repetir el mismo filtrado en **`GPO_Firefox`** asignándolo solo a **`Grupo_Firefox`**.