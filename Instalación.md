> **Archivado.** El manual actual (v1.6) está en el [sitio](https://jaminsmoke.github.io/PersonalComander/manual/).

# Instalación

## Requisitos

- **Android 7.0+** (API 24)
- Tablet recomendada para el board de mesas (aunque funciona en móvil)
- Para sincronizar con TPV: red local con el servidor del TPV

## Instalar el APK

1. Descarga la última versión desde [Releases](https://github.com/jaminsmoke/PersonalComander/releases/latest) (fichero `.apk`).
2. Copia el APK al dispositivo o descárgalo directamente.
3. Toca el fichero APK y acepta la instalación de orígenes desconocidos si te lo pide.
4. Abre **Personal Comander**.

## Primer arranque

En el primer arranque la app crea automáticamente un **menú de demostración** y un **plano de mesas por defecto**, para que puedas explorar todas las pantallas desde el minuto uno.

## Compilar desde código (desarrolladores)

```bash
./gradlew installDebug
```

Requiere JDK 17+ y Android SDK con `platforms;android-37`.
