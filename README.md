# ASE251S3 - Diego Centeno - Backend

## Descripción del Proyecto

Este proyecto es una aplicación web backend desarrollada con **Spring Boot 3.5.11** y **Java 17**. Se trata de una API REST básica que implementa un endpoint "Hola Mundo" como demostración para la actividad ASE251S3.

## Estructura del Proyecto

```
src/
├── main/
│   ├── java/
│   │   └── vallegrande/edu/pe/demo/
│   │       ├── DiegoCentenoVivasApplication.java  # Clase principal de Spring Boot
│   │       └── HolaMundoController.java           # Controlador REST
│   └── resources/
│       └── application.properties                 # Configuración de la aplicación
└── test/
    └── java/
        └── vallegrande/edu/pe/demo/
            └── DiegoCentenoVivasApplicationTests.java  # Tests unitarios
```

## Tecnologías Utilizadas

- **Java 17**: Lenguaje de programación
- **Spring Boot 3.5.11**: Framework para el desarrollo de aplicaciones Java
- **Maven**: Herramienta de gestión de dependencias y construcción
- **Spring Web**: Para crear APIs REST

## Endpoint Disponible

### GET /hola
Retorna un saludo en español.

**Respuesta:**
```
¡Hola Mundo!
```

## Pasos Seguidos para esta Actividad

### 1. Configuración del Entorno de Desarrollo
- Se utilizó un entorno de desarrollo con Java 17 instalado
- Se configuró Maven para la gestión de dependencias
- Se utilizó VS Code como editor de código

### 2. Creación del Proyecto Spring Boot
- Se generó un proyecto Spring Boot con las siguientes características:
  - **Group ID**: `vallegrande.edu.pe`
  - **Artifact ID**: `demo`
  - **Nombre**: Diego centeno vivas
  - **Descripción**: mi primer hola mundo con spring boot
  - **Versión de Java**: 17
  - **Versión de Spring Boot**: 3.5.11

### 3. Implementación del Controlador
- Se creó la clase `HolaMundoController.java` con:
  - Anotación `@RestController` para definirlo como un controlador REST
  - Método `holaMundo()` con anotación `@GetMapping("/hola")`
  - Retorno del mensaje "¡Hola Mundo!"

### 4. Configuración de la Clase Principal
- Se mantuvo la clase principal `DiegoCentenoVivasApplication.java` generada automáticamente
- Esta clase contiene la anotación `@SpringBootApplication` y el método `main`

### 5. Configuración de Dependencias (pom.xml)
- **spring-boot-starter-web**: Para habilitar las capacidades web y REST
- **spring-boot-starter-test**: Para las pruebas unitarias
- **spring-boot-maven-plugin**: Para facilitar la construcción y ejecución de la aplicación

### 6. Testing
- Se mantuvo la clase de test generada automáticamente `DiegoCentenoVivasApplicationTests.java`
- Esta clase verifica que el contexto de la aplicación se carga correctamente

### 7. Configuración del Repositorio
- Se configuró el repositorio de GitHub: `https://github.com/diegoECV/ase251s3_DiegoCenteno_be.git`
- Se realizó el commit inicial con todo el código fuente
- Se subió el proyecto completo al repositorio remoto

## Instrucciones para Ejecutar el Proyecto

### Prerrequisitos
- Java 17 o superior
- Maven 3.6 o superior

### Pasos para ejecutar:

1. **Clonar el repositorio:**
```bash
git clone https://github.com/diegoECV/ase251s3_DiegoCenteno_be.git
cd ase251s3_DiegoCenteno_be
```

2. **Compilar el proyecto:**
```bash
mvn clean compile
```

3. **Ejecutar la aplicación:**
```bash
mvn spring-boot:run
```

O alternativamente:
```bash
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

4. **Probar la aplicación:**
Abrir el navegador y acceder a: `http://localhost:8080/hola`

### Ejecutar con Maven Wrapper (recomendado):
```bash
./mvnw spring-boot:run    # En Linux/Mac
mvnw.cmd spring-boot:run  # En Windows
```

## Estructura de Paquetes

- **Package base**: `vallegrande.edu.pe.demo`
- **Controladores**: Ubicados en el package principal
- **Aplicación principal**: `DiegoCentenoVivasApplication.java`

## Autor

**Diego Centeno Vivas**  
Actividad ASE251S3 - Marzo 2026

## Repositorio

🔗 [https://github.com/diegoECV/ase251s3_DiegoCenteno_be.git](https://github.com/diegoECV/ase251s3_DiegoCenteno_be.git)