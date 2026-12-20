# Kata 3 - Manejo de JSON y Arquitectura Hexagonal (Iteración 2: Directorio Corporativo)

> **Nota de rama:** Esta rama (`iteration-2`) corresponde a la **segunda iteración** de práctica deliberada. Para ver el resumen general de todas las iteraciones, consulta la rama [`master`](../../tree/master).

## Objetivo de la Entrega
Construir una aplicación capaz de consumir una API REST de **usuarios** en formato JSON (`https://jsonplaceholder.typicode.com/users`), transformar y validar los datos hacia un modelo de dominio fuertemente tipado (`User`), aplicar reglas de negocio declarativas (`CorporateDirectoryTransformer`), y generar un nuevo reporte estructurado en formato JSON (`corporate_directory.json`) con metadatos calculados. Todo el desarrollo se rige bajo los principios de la Arquitectura Hexagonal, logrando un desacoplamiento total entre la lógica de negocio y las herramientas de entrada/salida (I/O).

## Vídeo Explicativo
- **Enlace al vídeo principal (YouTube):** https://youtu.be/PWiLVXCVHrQ (duración aproximada: 4:24)
- **Anexo (Actualización nueva rúbrica):** https://youtu.be/S8w94_ZZpqc

## Entorno y Requisitos
- **JDK:** Java 21+ (probado con Oracle JDK 23.0.1) | **Gestor:** Maven | **IDE:** IntelliJ IDEA
- **Librerías Nativas:** Uso de `java.net.http.HttpClient` y `java.net.http.HttpRequest` con `timeout` configurable y validación de código de estado HTTP antes de deserializar.
- **Dependencias Externas:**
    - `Gson` 2.10.1 (Google) para la serialización y deserialización de archivos JSON en **UTF-8**, implementando `GsonBuilder` con `setPrettyPrinting` para un formateo de salida legible.
    - `JUnit Jupiter` 5.10.2 (`scope: test`) para pruebas unitarias y de integración con servidor HTTP local (`com.sun.net.httpserver.HttpServer`).

## Qué se implementa en esta Iteración
En esta **Iteración 2** se replica la Arquitectura Hexagonal desde cero sobre el **dominio de Usuarios y Directorio Corporativo**:
- **Consumo de API REST externa:** `ApiUserReader` consulta el endpoint de usuarios, valida el código de estado HTTP y deserializa el JSON mediante `UserDto`.
- **Transformación de dominio separada del escritor:** `CorporateDirectoryTransformer` filtra usuarios sin correo electrónico válido, los ordena por `id` y construye `CorporateDirectoryReport` junto con `DirectoryMetadata` (total de usuarios, fecha del reporte y propósito).
- **Escritura estructurada en UTF-8:** `JsonCorporateDirectoryWriter` serializa el reporte final en `corporate_directory.json`.

## Estructura del Proyecto (Arquitectura Hexagonal)
El código se organiza bajo el paquete `software.ulpgc.katas`, aplicando una separación estricta de responsabilidades:

- **Paquete `domain.model` (El Núcleo):** Entidades inmutables aisladas de cualquier tecnología externa: `User`, `DirectoryMetadata` y `CorporateDirectoryReport`.
- **Paquete `domain.service` (Lógica de Dominio):** `CorporateDirectoryTransformer`, encargado de filtrar, ordenar y ensamblar el reporte corporativo con su fecha de generación.
- **Paquete `ports` (Los Contratos):** Interfaces `UserReader` y `UserWriter` que definen qué operaciones de entrada y salida necesita el dominio sin especificar cómo se realizan.
- **Paquete `adapters` (La Infraestructura):**
  - `ApiUserReader` y `UserDto`: Consumen la API REST y mapean los DTOs al modelo de dominio `User`.
  - `JsonCorporateDirectoryWriter`: Escribe el reporte `CorporateDirectoryReport` en disco en formato JSON (**UTF-8**).
- **Clase Principal (`Main`):** Punto de ensamblaje que actúa como inyector de dependencias, orquestando lector, transformador y escritor.

## Flujo Git y Proceso de Desarrollo
- **Ramas base:** Uso de rama principal `master` y rama de desarrollo `develop`.
- **Desarrollo iterativo:** El código se construyó de adentro hacia afuera mediante commits atómicos y descriptivos. Primero se implementó el Dominio y los Puertos; luego el Adaptador de lectura (`ApiUserReader`), el transformador de dominio (`CorporateDirectoryTransformer`) y su ensamblaje; y finalmente el escritor JSON (`JsonCorporateDirectoryWriter`) junto con los tests unitarios y de integración.
- **Integración:** Las ramas base reflejan la evolución principal, manteniendo esta iteración aislada en `iteration-2`.

## Ejecución Rápida y Verificación

### Compilar y ejecutar tests (verificación automatizada)
```bash
mvn test
```
La suite (`CorporateDirectoryTransformerTest` y `ApiUserReaderAndWriterIntegrationTest`) verifica:
- Filtrado de usuarios sin email, ordenación por `id` y cálculo de metadatos con fecha controlada.
- Respuesta `200 OK` conocida -> escritura en **UTF-8** y comparación exacta del JSON generado frente al esperado.
- Error HTTP (`404`) detectado antes de deserializar (`IllegalStateException`), JSON inválido (`JsonSyntaxException`), timeout (`HttpTimeoutException`) y fallo de conexión ante puerto cerrado (`IOException`).

### Compilar y ejecutar por CLI
```bash
mvn compile
mvn exec:java -Dexec.mainClass="software.ulpgc.katas.Main"
```

### Contrato del servicio y ejemplo JSON (`iteration-2`)

**Entrada (`GET https://jsonplaceholder.typicode.com/users`):**
```json
[
  { "id": 1, "name": "Leanne Graham", "username": "Bret", "email": "Sincere@april.biz" }
]
```

**Salida generada (`corporate_directory.json`, UTF-8):**
```json
{
  "metadata": {
    "totalUsers": 1,
    "reportDate": "2026-10-22",
    "purpose": "Corporate Directory Report"
  },
  "users": [
    {
      "id": 1,
      "name": "Leanne Graham",
      "username": "Bret",
      "email": "Sincere@april.biz"
    }
  ]
}
```

### Ejecución desde IntelliJ IDEA
1. Clonar el repositorio y abrir en IntelliJ IDEA.
2. Cambiar a esta rama (`git checkout iteration-2`).
3. Esperar a que el IDE indexe y Maven descargue las dependencias (`Gson` y `JUnit 5`) especificadas en el `pom.xml`.
4. Navegar a la clase `Main` y ejecutar la aplicación (`Shift + F10`), o ejecutar los tests en `src/test/java`.
5. Verificar la creación del archivo JSON estructurado y formateado `corporate_directory.json` en el directorio raíz del proyecto.