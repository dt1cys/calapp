# CalApp

Repositorio público de distribución de CalApp para Windows.

Versión estable actual: **1.0.3**.

[Descargar la versión más reciente](https://github.com/dt1cys/calapp/releases/latest)

## Novedades de la versión 1.0.3

- Migración de la sincronización opcional de cuenta a **Firebase Spark (Authentication + Cloud Firestore)** para evitar la pausa por inactividad de 7 días y mantener sincronizados móvil, PC1 y PC2 en tiempo real.
- Partición mensual de `diary` y `bolusRecords` en Firestore, saneamiento de campos `undefined` y marcas de tiempo de servidor para evitar conflictos por relojes desfasados entre dispositivos.
- Protección del seed local en equipos recién instalados para que no sobrescriba datos existentes en la nube.
- Inclusión del cambio automático de día en el Diario, mejoras al lector de etiquetas/empaques con IA y la sección **Estadísticas** en el paquete de escritorio.
- Corrección en el exportador de escritorio (`--clear`) para garantizar que las variables de configuración vigentes se incluyan en cada compilación.

## Conservación de datos

CalApp 1.0.3 conserva el mismo identificador de aplicación, perfil local y claves de almacenamiento de las versiones 1.0.0, 1.0.1 y 1.0.2. Instalar la actualización sobre una versión anterior no elimina el diario, el catálogo, el perfil T1D, el tema ni los registros de bolo existentes.

*Nota de sincronización:* al actualizar desde una versión que usaba Supabase, entra a **Ajustes → Cuenta y Sincronización**, crea tu cuenta en Firebase desde el dispositivo que tenga los datos más recientes para subirlos inicialmente, e inicia sesión con esa misma cuenta en los demás equipos.

La actualización automática descarga únicamente los artefactos adjuntos a las publicaciones estables. El instalador continúa sin firma digital, por lo que Windows puede mostrar una advertencia de SmartScreen.

CalApp es una herramienta personal de registro. No sustituye atención médica ni las alarmas oficiales del sensor.
