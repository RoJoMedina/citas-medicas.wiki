
## Requisitos Previos
Para ejecutar el sistema necesitas tener instalado:
- **Java 11 o superior**.
- Un terminal o consola de comandos.

## Instalación y Ejecución

### Clonar el repositorio:
git clone https://github.com/TU-USUARIO/citas-medicas.git

cd citas-medicas
### Compilar el codigo 
javac -d out src/*.java
### Generar el JAR ejecutable
jar cvfm SistemaCitas.jar manifest.txt -C out .
### Ejecutar el programa
java -jar SistemaCitas.jar

## Uso del Programa
### ** 1. Al iniciar, el sistema pedirá usuario y contraseña de administrador.
### ** 2. Una vez dentro, el menú permitirá:
Registrar doctores.
Registrar pacientes.
Crear citas médicas.
Salir del programa.
### ** 3. Los datos ingresados se almacenan automáticamente en archivos CSV dentro de db/.
### ** 4. Seguridad (Control de Acceso)**  
📌 **Título:** `Seguridad`  
📌 **Contenido:**
```md
# Seguridad y Control de Acceso

## 🔹 Control de Acceso mediante Administradores
El sistema implementa un control de acceso para garantizar que solo usuarios autorizados puedan acceder.

### ¿Cómo funciona?
- Al iniciar el programa, se solicita **usuario y contraseña**.
- Solo los administradores registrados pueden ingresar.
- Si las credenciales son incorrectas, el sistema pedirá intentar de nuevo.

### Usuario predeterminado:
| Usuario   | Contraseña |
|-----------|------------|
| admin     | 1234       |




