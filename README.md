# ¡A leer! 🦉

App Android de lectura para niños de unos 5 años. Un búho dice la vocal,
la sílaba, la palabra o la frase con voz de cuento, el niño la lee en voz
alta y la app **escucha** y celebra los aciertos con estrellas, confeti y
música. Sin anuncios, sin cuentas y sin compras.

Este repositorio es solo el **canal de descarga y actualizaciones** de la
app. El código fuente vive en un repositorio privado.

## Qué hace la app

- **8 niveles**: vocales, abecedario, sílabas (145, incluidas trabadas),
  palabras, frases, números 1-20, colores y animales.
- **Escucha automática**: el búho dice la palabra, luego «Ahora dilo tú» y
  activa el micrófono. Si no lo oye bien, pide repetirlo con cariño; nunca
  regaña. Al acertar pasa sola a la siguiente.
- **Armario del búho**: colores, gorros, gafas, lazos y fondos que se
  desbloquean al conseguir estrellas.
- **Nombre y foto del niño** (en ⚙️ Padres): el búho le felicita por su
  nombre y en las victorias de etapa le pone una corona a su foto. La foto
  se guarda solo dentro de la tablet, nunca sale del dispositivo.
- **Música suave** de caja de música que se baja cuando el búho habla o
  escucha, y música de celebración al completar una etapa.
- Puede ponerse como **app de inicio** de la tablet: al encenderla entra
  directa al menú del búho.

## Instalarla por primera vez

La app se distribuye como APK firmada, fuera de Google Play.

1. En la tablet o móvil Android, descarga el archivo de la app. Como la
   subida automática a GitHub solo admite archivos de texto, la APK viaja
   codificada en base64 en el archivo **`a-leer.apk.b64`** de este repo.
   - Si ya tienes una versión anterior instalada, no necesitas hacer nada
     a mano: la propia app descarga y decodifica este archivo (ver
     «Actualizaciones automáticas»).
   - Para la primera instalación, pide el enlace directo de descarga de
     `a-leer.apk` o decodifica el `.b64` en un ordenador:
     `base64 -d a-leer.apk.b64 > a-leer.apk` y pasa la APK a la tablet.
2. Abre `a-leer.apk` y permite «Instalar aplicaciones desconocidas» para
   el navegador o el gestor de archivos si Android lo pide.
3. Abre «¡A leer!», acepta el permiso de **micrófono** y a leer.
4. Opcional: en ⚙️ Padres pon el nombre y la foto del niño, y en
   Ajustes → Aplicaciones → Aplicaciones predeterminadas → Aplicación de
   inicio elige «¡A leer!» para que la tablet arranque directa en la app.

## Actualizaciones automáticas

Al abrirse, la app consulta el archivo **`version.json`** de este
repositorio:

```json
{
  "versionCode": 7,
  "versionName": "1.5.1",
  "apkUrl": "https://raw.githubusercontent.com/Gsuskva/a-leer.apk/main/a-leer.apk.b64",
  "notas": "Qué trae la versión nueva."
}
```

Si el `versionCode` publicado es mayor que el instalado, la app
**descarga sola la versión nueva en segundo plano**, con el progreso en
pantalla, la decodifica y abre el instalador de Android. Solo hay que
pulsar **«Instalar»**: Android exige esa confirmación en apps fuera de
Google Play (la instalación 100% silenciosa solo existe en Play Store,
con root o como administrador del dispositivo). Si el sistema pide
permiso, en ⚙️ Padres → «📦 Permitir instalar actualizaciones» se activa
«Permitir desde esta fuente» para ¡A leer!. Si la descarga interna
falla, la app abre el enlace en el navegador como alternativa.
Instalar encima conserva las estrellas, el armario y la foto. Si no hay
internet o el archivo no responde, la app sigue funcionando en silencio,
sin errores para el niño. En ⚙️ Padres hay también un botón
«🔄 Buscar actualización» para comprobarlo a mano.

## Requisitos

- Android **8.1 o superior** (probada en una InnJoo F104 3G de 16 GB,
  1 GB de RAM: la APK pesa unos 150 KB).
- **Internet** para el reconocimiento de voz de Google y para comprobar
  actualizaciones. La app de Google debe estar activada en la tablet.
- Permiso de micrófono. Solo pide micrófono, internet e instalar
  actualizaciones de sí misma.

## Versión actual

**1.5.1** (versionCode 7): actualizaciones automáticas desde este
repositorio, voz de cuento infantil, flujo sin botones, música,
celebraciones con corona, armario del búho y 8 niveles.
