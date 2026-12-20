# Kata 3 - Manejo de JSON y Arquitectura Hexagonal (Iteración 3: Rick and Morty + Descarga de Imágenes)

> **Nota de rama:** Esta rama (`iteration-3`) corresponde a la **tercera iteración** de práctica deliberada. Para ver el resumen general de todas las iteraciones, consulta la rama [`master`](../../tree/master).

## Objetivo de la Entrega
Construir una aplicación capaz de consumir la API pública de **Rick and Morty** en formato JSON (`https://rickandmortyapi.com/api/character`), transformar y validar los datos hacia un modelo de dominio fuertemente tipado (`Character`), generar un nuevo reporte estructurado en formato JSON (`characters_report.json`) con metadatos calculados, y descargar dinámicamente las imágenes de los personajes en disco local. Todo el desarrollo se rige bajo los principios de la Arquitectura Hexagonal, logrando un desacoplamiento total entre la lógica de negocio y las herramientas de entrada/salida (I/O).

## Vídeo Explicativo
- **Enlace al vídeo principal (YouTube):** https://youtu.be/PWiLVXCVHrQ (duración aproximada: 4:24)
- **Anexo (Actualización nueva rúbrica):** https://youtu.be/S8w94_ZZpqc

## Entorno y Requisitos
- **JDK:** Java 21+ (probado con Oracle JDK 23.0.1) | **Gestor:** Maven | **IDE:** IntelliJ IDEA
- **Librerías Nativas:**
    - `java.net.http.HttpClient` y `java.net.http.HttpRequest` con `timeout` configurable y validación de código de estado HTTP antes de deserializar.
    - `java.nio.file` para el almacenamiento local de archivos binarios (imágenes) descargados desde URL.
- **Dependencias Externas:**
    - `Gson` 2.10.1 (Google) para la serialización y deserialización de archivos JSON en **UTF-8**, implementando `GsonBuilder` con `setPrettyPrinting` para un formateo de salida legible.
    - `JUnit Jupiter` 5.10.2 (`scope: test`) para pruebas de integración con servidor HTTP local (`com.sun.net.httpserver.HttpServer`).

## Qué se implementa en esta Iteración
En esta **Iteración 3** se replica la Arquitectura Hexagonal desde cero sobre el **dominio de personajes de Rick and Morty**, añadiendo un puerto y adaptador adicional para descarga de binarios:
- **Consumo de API paginada:** `ApiCharacterReader` consulta la API de Rick and Morty, deserializa el objeto raíz (`ApiResponseDto`) y mapea `results` (`CharacterDto`) al modelo de dominio `Character`.
- **Escritura de reporte JSON en UTF-8:** `JsonCharacterWriter` genera los metadatos (`totalCharacters`, `generatedAt`, `apiSource`) y escribe `characters_report.json`.
- **Descarga dinámica de imágenes (`ImageDownloader`):** `NativeImageDownloader` descarga mediante `HttpClient` / `java.nio` las imágenes de cada personaje y las guarda localmente en la carpeta `photos/`.

## Estructura del Proyecto (Arquitectura Hexagonal)
El código se organiza bajo el paquete `software.ulpgc.katas`, aplicando una separación estricta de responsabilidades:

- **Paquete `domain.model` (El Núcleo):** Entidad inmutable `Character`, aislada de cualquier tecnología externa.
- **Paquete `ports` (Los Contratos):** Interfaces `CharacterReader`, `CharacterWriter` e `ImageDownloader` que definen qué operaciones de entrada, salida y descarga necesita el dominio sin especificar cómo se hacen.
- **Paquete `adapters` (La Infraestructura):**
  - `ApiCharacterReader`, `ApiResponseDto`, `CharacterDto`: Consumen la API remota y transforman los DTOs al modelo `Character`.
  - `JsonCharacterWriter`: Genera metadatos dinámicamente y escribe `characters_report.json` en **UTF-8**.
  - `NativeImageDownloader`: Descarga y almacena en disco (`photos/`) las imágenes de los personajes.
- **Clase Principal (`Main`):** Punto de ensamblaje que actúa como inyector de dependencias, orquestando lectura, escritura JSON y descarga de imágenes.

## Flujo Git y Proceso de Desarrollo
- **Ramas base:** Uso de rama principal `master` y rama de desarrollo `develop`.
- **Desarrollo iterativo:** El código se construyó de adentro hacia afuera mediante commits atómicos y descriptivos. Primero se implementó el Dominio (`Character`) y los Puertos; luego el Adaptador de lectura (`ApiCharacterReader`) y su ensamblaje; y finalmente el escritor JSON (`JsonCharacterWriter`), el descargador de imágenes (`NativeImageDownloader`) y los tests de integración.
- **Integración:** Las funcionalidades se unificaron asegurando la estabilidad del sistema y manteniendo esta iteración aislada en `iteration-3`.

## Ejecución Rápida y Verificación

### Compilar y ejecutar tests (verificación automatizada)
```bash
mvn test
```
La suite (`ApiCharacterReaderAndWriterIntegrationTest`) levanta un servidor HTTP local en `127.0.0.1` y verifica:
- Respuesta `200 OK` conocida -> escritura en **UTF-8** y comprobación de los personajes y metadatos generados.
- Error HTTP (`404`) detectado antes de deserializar (`IllegalStateException`).
- Respuesta JSON inválida (`JsonSyntaxException`).
- Tiempo de espera agotado (`HttpTimeoutException`) y fallo de conexión ante puerto cerrado (`IOException`).

### Compilar y ejecutar por CLI
```bash
mvn compile
mvn exec:java -Dexec.mainClass="software.ulpgc.katas.Main"
```

### Contrato del servicio y ejemplo JSON (`iteration-3`)

**Entrada (`GET https://rickandmortyapi.com/api/character`):**
```json
{
  "results": [
    { "id": 1, "name": "Rick Sánchez", "species": "Human", "image": "https://example.com/rick.jpg" }
  ]
}
```

**Salida generada (`characters_report.json`, UTF-8):**
```json
{
  "metadata": {
    "totalCharacters": 1,
    "generatedAt": "2026-11-18",
    "apiSource": "Rick and Morty API"
  },
  "characters": [
    {
      "id": 1,
      "name": "Rick Sánchez",
      "species": "Human",
      "imageUrl": "https://example.com/rick.jpg"
    }
  ]
}
```

### Ejecución desde IntelliJ IDEA
1. Clonar el repositorio y abrir en IntelliJ IDEA.
2. Cambiar a esta rama (`git checkout iteration-3`).
3. Esperar a que el IDE indexe y Maven descargue las dependencias (`Gson` y `JUnit 5`) especificadas en el `pom.xml`.
4. Navegar a la clase `Main` y ejecutar la aplicación (`Shift + F10`), o ejecutar los tests en `src/test/java`.
5. Verificar la creación de los artefactos en el directorio raíz del proyecto:
   - El archivo JSON estructurado y formateado `characters_report.json`.
   - La carpeta `photos/` con las imágenes descargadas de los personajes.