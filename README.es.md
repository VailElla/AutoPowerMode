<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <strong>Español</strong> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# AutoPowerMode

Versión actual: v1.3.3

AutoPowerMode es una aplicación de bandeja de sistema exclusiva de Windows que cambia los planes de energía de Windows automáticamente según si el usuario actual está utilizando activamente el ordenador.

GitHub Releases proporciona un pequeño paquete dependiente del framework Windows x64. En Windows debe estar instalado el .NET 8 Desktop Runtime. Como la aplicación no está firmada con código, Windows puede mostrar una advertencia de "Editor desconocido"; continúa solo si descargaste el paquete desde este repositorio.

La aplicación se inicia directamente en la bandeja del sistema. Después del umbral de inactividad configurado, pasa al plan de energía de inactividad, y vuelve al plan de energía activo cuando se reanuda la entrada con el teclado o el ratón.

## Idioma

- Al iniciar la aplicación por primera vez, se usa chino simplificado si Windows está configurado en alguna variante del chino (`zh-*`).
- Para los demás idiomas de Windows se usa el inglés.
- Abra **Configuración → Idioma** para elegir **Seguir idioma del sistema**, **Inglés** o **Chino simplificado** en cualquier momento.
- La preferencia seleccionada se almacena localmente en el archivo de configuración del usuario actual.

## Características

- Se ejecuta en la bandeja del sistema sin abrir una ventana principal al inicio.
- Utiliza `GetLastInputInfo` de Windows para detectar el tiempo de inactividad del teclado y el ratón.
- Utiliza por defecto un umbral de inactividad de 1.200 segundos. Las comprobaciones de actividad y plan de inactividad se pueden configurar de forma independiente entre 1 y 60 segundos; por defecto, 30 segundos mientras está activo o sin haber sido aún clasificado, y 1 segundo después de entrar en el plan de inactividad para que la entrada de retorno pueda restablecer rápidamente el plan activo.
- Proporciona dos protecciones de inactividad independientes y opcionales, ambas desactivadas por defecto: omitir la regla de inactividad mientras otro programa declare `ES_SYSTEM_REQUIRED`, `ES_DISPLAY_REQUIRED` o `ES_AWAYMODE_REQUIRED`, y omitirla mientras la ventana en primer plano esté en pantalla completa.
- Llama a `powercfg /setactive` solo cuando el estado objetivo cambia, luego verifica el GUID del plan activo antes de informar éxito.
- Proporciona notificaciones concisas para la sincronización de inicio, cambios exitosos, cambios fallidos y cambios externos en el plan de energía.
- Requiere dos comprobaciones consecutivas de inactividad antes de cambiar al plan de inactividad, mientras que la actividad del usuario restablece el plan activo de inmediato.
- Soporta pausa/reanudación, cambio manual de plan, protección de anulación externa, diagnósticos, registro de inicio y activación de instancia única.
- Utiliza el diseño Per-Monitor V2 DPI desde el 100 % hasta el 250 %, incluyendo reconfiguración dinámica entre pantallas, dimensionamiento inicial sensible al contenido, un diseño de ventana estrecha apilada con desplazamiento solo vertical, y una barra de acciones inferior siempre visible.
- Almacena la configuración y los registros de rotación localmente en el directorio AppData del usuario actual.

## Privacidad

AutoPowerMode no contiene telemetría, análisis, SDK de publicidad, cliente de API remota, beacon de actualización ni código de carga en segundo plano. No envía configuración, detalles de plan de energía, diagnósticos, registros, nombres de usuario, rutas de archivo ni información del dispositivo a este proyecto ni a ningún tercero.

Toda la procesamiento normal es local: detección de inactividad de Windows, lecturas del estado de ejecución del sistema, comparaciones de ventanas en primer plano y vinculadas a monitor, `powercfg`, registro de inicio del usuario actual, configuración, diagnósticos y registros. La única característica que puede abrir un destino de red es el botón **página de proyecto de GitHub** iniciado por el usuario, el cual solicita a Windows que abra este repositorio público en el navegador predeterminado. La copia de diagnósticos también es iniciada por el usuario y solo se escribe en el portapapeles local.

Los registros están limitados por rotación y sanitizan la ruta de aplicación AppData y el directorio ejecutable. Las compilaciones de lanzamiento desactivan los símbolos de depuración, y las compilaciones de GitHub Actions generan archivos de lanzamiento a partir del código fuente sin artefactos de compilación locales.

## Estructura del proyecto

```text
AutoPowerMode.sln               Visual Studio / dotnet solution
src/AutoPowerMode/              Application source
  Configuration/               Configuration model and persistence
  Localization/                System-language detection and UI strings
  Models/                       State and data models
  Policies/                     Switching and notification policies
  Services/                     Windows and local-system services
  UI/                           Tray, settings, and diagnostics UI
tests/AutoPowerMode.Tests/      Logic tests
tests/AutoPowerMode.WindowsUi.Tests/ Windows-only Settings UI smoke test
docs/reviews/                   Historical release reviews
archive/                        Git-ignored local build history
```

## Construir y probar

```bash
dotnet build AutoPowerMode.sln --configuration Release
dotnet run --project tests/AutoPowerMode.Tests/AutoPowerMode.Tests.csproj
# Windows only:
dotnet run --project tests/AutoPowerMode.WindowsUi.Tests/AutoPowerMode.WindowsUi.Tests.csproj
```

Las pruebas de lógica cubren la migración de configuración, el monitoreo de doble tasa configurable de forma independiente, las protecciones de inactividad, la selección y persistencia de idioma, el análisis de planes de energía, las políticas de conmutador, las notificaciones, el diseño DPI, la rotación de registros y la sanitización de rutas, el registro de inicio y la protección contra sobrescritura externa. La prueba de humo solo para Windows abre el formulario de Ajustes localizado y ejercita tanto diseños amplios como compactos.

## Licencia y contribución

AutoPowerMode es software de código abierto lanzado bajo la [Licencia MIT](LICENSE).
Las contribuciones, los informes de errores y las solicitudes de pull requests enfocadas son bienvenidas. Consulta
[CONTRIBUTING.md](CONTRIBUTING.md) para el flujo de trabajo de desarrollo y validación.
En cuanto a vulnerabilidades de seguridad, sigue [SECURITY.md](SECURITY.md) en lugar de
abrir un issue público.
