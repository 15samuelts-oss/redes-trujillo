# CLAUDE.md · redes-trujillo

Panel web de puntos de carga eléctrica: API REST en Java puro + frontend HTML/CSS/JS nativo. Datos simulados en memoria.

## Stack y versiones
- Java 8+ (solo JDK: `com.sun.net.httpserver`). Comprobado con OpenJDK 21. Sin Maven/Gradle.
- Frontend sin build ni dependencias: HTML, CSS, JS (Fetch API).

## Comandos (desde la raíz)
- Compilar: `javac -d out Arquitectura/src/*.java`
- Ejecutar: `java -cp out Arquitectura.src.main` → API en `http://localhost:8080/api/estaciones`
- Frontend: abrir `Arquitectura/web/index.html` con el servidor arrancado.
- No hay tests, lint ni CI.

## Estructura
- `Arquitectura/src/`: paquete `Arquitectura.src`. `main.java` (entrada y datos de ejemplo), `ServidorApi.java` (GET/POST + CORS), `SerializadorJson.java`, modelo (`Estacion`, `PuntoCarga`, `EstadoPuntoCarga`).
- `Arquitectura/web/`: `index.html` (perfil, usa `portal.css`), `dashboard.html` (usa `main.css` + `dashboard.css`), `js/app.js`.
- La URL de la API está fija en `js/app.js` (`API_URL`) y el puerto en `main.java` (`PUERTO_SERVIDOR`): si cambias uno, cambia el otro.

## Convenciones
- Código, comentarios y README en español.
- Conventional Commits; cambios por rama + PR.
- JSON hecho a mano (serializar y parsear): el parser de `ServidorApi.extraerValorJson` espera `"clave":"valor"` sin espacios, como lo envía `JSON.stringify`.

## No tocar sin consultar
- Mover carpetas o renombrar el paquete/clase `main` (rompe el comando de ejecución y las rutas del frontend).

## Decisiones
- Repo público. Licencia: pendiente de que Samuel decida (no saber si es práctica de clase o proyecto propio).
- `.gitignore` basado en la plantilla oficial Java de github/gitignore + IDEs y SO.

## Mejoras conocidas (no hechas)
- Clase `main` en minúscula (convención Java: `Main`) y paquete `Arquitectura.src` poco idiomático.
- `app.js` inserta datos con `innerHTML` sin escapar; `SerializadorJson` no escapa comillas.
- El perfil elegido en `index.html` no se usa en el panel.
