# CalApp

Repositorio público de distribución de CalApp para Windows.

Versión estable actual: **1.0.4**.

[Descargar la versión más reciente](https://github.com/dt1cys/calapp/releases/latest)

## Novedades de la versión 1.0.4

- Aísla los metadatos locales de sincronización de **Firebase Spark** (`calapp.sync.meta.firebase.v1` y `calapp.sync.pending.firebase.v1`) respecto a los heredados de Supabase, corrigiendo que PC2/PC1 pudieran mostrar «Sincronizado» sin subir los datos iniciales a Firestore.
- Espera a que terminen las subidas iniciales y pendientes antes de marcar el estado como «Sincronizado».
- Nuevo botón **Subir datos de este equipo a la cuenta** en **Ajustes → Cuenta y Sincronización** para inicializar o reemplazar explícitamente la copia en Firebase desde el dispositivo con los datos más recientes.

## Conservación de datos

CalApp 1.0.4 conserva el mismo identificador de aplicación, perfil local y claves de almacenamiento de las versiones 1.0.0 a 1.0.3. Instalar la actualización no elimina el diario, el catálogo, el perfil T1D, el tema ni los registros de bolo existentes.

*Orden recomendado al actualizar:* abre primero el equipo con la información más reciente (para subir los datos a Firestore) y después abre los demás equipos.

La actualización automática descarga únicamente los artefactos adjuntos a las publicaciones estables. El instalador continúa sin firma digital, por lo que Windows puede mostrar una advertencia de SmartScreen.

CalApp es una herramienta personal de registro. No sustituye atención médica ni las alarmas oficiales del sensor.
