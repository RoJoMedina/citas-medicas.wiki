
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

