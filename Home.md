Welcome to the Evidencia-Java wiki!

Acerca de: Sistema de administración de citas para un consultorio clínico. <br>
Proyecto:  <br>
Diagrama de flujo <br>
![image](https://user-images.githubusercontent.com/80357831/110533788-f61d9f00-80e3-11eb-9ac4-e05594f850f8.png)

Clases <br>
<ul>
<li>PatientBook.java</li>
<ul>
<li>Guardar y traer todos los pacientes de la clínica</li>
<li>Método Save guarda los datos dados con excepción de que la llave venga vacía</li>
<li>Método load es como un refresh del patient.txt</li>
<li>Método check revisa que no exista ya un paciente con el mismo número</li>
</ul>
<li>DoctorBook.java</li>
<ul>
<li>Guardar y traer todos los doctores de la clínica</li>
<li>Método Save guarda los datos dados con excepción de que la llave venga vacía</li>
<li>Método load es como un refresh del doctor.txt</li>
<li>Método check revisa que no exista ya un doctor con el mismo nombre</li>
</ul>
<li>AppointmentBook.java</li>
<ul>
<li>Guardar las citas con fecha, paciente, doctor y especialidad</li>
<li>Método Save guarda los datos dados con excepción de que la llave venga vacía</li>
<li>Método load es como un refresh del appointment.txt</li>
<li>Método check revisa que la fecha de la cita no esté ya ocupada</li>
</ul>
<li>Main.java</li>
<ul>
<li>Imprime el menú y llama a los métodos según lo que elija el usuario</li>
</ul>
</ul>
Las variables principales son: doctor, speciality, patient, phone, date y check<br>

Guías: pasos para configurar, ejecutar el programa, y crear un JAR ejecutable desde el código almacenado en el repositorio. <br>
<ul>
<li>Instalar Java</li>
<ul>
<li> Manual de instalación de Java: https://docs.google.com/document/d/1a_5cFYCoUVRwokylZmxGQQQE0ZABFVx4op4N4jOzIeI/edit?usp=sharing </li>
</ul>
<li>Instalar IDE IntelliJ </li>
<ul>
<li>Manual de instalación de IntelliJ: https://docs.google.com/document/d/1x7_QVlcAhJDrhAVcjZ3K1K90Oriyiuo5m8J9Rv60EO0/edit?usp=sharing</li>
</ul>
<li>Instalar Github</li>
<ul>
<li> Manual de instalación y uso de Gitjub: https://docs.google.com/document/d/1F2vA7pMqfBeVqs5k9bMVivH-x4kEJzMRMx4IQwvIs6Y/edit?usp=sharing</li>
</ul>
</ul>

Uso del programa<br>
<ul>
<li> Crear un proyecto de java en IntelliJ</li>
<li> Copiar el HTTPS del repositorio </li>
``` basj 
# 3. En la terminar del proyecto escribir 
$ git clone --HTTPS--
# 4. Correr proyecto
```


