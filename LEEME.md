# YT Sistemas: Asistente de Actividades (Android)

Proyecto Android del Asistente de Actividades Sistemas. GitHub lo compila gratis y entrega el archivo **YT-Sistemas.apk** listo para instalar.

## Cómo obtener la APK (una sola vez)

1. Entra a https://github.com e inicia sesión (o crea tu cuenta gratis).
2. Arriba a la derecha toca **+** › **New repository**.
   - Nombre: `yt-sistemas`
   - Déjalo en **Public** (así la descarga desde el celular es directa) o **Private** si prefieres.
   - Toca **Create repository**.
3. En la página del repositorio nuevo toca **uploading an existing file**.
4. Descomprime este .zip en tu computador. Abre la carpeta `yt-sistemas` y **arrastra TODO su contenido** (incluida la carpeta `.github`) a la ventana de GitHub.
   - En Windows, si no ves la carpeta `.github`, activa en el Explorador: Vista › Mostrar › Elementos ocultos.
5. Abajo toca **Commit changes**.
6. Ve a la pestaña **Actions**. Verás «Compilar APK» en curso (tarda unos 5 a 8 minutos). Cuando aparezca el chulo verde, ya está lista.
7. En la página principal del repositorio, a la derecha, entra a **Releases**. Ahí está **YT-Sistemas.apk**. Ábrelo desde el celular para descargarlo.

> Si en el paso 6 la pestaña Actions no muestra nada, es porque la carpeta `.github` no se subió. Toca **Add file › Create new file**, escribe como nombre `.github/workflows/build-apk.yml`, pega el contenido de ese archivo y guarda con **Commit changes**.

## Instalar en el celular

1. Abre el archivo `YT-Sistemas.apk` descargado.
2. Si Android lo pide, permite **«Instalar apps desconocidas»** para el navegador o el administrador de archivos.
3. Al abrir la app por primera vez:
   - Acepta las **notificaciones**.
   - Si aparece el aviso de **«Alarmas y recordatorios»**, toca **Permitir** y activa la opción. Así los avisos llegan a la hora exacta.
   - Para los comandos por voz, acepta el permiso del **micrófono** la primera vez que toques **Hablar**.

## Qué hace la versión de celular

- Notificaciones del sistema **aunque la app esté cerrada o el celular bloqueado**, con sonido y vibración.
- Botones en la notificación para posponer **+5, +15 o +30 minutos**.
- Alerta previa 24 horas antes para las actividades Crítica y Alta.
- Módulos, EPS, prioridades, calendario, dashboard, histórico y búsqueda.
- Comandos por voz en español, con respuesta hablada.
- Las actividades se guardan **en el celular** (no se sincronizan con la versión web).

Si desinstalas la app, se borran las actividades guardadas en ella.

Administrador: Yitzi Torres
