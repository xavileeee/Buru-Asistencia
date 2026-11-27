# Buru-Asistencia 🏫

**Buru-Asistencia** es una aplicación web de solicitud de asistencia para centros educativos, desarrollada y utilizada en el **IES Sáenz de Buruaga**. Permite que el profesorado solicite ayuda desde el aula y dirige las peticiones a los equipos de guardia, jefatura o soporte informático (TIC).

Este repositorio contiene el código y una guía de despliegue. Cada centro debe crear sus propios recursos de Google, configurar el acceso de su organización y revisar las instrucciones antes de poner la aplicación en servicio.

## 📋 Descripción del Sistema

La aplicación centraliza la comunicación de incidencias del centro:
- **Desde las Aulas**: Los profesores completan un formulario sencillo indicando el aula e incidencia.
- **Hacia los Receptores**: La solicitud aparece en los paneles de monitorización correspondientes (Guardia o TIC), acompañada de avisos sonoros.
- **Interacción**: Los receptores disponen de un **botón para indicar que atienden la petición**, lo que actualiza el estado de la incidencia y notifica visualmente que la ayuda está en camino.
- **Gestión Centralizada**: Jefatura y Dirección pueden supervisar todas las incidencias y enviar avisos globales a todo el centro.

## 🔗 Endpoints y Vistas

La aplicación utiliza parámetros en la URL (`query parameters`) para determinar qué vista cargar. Al desplegarse como una Web App de Google, la URL base termina en `/exec`.

| Parámetro | Vista | Descripción |
| :--- | :--- | :--- |
| `(ninguno)` | **Formulario** | Para que los profesores envíen solicitudes de asistencia. |
| `?view=panel` | **Sala de Guardia** | Muestra incidencias de guardia. Incluye botón de "Atender". |
| `?view=tic` | **Soporte TIC** | Panel para el administrador informático. Muestra incidencias técnicas. |
| `?view=jefatura`| **Jefatura** | Panel de control total y gestión de todas las incidencias. |
| `?view=direccion`| **Dirección** | Interfaz para gestionar avisos globales y mensajes. |
<img width="371" height="495" alt="Image" src="https://github.com/user-attachments/assets/c3cd9988-17c0-4475-83d4-ae093d0150b5" />

<img width="371" height="300" alt="Image" src="https://github.com/user-attachments/assets/f8cb9eab-3e57-4c8b-86ab-8d2dc755bb66" />

<img width="1518" height="753" alt="Image" src="https://github.com/user-attachments/assets/add00e11-ae1c-44b8-b13f-011c69de4826" />

<img width="1111" height="496" alt="Image" src="https://github.com/user-attachments/assets/c095eb87-229e-4b60-9a96-17c238452519" />

<img width="1358" height="810" alt="Image" src="https://github.com/user-attachments/assets/490c3949-e9c3-4460-a209-f561093da8b7" />

<img width="810" height="594" alt="Image" src="https://github.com/user-attachments/assets/ffef972a-418a-46e1-a044-3750714c55b7" />


## 🚀 Puesta en marcha

### Requisitos

- Una cuenta de Google Workspace con permiso para crear aplicaciones de Apps Script y hojas de cálculo.
- Node.js y npm para instalar [clasp](https://github.com/google/clasp), la herramienta de línea de comandos de Google Apps Script.
- Permiso del administrador de Workspace para habilitar el servicio de directorio, si se quiere mostrar el nombre del usuario que envía una petición.

### Preparar una instalación

1. Crea una hoja de cálculo con las pestañas `Incidencias`, `Mensajes` y `Archivo_Incidencias`. En `Incidencias`, se recomienda este orden de columnas: Timestamp, Fecha, Hora, Nombre, Email, Aula, Observaciones, Tipo, Estado, ID y Categoría.
2. Clona este repositorio e instala clasp:
   ```bash
   git clone https://github.com/xavileeee/Buru-Asistencia.git
   cd Buru-Asistencia
   npm install -g @google/clasp
   clasp login
   ```
3. Desde el directorio del repositorio, crea un proyecto de Apps Script para una aplicación web:
   ```bash
   clasp create "Buru-Asistencia" --type webapp
   ```
   Si ya tienes un proyecto, obtén su ID desde Apps Script y vincúlalo con clasp. Al clonar un proyecto existente, hazlo en un directorio vacío y copia el `.clasp.json` generado al repositorio para evitar sobrescribir los archivos fuente.
4. Copia `Config_Example.js` como `Config_Privada.js` y sustituye el valor de `SS_ID` por el ID de tu hoja de cálculo. No publiques ni compartas este archivo: Git lo ignora, pero clasp lo sube al proyecto de Apps Script para que la aplicación pueda usarlo.
5. En el editor de Apps Script, habilita el servicio avanzado `AdminDirectory` (Directory API) si necesitas resolver el nombre completo del usuario a partir de su correo.
6. Sube el código y crea una implementación:
   ```bash
   clasp push
   clasp deploy --description "Primera versión"
   ```
   También puedes crear y administrar la implementación desde **Implementar > Nueva implementación > Aplicación web**.

El manifiesto de ejemplo (`appsscript.json`) limita el acceso a usuarios del dominio de Workspace (`DOMAIN`) y ejecuta la aplicación como la persona que la implementa. Revisa estas opciones con el administrador de tu organización antes de desplegar; no amplíes el acceso sin una evaluación de privacidad y permisos.

## 🖥️ Hardware y Paneles Físicos (DEP)

En la instalación original, el sistema también se utiliza en pantallas y terminales reutilizados que abren las vistas en modo kiosco. Esta parte es opcional: la aplicación web puede desplegarse sin hardware adicional.

- **Sala de profesores**: Una pantalla conectada a un equipo en modo kiosco puede abrir el panel de guardia mediante una página de redirección alojada en el servidor local del centro.
- **Terminales de aula (DEP)**: Se han reutilizado dispositivos **DEP antiguos** (pantallas táctiles todo-en-uno) con Linux en modo kiosco. Pueden abrir el formulario mediante una página de redirección del servidor local.
- **Soportes 3D**: En la carpeta `Panel DEP/` se encuentran los ficheros **.3mf** listos para imprimir en 3D los soportes de pared diseñados específicamente para estos terminales.

## 🌐 Servidor Intermedio y Redirecciones

Si se usan terminales en modo kiosco, una página de redirección opcional en el servidor del centro permite cambiar el destino de Google sin reconfigurar cada dispositivo.

- **Ventaja**: La URL de la implementación puede cambiar. Actualizar el destino en el servidor central evita tener que reconfigurar cada terminal.
- **Configuración**: Aloja las páginas de redirección en el servidor web que administre tu centro y sustituye la URL de ejemplo por la URL de tu propia implementación.
- **Seguridad**: No publiques direcciones IP, nombres de host, rutas internas ni URLs privadas de tu centro en el repositorio.

## 🛠️ Tecnologías y Desarrollo

- **Motor**: Google Apps Script (GAS) con `CacheService` para reducir lecturas repetidas.
- **Frontend**: HTML5, CSS (Vanilla), JavaScript (Vanilla).
- **Notificaciones**: Integración de audio mediante archivos HTML inyectados (`sonidos.html`).
- **Gestión Local**: Desarrollado y sincronizado mediante [clasp](https://github.com/google/clasp).

## 🔐 Privacidad

La aplicación puede procesar nombres, correos del personal y detalles de las solicitudes en una hoja de cálculo. Cada centro debe limitar el acceso a esa hoja y al proyecto de Apps Script a las personas autorizadas, definir sus propias reglas de conservación y evitar incluir datos personales o de incidencias reales en informes públicos.

## 🤝 Contribuir

Las propuestas de mejora y errores se pueden compartir mediante [GitHub Issues](https://github.com/xavileeee/Buru-Asistencia/issues) o pull requests. No incluyas credenciales, IDs de hojas, URLs privadas ni datos reales de alumnos o personal en issues, capturas o cambios.

## 📄 Licencia

Salvo que un archivo indique otra cosa, el código, la documentación y los diseños originales de este repositorio se distribuyen bajo la licencia [MIT](LICENSE). Google Apps Script, Google Workspace y cualquier material de terceros siguen sujetos a sus propios términos y licencias.
