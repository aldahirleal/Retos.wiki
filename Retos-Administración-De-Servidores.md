0. Reto cambio de inicio por defecto:
 - Descripción: Verifica cual es el modo en que inicia tu Linux por defecto, cambia el modo y 
comprueba el cambio. Deja por defecto el modo que prefieras.
 - Objetivo: Aprender a cambiar el modo por defecto en SystemD
Como primer reto tuvimos que cambiar nuestro entorno gráfico, teníamos que pasar de interfaz gráfica a línea de consola, lo hice con los comandos que se muestran en esta imagen. Una vez hecho eso solo reinicio mi máquina para que empiece por la línea de comandos.

![Imagen de WhatsApp 2023-09-25 a las 18 32 01](https://github.com/aldahirleal/Retos/assets/113445704/d4ccbe52-247e-4b61-8d03-00df67ce3dc1)
En esta imagen se muestra mi interfaz gráfica por comandos

![Imagen de WhatsApp 2023-09-25 a las 18 32 02](https://github.com/aldahirleal/Retos/assets/113445704/28f14132-9fe8-4bfc-af58-a32c22b8e8ea)

Luego para volver a cambiar la interfaz gráfica puse los comandos que nuevamente se muestran en la imagen. Para terminar, solo es cuestión de reiniciar

![Imagen de WhatsApp 2023-09-25 a las 18 32 03](https://github.com/aldahirleal/Retos/assets/113445704/a97fb539-962e-41ac-8057-ed76b683fe94)

1. Reto del Servidor Web Personalizado:
 - Descripción: Crea un servicio para el servidor web instalado desde código fuente.
 - Objetivo: Aprender a configurar servicios personalizados en ubicaciones no estándar.
Para este reto me base en el pdf que me dio el profesor en el cual solo teníamos que ir siguiendo las instrucciones, para lograr el objetivo, en esta imagen podemos los comandos que utilice y lo que tiene que mostrar.

![Imagen de WhatsApp 2023-09-25 a las 18 32 00](https://github.com/aldahirleal/Retos/assets/113445704/54d5d717-bc5e-4000-a0c1-45eadb42265a)

2. Reto del Temporizador:
 - Descripción: Escribe un script que genere un archivo de registro con la fecha y hora actual en 
/var/log/mi-log.log. Luego, deben crear un servicio systemd para ejecutar el script y un temporizador (timer) que ejecute el servicio cada 5 minutos.
 - Objetivo: Entender cómo funcionan los temporizadores y cómo pueden ser usados para programar la ejecución de servicios.
Para este reto fue un poco tedioso para mí ya que una vez hecho mis scrips tuve problemas a la hora de ejecutarlos ya que no salia, lo que nos pedía el maestro, días después volvió a ejecutarlo y me salió como tenía que ser, a continuación, pongo imagenes con los comandos utilizados y la salida del scrip.

COMANDOS

![Imagen de WhatsApp 2023-09-26 a las 12 39 13](https://github.com/aldahirleal/Retos/assets/113445704/aaa13e2e-c998-46cc-be0b-a40315ce882f)

SALIDA

![Imagen
![Servios](https://github.com/aldahirleal/Retos/assets/113445704/032771eb-8a85-42f1-a205-16c2b7d2e3a9)
 de WhatsApp 2023-09-26 a las 12 39 08](https://github.com/aldahirleal/Retos/assets/113445704/38dd4b8f-467c-4bc4-be64-8340102c36a5)

3. Reto del Servicio Dependiente:
 - Descripción: Configura dos servicios: servicioA y servicioB. servicioB no debe poder iniciar a menos que servicioA esté en funcionamiento.
 - Objetivo: Aprender sobre las dependencias entre servicios y cómo configurarlas usando directivas como Requires, After, entre otras.

Para este reto cree dos scrips dentro de /etc/system/sytemd para el funcionamiento requerido acontinuacion pongo captura de los scrips creados en el directorio.

![imagen](https://github.com/aldahirleal/Retos/assets/113445704/f7a68feb-a2da-42a6-91bc-9c014e41a6ac)
 
Salida de los scrip usando cat y la ruta donde esta mi scrip

![imagen](https://github.com/aldahirleal/Retos/assets/113445704/c5e866d9-cc67-4f3c-8d17-09c4c0bb22ab)

4. Reto de la Restricción de Recursos:
 - Descripción: Configurar un servicio que inicie un proceso que consuma una gran cantidad de CPU 
(por ejemplo, un bucle infinito en Python o Bash). Luego, debes limitar el uso de CPU de ese servicio 
al 10% utilizando systemd.
 - Objetivo: Aprender a gestionar y restringir los recursos (como CPU, memoria) que un servicio 
puede usar.

Para este trabajo hice 2 scrips, uno donde esta mi servicio de cpu.servicio, y otro donde está mi ejecutable, que al final lo que hice en vez de ejecutar mi scrip desde el sistema operativo, lo ejecuté desde el scrips de cpu.servicio como se muestra a continuación.

![Imagen de WhatsApp 2023-09-28 a las 10 27 42](https://github.com/aldahirleal/Retos/assets/113445704/edce6134-d0fc-4c97-a5b4-30f81590f11a)

Esta es mi salida una vez reiniciando y ejecutando mi servicio
![Imagen de WhatsApp 2023-09-28 a las 10 56 51](https://github.com/aldahirleal/Retos/assets/113445704/2638623c-2154-485e-9386-1f0c8eee1542)

5. Reto del Análisis de Fallos:
- Descripción: Se tiene el siguiente archivo de servicio:
Para este último scrip fue algo tedioso ya que era encontrar el error que tenía el scrip, para que esto lo que hice fue agarrar el servicio que nos dio el maestro que acontinuacion se ve

[Unit]
Description=Servicio que envia correo

[Service]
ExecStart=/usr/local/enviarCorreo.sh

[Install]
WantedBy=multi-user.target

este fue mi servidor con el puedo inicializar y enviar el email, también ocupe este otro script que era el que enviaba el correo al usuario pato
![Imagen de WhatsApp 2023-09-29 a las 16 09 41](https://github.com/aldahirleal/Retos/assets/113445704/e221b34c-65bf-4c78-b511-4d19088666f1)
 
Las salidas que nos tenían que dar eran las siguientes:
Para esto lo que hice fue parar mi servidor, reiniciarlo y prenderlo como se muestra a continuación

![Imagen de WhatsApp 2023-09-29 a las 16 09 41](https://github.com/aldahirleal/Retos/assets/113445704/519f267b-36d4-47e3-ba8a-90ac7393086d)


Esto era en nuestro usuario pato 

![Imagen de WhatsApp 2023-09-29 a las 16 15 45](https://github.com/aldahirleal/Retos/assets/113445704/c4c902f3-9042-4c20-b236-4ab96f2b0e54)
 
Y esta otra que ya se había enviado

![Imagen de WhatsApp 2023-09-29 a las 16 16 46](https://github.com/aldahirleal/Retos/assets/113445704/cc97bf84-1093-4b44-ae3f-202a4ad82d9b)

Los errores que tenían era que no tenia instalado sendmail, por lo cual no podía ejecutarlo y que no existía el archivo de texto /etc/mensaje.txt, asi es como se pudo resolver este scrip.
