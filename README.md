# GymFit Manager

![Java](https://img.shields.io/badge/Java-21-3A5A40?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-21-2F4835?style=flat-square&logo=java&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Modular-5C6B60?style=flat-square&logo=apachemaven&logoColor=white)
![Arquitectura](https://img.shields.io/badge/Arquitectura-MVC-3A5A40?style=flat-square)

Aplicación de escritorio en **JavaFX** para la gestión diaria de recepción en un club deportivo (altas, edición, búsqueda en tiempo real, cambio de estado y bajas de socios). Rediseñada aplicando los principios de usabilidad y diseño de interfaces de los **Temas 6 y 7 de Desarrollo de Interfaces (2.º DAM)**.

![Vista principal de GymFit Manager](docs/img/PantallaPrincipal.png)

> **Documentación completa:** puedes consultar el análisis heurístico de la pantalla original, las decisiones de rediseño, el minitest con usuarios y las conclusiones en [docs/DI_T67_Rubio_Gallardo_Laura.md](docs/DI_T67_Rubio_Gallardo_Laura.md).

---

## Funcionalidades principales

- **Gestión completa de socios (CRUD):** alta, edición en modo dedicado, duplicado de fichas, cambio de estado (*Activo / Baja*) y eliminación segura con diálogo de confirmación.
- **Validación inteligente orientada a solución:** comprobación de campos obligatorios, edad mínima (14 años) y formato de IBAN español (`ES` + 22 dígitos), mostrando avisos claros con ejemplos reales sin borrar el formulario.
- **Búsqueda y filtrado instantáneo:** filtro en tiempo real por nombre, apellidos, provincia, tipo de cuota o clases dirigidas, con contador dinámico de resultados.
- **Usabilidad en recepción:** formulario compacto en dos columnas sin scroll, controles específicos (`DatePicker` en formato `dd/MM/yyyy`, `ComboBox` con las 50 provincias, `RadioButton` con precios visibles y `CheckBox` para clases), menú contextual de 4 acciones y barra de estado inferior no intrusiva.
- **Identidad visual limpia:** tema luminoso en tonos verdes (*verde bosque*, *verde salvia* y *alabastro*) con acción destructiva reservada en *terracota* (`#B84A4A`).

---

## Estructura del proyecto

```text
DI_T67_GymFit_Manager/
├── dist/
│   └── GymFitManager.jar
├── docs/
│   ├── capturas_instalador/
│   │   ├── 01_githubrelease.png
│   │   ├── 02_descarga_navegador.png
│   │   ├── 03_limpieza_entorno_previo.png
│   │   ├── 04_smartscreen_advertencia.png
│   │   ├── 05_asistente_licencia.png
│   │   ├── 06_asistente_carpeta_destino.png
│   │   ├── 07_asistente_listo_instalar.png
│   │   ├── 08_asistente_completado.png
│   │   ├── 09_app_ejecucion.png
│   │   ├── 10_escritorio_acceso_directo.png
│   │   ├── 11_carpeta_instalacion_archivos.png
│   │   ├── 12_desinstalador_confirmacion.png
│   │   ├── 13_escritorio_tras_desinstalar.png
│   │   └── 14_jar_verificacion.png
│   ├── img/
│   │   ├── CreacionSocio.png
│   │   ├── EliminacionSocio.png
│   │   ├── IBANErroneo.png
│   │   ├── ModificacionSocio.png
│   │   ├── PantallaPrincipal.png
│   │   └── SocioCreado.png
│   └── DI_T67_Rubio_Gallardo_Laura.md
├── installer/
│   ├── gymfit_installer.iss
│   └── GymFitManager_Setup.exe
├── output/
│   └── GymFitManager.exe
├── src/
│   └── main/
│       ├── java/
│       │   ├── com/gymfit/manager/
│       │   │   ├── controller/
│       │   │   │   └── GymController.java
│       │   │   ├── model/
│       │   │   │   ├── CuotaTipo.java
│       │   │   │   ├── Sexo.java
│       │   │   │   └── Socio.java
│       │   │   ├── service/
│       │   │   │   └── ServiceSocio.java
│       │   │   ├── validation/
│       │   │   │   └── SocioValidador.java
│       │   │   ├── GymFitApp.java
│       │   │   └── Launcher.java
│       │   └── module-info.java
│       └── resources/
│           └── com/gymfit/manager/
│               ├── css/
│               │   └── styles.css
│               └── fxml/
│                   └── gym.fxml
├── LICENSE.txt
├── pom.xml
└── README.md
``` 

## Acceso rápido a los archivos clave

| Capa / Sección | Archivo / Carpeta | Descripción y motivo de creación |
| :--- | :--- | :--- |
| Documentación | [DI_T67_Rubio_Gallardo_Laura.md](docs/DI_T67_Rubio_Gallardo_Laura.md) | Análisis de la pantalla original, rediseño, minitest con usuarios y conclusiones. |
| Arranque | [Launcher.java](src/main/java/com/gymfit/manager/Launcher.java) | Punto de entrada `main` para lanzar JavaFX modular sin errores de classpath. |
| Aplicación | [GymFitApp.java](src/main/java/com/gymfit/manager/GymFitApp.java) | Carga `gym.fxml`, aplica `styles.css` y configura la ventana (1280x800). |
| Controlador | [GymController.java](src/main/java/com/gymfit/manager/controller/GymController.java) | Gestiona los eventos de la vista, el filtrado de la tabla y los diálogos. |
| Vista (FXML) | [gym.fxml](src/main/resources/com/gymfit/manager/fxml/gym.fxml) | Estructura de la interfaz en `BorderPane` (menús, toolbar, formulario y tabla). |
| Estilos (CSS) | [styles.css](src/main/resources/com/gymfit/manager/css/styles.css) | Paleta verde salvia/bosque, tarjetas, botones y estados de foco. |
| Modelo | [Socio.java](src/main/java/com/gymfit/manager/model/Socio.java) · [CuotaTipo.java](src/main/java/com/gymfit/manager/model/CuotaTipo.java) · [Sexo.java](src/main/java/com/gymfit/manager/model/Sexo.java) | Entidad principal y enumerados de cuotas (con precio) y sexo. |
| Servicio | [ServiceSocio.java](src/main/java/com/gymfit/manager/service/ServiceSocio.java) | Gestión de socios en memoria, datos iniciales y catálogos de provincias y clases. |
| Validación | [SocioValidador.java](src/main/java/com/gymfit/manager/validation/SocioValidador.java) | Reglas de negocio (edad, obligatorios e IBAN) con mensajes orientados a solución. |
| Configuración | [module-info.java](src/main/java/module-info.java) · [pom.xml](pom.xml) | Declaración del módulo JavaFX y dependencias Maven. |
| Carpeta `dist/` | [dist/GymFitManager.jar](dist/GymFitManager.jar) | Creada para guardar aparte el JAR autocontenido final ya firmado con `jarsigner`, separado de las compilaciones temporales de `out/`. |
| Carpeta `output/` | [output/GymFitManager.exe](output/GymFitManager.exe) | Creada como salida de Launch4j para almacenar el ejecutable nativo `.exe` de Windows. |
| Carpeta `installer/` | [installer/gymfit_installer.iss](installer/gymfit_installer.iss) · [installer/GymFitManager_Setup.exe](installer/GymFitManager_Setup.exe) | Creada para reunir el script de Inno Setup y el instalador final compilado que se sube a GitHub Releases. |
| Licencia | [LICENSE.txt](LICENSE.txt) | Creada en la raíz con la licencia MIT para que Inno Setup la muestre de forma obligatoria antes de instalar. |
| Evidencias | [docs/capturas_instalador/](docs/capturas_instalador/) | Creada dentro de `docs/` para guardar ordenadas las 14 capturas de verificación de firma, Release, instalación, ejecución y desinstalación. |

## Paleta de colores

| Rol | Color | Código Hex |
| :--- | :--- | :--- |
| Fondo general | Alabastro suave | `#F4F6F3` |
| Principal / Cabecera | Verde bosque | `#2F4835` |
| Botón primario / Foco | Verde salvia | `#3A5A40` |
| Superficies secundarias | Verde salvia claro | `#EEF3EF` / `#DDE8DF` |
| Acción destructiva | Terracota | `#B84A4A` |

## Cómo ejecutar el proyecto

### Desde IntelliJ IDEA

1. Clonar el repositorio y abrir la carpeta `DI_T67_GymFit_Manager` como proyecto Maven.
2. Esperar a que IntelliJ descargue las dependencias definidas en `pom.xml`.
3. Ejecutar la clase `Launcher.java`.

### Desde terminal (Maven Wrapper)

```bash
./mvnw clean javafx:run
```

(En Windows PowerShell o CMD puedes usar `.\mvnw.cmd clean javafx:run`).

## Empaquetado y distribución

Para distribuir GymFit Manager en Windows se ha seguido todo el proceso desde el código fuente hasta el instalador final: generación del JAR ejecutable con dependencias, firma digital, creación del `.exe`, compilación del asistente de instalación y pruebas en entorno limpio.

### 1. JAR ejecutable

El paquete `dist/GymFitManager.jar` se ha generado desde IntelliJ IDEA configurando un artefacto (**File → Project Structure → Artifacts → JAR → From modules with dependencies**) para reunir en un único archivo tanto las clases compiladas y recursos (`gym.fxml` y `styles.css`) como las librerías de JavaFX 21:

1. **Clase principal (`Main-Class`):** se ha configurado `com.gymfit.manager.Launcher` como clase de arranque en `META-INF/MANIFEST.MF`. Usar `Launcher` en lugar de `GymFitApp` evita que JavaFX bloquee el arranque por la comprobación de módulos al abrir el JAR.
2. **Empaquetado de librerías:** se ha marcado **extract to the target JAR** para incluir todas las dependencias dentro del propio fichero y se ha guardado en `dist/GymFitManager.jar`.
3. **Ejecución:** el JAR arranca directamente haciendo doble clic o ejecutando en consola:

```bash
java -jar dist/GymFitManager.jar
```

### 2. Firma digital del JAR

Para firmar el paquete y comprobar que no ha sido alterado, primero se creó un certificado propio con `keytool` y después se firmó `dist/GymFitManager.jar` con `jarsigner`. Por seguridad, ni el keystore ni sus contraseñas están subidos al repositorio:

```bash
keytool -genkeypair -alias gymfit_key -keyalg RSA -keysize 2048 -validity 365 -keystore keystore_gymfit.jks
jarsigner -keystore keystore_gymfit.jks dist/GymFitManager.jar gymfit_key
```

#### Conceptos clave de la firma digital en Java

* **Keystore:** almacén cifrado protegido por contraseña (habitualmente `.jks` o `.p12`) donde se guardan de forma privada las claves y certificados digitales con los que se firma la aplicación.
* **Alias:** nombre identificador que se da a una pareja de claves y su certificado dentro del keystore para elegir qué identidad usar al firmar.
* **Fichero `.SF` (Signature File):** archivo que se crea dentro de `META-INF/` al firmar el JAR y que guarda los resúmenes criptográficos (hashes) de los ficheros declarados en `MANIFEST.MF`, permitiendo comprobar si algo se ha modificado después de firmar.
* **Fichero `.DSA` (Signature Block File):** archivo binario ubicado en `META-INF/` que contiene la firma digital del `.SF` junto con el certificado público del firmante para validar su autenticidad (según el algoritmo elegido en `keytool`, lleva extensión `.DSA` o `.RSA`).

#### Verificación de la firma digital

```bash
jarsigner -verify -verbose -certs dist/GymFitManager.jar
```

El comando devuelve `jar verified.`, confirmando que la firma es válida.

![Verificación de la firma digital del JAR](docs/capturas_instalador/14_jar_verificacion.png)

### 3. Ejecutable de Windows

A partir del JAR firmado `dist/GymFitManager.jar` se ha creado el ejecutable nativo `output/GymFitManager.exe` dentro de la carpeta `output/` utilizando Launch4j:

* **Header:** configurado en tipo **GUI** para que la aplicación abra directamente su ventana gráfica sin mostrar la consola detrás.
* **Icono personalizado:** incrustado en formato `.ico` para que aparezca tanto en el archivo `.exe` como en los accesos directos.
* **JRE mínimo:** establecido en `21.0.0` para asegurar que el equipo cuenta con una versión de Java compatible con la compilación del proyecto.

### 4. Instalador de Windows con Inno Setup

El instalador final `installer/GymFitManager_Setup.exe` se ha generado con Inno Setup compilando el script `installer/gymfit_installer.iss` dentro de la carpeta `installer/`:

* **Archivos incluidos:** copia tanto `GymFitManager.exe` como `GymFitManager.jar` en la carpeta elegida.
* **Licencia obligatoria:** muestra el texto de `LICENSE.txt` (Licencia MIT) y exige aceptar el acuerdo antes de continuar con la instalación.
* **Ruta de destino y progreso:** propone por defecto `C:\Program Files (x86)\GymFit Manager`, permitiendo examinar y elegir otro directorio, y muestra una barra de progreso mientras instala.
* **Acceso directo, ejecución final y desinstalador:** crea el acceso directo en el escritorio, incluye la casilla **Ejecutar GymFit Manager** al terminar el asistente y registra `unins000.exe` para permitir una desinstalación completa desde Windows.

### 5. Paquete Linux (teórico)

Como el proyecto se ha desarrollado y empaquetado en Windows, aquí se detalla de forma teórica cómo se generaría el paquete `.deb` para distribuciones basadas en Debian o Ubuntu mediante `checkinstall`:

1. **Instalar `checkinstall`:**

```bash
sudo apt-get update
sudo apt-get install checkinstall
```

2. **Preparar el script de instalación (`install.sh`):** se crea un script que copie el JAR firmado (`dist/GymFitManager.jar`) y genere el lanzador ejecutable en `/usr/local/bin/gymfit-manager` siguiendo las rutas estándar de Linux:

```bash
#!/bin/bash
mkdir -p /opt/gymfit-manager
cp dist/GymFitManager.jar /opt/gymfit-manager/GymFitManager.jar

cat << 'EOF' > /usr/local/bin/gymfit-manager
#!/bin/bash
exec java -jar /opt/gymfit-manager/GymFitManager.jar "$@"
EOF
chmod +x /usr/local/bin/gymfit-manager
```

Se otorgan permisos de ejecución con `chmod +x install.sh`.

3. **Construir el paquete `.deb` con `checkinstall`:** monitoriza los archivos que copia `install.sh` y los empaqueta automáticamente en un `.deb` instalable:

```bash
sudo checkinstall \
  --pkgname=gymfit-manager \
  --pkgversion=1.0.0 \
  --pkgrelease=1 \
  --pkglicense="MIT" \
  --nodoc \
  ./install.sh
```

Tras confirmar los datos en el asistente interactivo, se genera `gymfit-manager_1.0.0-1_amd64.deb` en el directorio actual.

#### Gestión del paquete en Debian/Ubuntu

| Acción | Comando | Descripción |
| :--- | :--- | :--- |
| **Instalar** | `sudo dpkg -i gymfit-manager_1.0.0-1_amd64.deb` | Instala el paquete `.deb` local en el sistema. Si falta alguna dependencia, se resuelve con `sudo apt-get install -f`. |
| **Desinstalar** | `sudo apt-get remove gymfit-manager` | Elimina los archivos ejecutables del programa, conservando los ficheros de configuración. |
| **Limpiar** | `sudo apt-get clean` | Vacía la caché local de APT (`/var/cache/apt/archives/`), eliminando paquetes `.deb` descargados que ya no hacen falta. |
| **Purgar** | `sudo apt-get purge gymfit-manager` | Desinstala el programa por completo, borrando tanto los binarios como sus archivos de configuración. |

### 6. Distribución y pruebas de instalación

Los artefactos finales están publicados en GitHub Releases para su descarga directa:

- **Página de la versión:** [GymFit Manager v1.0.0 — GitHub Releases](https://github.com/LauraRubioG/DI_T67_GymFit_Manager/releases/tag/v1.0.0)
- **Archivo instalador:** [GymFitManager_Setup.exe](https://github.com/LauraRubioG/DI_T67_GymFit_Manager/releases/download/v1.0.0/GymFitManager_Setup.exe)
- **Archivo JAR firmado:** [GymFitManager.jar](https://github.com/LauraRubioG/DI_T67_GymFit_Manager/releases/download/v1.0.0/GymFitManager.jar)

#### Evidencias del proceso completo ([docs/capturas_instalador/](docs/capturas_instalador/))

**1. Publicación en GitHub Releases:** versión `v1.0.0` publicada con `GymFitManager_Setup.exe` y `GymFitManager.jar` adjuntos en *Assets*.

![Release v1.0.0 en GitHub](docs/capturas_instalador/01_githubrelease.png)

**2. Descarga directa desde el navegador:** bajada de `GymFitManager_Setup.exe` usando el enlace público de la *Release*.

![Descarga desde el navegador](docs/capturas_instalador/02_descarga_navegador.png)

**3. Limpieza previa del entorno:** desinstalación de pruebas anteriores en `Archivos de programa (x86)` para realizar la instalación en limpio.

![Limpieza previa del entorno](docs/capturas_instalador/03_limpieza_entorno_previo.png)

**4. Aviso de SmartScreen de Windows:** control preventivo de Microsoft Defender al ejecutar un instalador descargado sin certificado comercial de pago (*Ejecutar de todas formas*).

![Advertencia de SmartScreen](docs/capturas_instalador/04_smartscreen_advertencia.png)

**5. Asistente de instalación — Acuerdo de licencia:** muestra [LICENSE.txt](LICENSE.txt) (MIT) y bloquea el avance hasta aceptar las condiciones.

![Acuerdo de licencia](docs/capturas_instalador/05_asistente_licencia.png)

**6. Asistente de instalación — Carpeta de destino:** permite instalar en `C:\Program Files (x86)\GymFit Manager` o examinar y elegir otra carpeta.

![Carpeta de destino](docs/capturas_instalador/06_asistente_carpeta_destino.png)

**7. Asistente de instalación — Resumen previo:** confirma la carpeta seleccionada y la creación del acceso directo en el escritorio antes de copiar los archivos.

![Listo para instalar](docs/capturas_instalador/07_asistente_listo_instalar.png)

**8. Asistente de instalación — Finalización y arranque:** al completar la copia, ofrece la casilla para ejecutar **GymFit Manager** directamente.

![Instalación completada](docs/capturas_instalador/08_asistente_completado.png)

**9. Ejecución de la aplicación instalada:** ventana principal de **GymFit Manager** abierta y funcionando tras finalizar el asistente.

![GymFit Manager en ejecución](docs/capturas_instalador/09_app_ejecucion.png)

**10. Acceso directo en el escritorio:** icono personalizado creado por Inno Setup en el escritorio de Windows.

![Acceso directo en el escritorio](docs/capturas_instalador/10_escritorio_acceso_directo.png)

**11. Directorio de instalación en Program Files (x86):** carpeta `GymFit Manager` con `GymFitManager.exe`, `GymFitManager.jar` y el desinstalador `unins000`.

![Archivos instalados](docs/capturas_instalador/11_carpeta_instalacion_archivos.png)

**12. Confirmación de desinstalación:** cuadro de diálogo lanzado por `unins000` antes de eliminar la aplicación y sus componentes.

![Confirmación de desinstalación](docs/capturas_instalador/12_desinstalador_confirmacion.png)

**13. Comprobación tras desinstalar:** escritorio limpio sin el acceso directo y carpeta eliminada de `Archivos de programa (x86)`.

![Escritorio tras desinstalar](docs/capturas_instalador/13_escritorio_tras_desinstalar.png)


## Autora

Laura Rubio Gallardo  
2.º DAM · Desarrollo de Interfaces