# MateMéxico

Aplicación Android educativa para aprender matemáticas mediante un juego adaptado al currículo mexicano. Incluye desafíos cronometrados, medallas y un modo cooperativo regional.

## Descargar

Puedes descargar el instalador Android desde [`app/MateMexico-Instalador.apk`](app/MateMexico-Instalador.apk). Para instalarlo, descarga el archivo en tu dispositivo Android y ábrelo; quizá debas permitir la instalación desde esa fuente.

## Tecnologías

- Kotlin y Jetpack Compose
- Gradle Kotlin DSL
- Firebase (incluidos Firestore y autenticación en la configuración del proyecto)
- Gemini AI

## Requisitos para desarrollo

- Android Studio con soporte para Android Gradle Plugin del proyecto
- JDK 11 o compatible con la versión de Gradle configurada
- Android SDK 36

## Ejecutar el proyecto

1. Clona el repositorio y ábrelo en Android Studio:

   ```bash
   git clone https://github.com/Raul012-master/matemexico.git
   cd matemexico
   ```

2. Configura los servicios de Firebase que utilice tu entorno. Si corresponde, coloca el archivo `google-services.json` en el módulo `app`.
3. Sincroniza Gradle y ejecuta la configuración `app` en un emulador o dispositivo Android (API 24 o superior).

Para compilar desde la terminal:

```bash
./gradlew assembleDebug
```

En Windows, usa `gradlew.bat assembleDebug`.

## Configuración de Gemini

El proyecto incluye `.env.example` como plantilla para la clave de Gemini. Para desarrollo local, crea un archivo `.env` a partir de esa plantilla, añade tu clave y no la publiques ni la incluyas en el control de versiones. La plantilla explica cómo habilitar `GEMINI_API_KEY`.

## Licencia

No se especifica una licencia en este repositorio. Contacta al autor antes de reutilizar o distribuir el código.
