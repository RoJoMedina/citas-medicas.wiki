# Proyecto: Estructura del Código

## Diagrama de Clases  
El programa sigue el paradigma de Programación Orientada a Objetos (POO).  
Las clases principales del sistema son:

1. **Administrador** → Control de acceso mediante usuario y contraseña.
2. **Usuario (abstracta)** → Clase base para Doctor y Paciente.
3. **Doctor** → Hereda de Usuario, con especialidad incluida.
4. **Paciente** → Hereda de Usuario.
5. **Cita** → Representa una cita médica y permite asignar doctor y paciente.
6. **GestorCitas** → Administra el registro y almacenamiento de doctores, pacientes y citas.
7. **SistemaCitas (Main)** → Punto de entrada del programa con el menú interactivo.

![image](https://github.com/user-attachments/assets/148dbbc7-8446-422c-aa0f-ab0377f45f70)

## Diagrama de Flujo del Programa
El flujo del programa se basa en un menú interactivo donde el usuario puede:
1. Iniciar sesión con usuario y contraseña.
2. Elegir una opción del menú (Registrar Doctor, Registrar Paciente, Crear Cita, Salir).
3. Ingresar los datos requeridos para cada opción.
4. Guardar los datos en archivos CSV dentro de la carpeta `db/`.

![image](https://github.com/user-attachments/assets/06f4c359-e2b6-4789-b264-6ca163151645)