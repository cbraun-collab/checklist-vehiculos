# Check List Vehículos – SENERCOM (FOR-SSO-025)

PWA basada en el mismo patrón que **Charla Diaria**: llenado de formulario en pasos,
firma digital, generación de PDF en el navegador (jsPDF) y subida directa a Google
Drive usando el token OAuth del propio usuario (sin backend intermedio).

## Contenido
- `index.html` — aplicación completa (único archivo con HTML/CSS/JS)
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` — soporte PWA/offline
- `logo-senercom.png` — logo original en alta resolución (no se sube al sitio, solo de respaldo)

## Despliegue (igual que las otras apps SENERCOM)
1. Crear repo en GitHub (ej. `cbraun-collab/checklist-vehiculos`), subir estos archivos
   (el HTML debe llamarse exactamente `index.html`).
2. Activar GitHub Pages: Settings → Pages → Branch `main` / root.
3. En Google Cloud Console, en el **mismo OAuth Client ID compartido**
   (`72369192874-...apps.googleusercontent.com`), agregar el nuevo origin de GitHub
   Pages a "Authorized JavaScript origins" (ej. `https://cbraun-collab.github.io`).
   Si ya está agregado por Charla Diaria u otra app, no hace falta repetirlo.
4. Verificar que la carpeta de Drive destino (por defecto la subcarpeta **"Chequeo por
   mes"**, ID `1Jdbhcq1Qjknt-9Ci7wvVvGS0T4ZZYtVb`, dentro de la carpeta que
   compartiste) esté compartida como **Editor** solo con las cuentas @senercom.cl que
   deban usar la app. Esto se puede cambiar en `index.html` → variable
   `drive-folder-id` (input oculto en el Paso 4).

## Protección contra uso masivo / no autorizado

Pediste específicamente algo para evitar que alguien encuentre la app en GitHub y la
use para cargar información de forma indiscriminada. Es importante ser transparente
sobre qué nivel de protección da cada capa, porque una PWA estática en GitHub Pages
**no tiene backend propio** — todo el código es público y cualquiera puede leerlo.

**Lo que sí incluye esta versión (frenos de tránsito, no son seguridad fuerte):**
- **Portada con código de acceso** (hash SHA-256, mismo patrón que usas en el panel
  admin de Generador de Códigos): sin el código correcto no se puede entrar al
  formulario. Filtra bots/crawlers genéricos que encuentren la URL, pero como el hash
  vive en el HTML, alguien con conocimientos técnicos podría intentar romperlo por
  fuerza bruta si se lo propone en serio.
  - Código por defecto: `SENERCOM2026`. **Cámbialo** generando un nuevo hash y
    reemplazando `ACCESS_CODE_HASH` en `index.html`. Desde la consola del navegador:
    ```js
    crypto.subtle.digest('SHA-256', new TextEncoder().encode('TU_NUEVO_CODIGO'))
      .then(b => console.log(Array.from(new Uint8Array(b)).map(x=>x.toString(16).padStart(2,'0')).join('')))
    ```
- **Límite diario de envíos por dispositivo** (`DAILY_SUBMIT_LIMIT`, 25 por defecto)
  y **tiempo mínimo entre envíos** (`COOLDOWN_SECONDS`, 20 s), guardados en
  `localStorage`. Evita duplicados accidentales y ráfagas desde un mismo navegador,
  pero un atacante que borre su `localStorage` o use otro navegador lo evade.
- **Campo honeypot** oculto (`hp-website`): si viene lleno, se asume que es un bot
  que autocompletó todos los campos del formulario, y el envío se descarta en
  silencio.

**Lo que realmente te protege (y no depende del código):**
1. **Permisos de la carpeta de Drive.** La subida usa el scope `drive.file` con el
   token OAuth del usuario que hace clic en "Autorizar y guardar en Drive": solo
   puede escribir ahí alguien que ya tenga permiso de **Editor** sobre esa carpeta
   específica en Google Drive. Aunque un desconocido abra la app y la use, Google le
   va a negar la subida si no tiene ese permiso — este es el control real contra
   carga masiva de terceros.
2. **Pantalla de consentimiento OAuth restringida a tu dominio.** En Google Cloud
   Console → APIs & Services → OAuth consent screen, configura el tipo como
   **Interno** (si tu Workspace lo permite) o agrega usuarios de prueba limitados a
   `@senercom.cl`, para que ni siquiera se pueda completar la autorización desde
   afuera de la organización.
3. Si en algún momento quieres protección de verdad a nivel de servidor (por
   ejemplo, limitar por identidad real de usuario en vez de por dispositivo), la
   opción más sólida dado tu stack es agregar un Apps Script Web App desplegado con
   acceso **"Cualquiera dentro de senercom.cl"**: ahí sí `Session.getActiveUser().getEmail()`
   identifica de forma confiable a quien llama (a diferencia de la IP, que Apps
   Script no expone de forma utilizable), y puedes limitar envíos por usuario real
   con `CacheService`. Puedo armarlo si prefieres esa ruta en vez del código de
   acceso — es más trabajo pero es la única que resiste a un atacante que lee el
   código fuente.

## Estructura del checklist
El formulario reproduce las secciones del FOR-SSO-025 (Documentos, Sistema de
luces, Externa, Interna, Estado de llantas y neumáticos, Accesorios de seguridad,
Tapas y otros), cada ítem con estado B (Bueno) / M (Mal estado) / NA (No aplica),
igual que la planilla original.

## Diagrama de daños
El Paso 2 dibuja un esquema simplificado del vehículo (vista superior, con
etiquetas FRENTE/POSTERIOR/IZQUIERDO/DERECHO) directamente sobre un `<canvas>` y
permite marcar encima con el dedo en color rojo, igual que la firma pero sin fondo
blanco liso. El botón "Limpiar diagrama" vuelve a dibujar solo el esquema base (no
borra a blanco). Al generar el PDF, esa imagen (esquema + marcas) se incrusta tal
cual, igual que las firmas.

Es un dibujo esquemático genérico (no el diagrama oficial de tu check list en
papel, que no estaba en la carpeta de Drive que compartiste). Si tienes el dibujo
original escaneado, lo ideal es que me lo envíes y lo uso como fondo real del
canvas en vez del esquema generado.

## Pendiente / próximos pasos sugeridos
- Confirmar el código de acceso definitivo y actualizarlo antes de publicar.
- Decidir si quieres el enfoque Apps Script + dominio en vez del código de acceso.
- Si tienes el dibujo esquemático oficial del vehículo (el que se usa en papel para
  marcar daños), lo integro como imagen de fondo real.
