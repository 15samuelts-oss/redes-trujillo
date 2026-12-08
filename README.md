# ⚡ Redes Trujillo · Gestión de puntos de carga

Panel web para consultar y cambiar el estado de los puntos de carga de una red de estaciones eléctricas. El backend es una API REST escrita en Java puro (sin frameworks) y el frontend es HTML, CSS y JavaScript nativo.

> Proyecto de demostración: los datos son simulados y se guardan en memoria.

## Características

- **API REST en Java** con el `HttpServer` incluido en el JDK, sin dependencias externas.
  - `GET /api/estaciones`: devuelve las estaciones y sus puntos de carga en JSON.
  - `POST /api/estaciones`: cambia el estado de un punto de carga (`{"id": "PC-A1", "estado": "OCUPADO"}`).
- **Serializador JSON propio** (`SerializadorJson`) y modelo de dominio con estados tipados (`EstadoPuntoCarga`: `DISPONIBLE`, `OCUPADO`, `MANTENIMIENTO`, `FUERA_DE_LINEA`).
- **Pantalla de acceso** (`index.html`) para elegir perfil: personal corporativo o cliente. El perfil se guarda en `sessionStorage`; de momento el panel muestra lo mismo a ambos.
- **Panel de control** (`dashboard.html`) que pinta cada estación como una tarjeta y permite alternar un punto entre `DISPONIBLE` y `OCUPADO` con un clic.
- Indicador de conexión con el backend.

## Capturas

[COMPLETAR: capturas de `index.html` y `dashboard.html`]

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Java 8+ (`com.sun.net.httpserver.HttpServer`) |
| Frontend | HTML5, CSS3 (Grid, variables CSS), JavaScript (Fetch API) |

## Requisitos

- JDK 8 o superior (probado con OpenJDK 21).
- Un navegador moderno.

## Instalación y uso

Desde la raíz del repositorio:

```bash
# Compilar el backend
javac -d out Arquitectura/src/*.java

# Arrancar la API en http://localhost:8080/api/estaciones
java -cp out Arquitectura.src.main
```

Con el servidor en marcha, abre `Arquitectura/web/index.html` en el navegador, elige un perfil y entrarás en el panel.

Para probar la API sin el frontend:

```bash
curl http://localhost:8080/api/estaciones
curl -X POST -d '{"id":"PC-A1","estado":"OCUPADO"}' http://localhost:8080/api/estaciones
```

## Estructura

```plaintext
redes-trujillo/
├── Arquitectura/
│   ├── src/                     # Backend Java (paquete Arquitectura.src)
│   │   ├── main.java            # Punto de entrada: crea la red simulada y arranca el servidor
│   │   ├── ServidorApi.java     # Servidor HTTP y endpoint /api/estaciones (GET, POST, CORS)
│   │   ├── SerializadorJson.java
│   │   ├── Estacion.java
│   │   ├── PuntoCarga.java
│   │   └── EstadoPuntoCarga.java
│   └── web/                     # Frontend
│       ├── index.html           # Selección de perfil
│       ├── dashboard.html       # Panel de control
│       ├── css/                 # portal.css, main.css, dashboard.css
│       └── js/app.js            # Consumo de la API y renderizado
├── .gitignore
└── README.md
```

## Estado

[COMPLETAR: en desarrollo / terminado]. Los datos viven en memoria y se pierden al reiniciar el servidor.

## Licencia

Distribuido bajo licencia [MIT](LICENSE).

## Autor

Samuel Trujillo · [@15samuelts-oss](https://github.com/15samuelts-oss)
