# Conmutacion y Teletrafico 

Para el taller de conmutacion y teletrafico empezaremos por la primera parte la cual sera instalar docker 

<img width="858" height="329" alt="Captura desde 2026-03-09 14-49-25" src="https://github.com/user-attachments/assets/c536bce8-9879-4379-92cc-c2f68a39e173" />

<img width="1364" height="149" alt="Captura desde 2026-03-09 14-52-12" src="https://github.com/user-attachments/assets/7ae7bc97-77d7-47e7-8702-06ad97a9e6f5" />

lo haremos por medio del comando anterior 
<img width="774" height="181" alt="Captura desde 2026-03-09 14-54-28" src="https://github.com/user-attachments/assets/8a0b2fa6-874f-47cd-adc5-bdc9739c00bc" />

realizamos la prueba con el comando de ejecucion del siguiente contenedor

<img width="1364" height="716" alt="Captura desde 2026-03-09 14-52-47" src="https://github.com/user-attachments/assets/c79b62f2-e7d7-4371-a0c6-d4912d05baca" />

Luego procedemos a instalar los complementos para el contenedor que crearemos 

<img width="675" height="360" alt="Captura desde 2026-03-09 14-57-22" src="https://github.com/user-attachments/assets/771c004b-15d1-408b-874d-b4f4997b057c" />

<img width="675" height="360" alt="Captura desde 2026-03-09 14-58-03" src="https://github.com/user-attachments/assets/f5929dc6-f049-44da-85e3-9389adb4032e" />

el cual nos indicara el resultado de esta forma 
<img width="675" height="118" alt="Captura desde 2026-03-09 14-59-17" src="https://github.com/user-attachments/assets/e05162a1-c2fb-4090-b10e-52d96033446d" />
luego instalamos algunos complementos adicionales 

Realizamos la creación del dockerfile

<img width="732" height="205" alt="Captura desde 2026-03-09 15-01-21" src="https://github.com/user-attachments/assets/7a3a8dfb-67fb-4ae8-b4e6-4b810a6bb88b" />

y tambien el docker ros

<img width="732" height="205" alt="Captura desde 2026-03-09 15-04-15" src="https://github.com/user-attachments/assets/60d24a1a-753d-4006-9967-1422f125666d" />

<img width="637" height="160" alt="Captura desde 2026-03-09 15-06-03" src="https://github.com/user-attachments/assets/98c2c826-f010-440f-8f4c-669a8a8e9474" />

luego instalaremos las dependencias correctas para turtle

<img width="637" height="646" alt="Captura desde 2026-03-09 15-07-00" src="https://github.com/user-attachments/assets/dc447f6e-e965-4f36-ad2a-8c37cd9edf12" />


<img width="633" height="117" alt="Captura desde 2026-03-09 15-19-13" src="https://github.com/user-attachments/assets/34fe7bad-aa5b-420b-8e0c-49ecc2d58381" />

<img width="1361" height="722" alt="Captura desde 2026-03-09 15-27-39" src="https://github.com/user-attachments/assets/4f1a8b07-881d-4b27-a358-fca14b667c57" />

ejecutamos el contenedor como anteriormente se observa 

<img width="639" height="493" alt="Captura desde 2026-03-09 15-33-03" src="https://github.com/user-attachments/assets/1a636bec-7685-4b07-b52d-3f665757714e" />

<img width="639" height="634" alt="Captura desde 2026-03-09 15-33-51" src="https://github.com/user-attachments/assets/dd1bb36a-6eb7-4959-b062-80f049308c5e" />

y podremos abrir el robot y manipularlo por medio de las teclas awsdx

<img width="1366" height="689" alt="Captura desde 2026-03-09 15-55-19" src="https://github.com/user-attachments/<img width="1004" height="531" alt="Captura desde 2026-03-09 16-04-38" src="https://github.com/user-attachments/assets/b68e9c7e-fa42-497e-9f05-bab82d1a011c" />
assets/47d0ddda-6e1a-487d-9ead-0299a67b4aee" />

Para el segundo punto realizaremos lo siguiente 

<img width="1004" height="531" alt="Captura desde 2026-03-09 16-04-38" src="https://github.com/user-attachments/assets/a50cd6b3-ae14-462f-b225-dcb61fc5f6cd" />

empezaremos creando dos contenedores independientes con los comandos

<img width="630" height="462" alt="Captura desde 2026-03-09 16-20-25" src="https://github.com/user-attachments/assets/8c24c3a3-df55-4782-a443-c690866537ae" />

del cual el contenedor 1 sacaremos su direccion ip e instalaremos la funciuon de direccion ip 

<img width="630" height="324" alt="Captura desde 2026-03-09 16-22-13" src="https://github.com/user-attachments/assets/40122cc0-0126-44c4-9844-140c0fb2f60b" />

luego ingresamos al contenedor 2 y realizamos el mismo proceso

<img width="630" height="329" alt="Captura desde 2026-03-09 16-25-49" src="https://github.com/user-attachments/assets/008e5d01-fbca-4d37-971c-6db08c85f6b6" />

esto nos permitira realizar ping entre contenedores asi:

<img width="630" height="567" alt="Captura desde 2026-03-09 16-27-50" src="https://github.com/user-attachments/assets/b1e2e3e1-6cdd-4ed0-ad01-048a6d41b42e" <img width="630" height="151" alt="Captura desde 2026-03-09 16-29-17" src="https://github.com/user-attachments/assets/ab392c61-2e75-4157-aa60-996795312171" />
/>
con ip neigh podremos observar el listado de arp

<img width="630" height="437" alt="Captura desde 2026-03-09 16-32-00" src="https://github.com/user-attachments/assets/bff8d654-e01f-4462-8e14-4e3fba03981c" />

para realizarlo mas practico instalamos la funcion de arp en nuestro conteneder y realizamos ping de un contenedor a otro 

<img width="630" height="437" alt="Captura desde 2026-03-09 16-32-00" src="https://github.com/user-attachments/assets/c32b1084-edb2-46d9-be6a-9843e928639d" />

ASI:

<img width="630" height="591" alt="Captura desde 2026-03-09 16-32-45" src="https://github.com/user-attachments/assets/3a079213-f777-47a6-a349-5e9c7369562e" />

y esto es lo que obtenemos desde el otro contenedero 
<img width="630" height="591" alt="Captura desde 2026-03-09 16-33-36" src="https://github.com/user-attachments/assets/77872808-162b-409f-84e2-3fc09d809db2" />

Conclusión

Durante el desarrollo del laboratorio se logró observar el funcionamiento del protocolo ARP (Address Resolution Protocol) dentro de una red creada con Docker. Se configuraron dos contenedores en la misma red virtual y se generó tráfico entre ellos mediante el comando ping, lo que permitió que el sistema realizara automáticamente la resolución de direcciones IP a direcciones MAC.

Para analizar este proceso no fue necesario utilizar herramientas gráficas como Wireshark, ya que en sistemas Linux existen utilidades de línea de comandos como tcpdump e ip neigh que permiten capturar y visualizar directamente los paquetes ARP y la tabla de resolución de direcciones. Con tcpdump fue posible observar en tiempo real las solicitudes ARP Request y las respuestas ARP Reply, mientras que con ip neigh se verificó cómo esta información se almacenaba en la tabla ARP del sistema.

Esto demuestra que es posible estudiar y analizar el comportamiento del protocolo ARP utilizando únicamente herramientas integradas en el sistema operativo y contenedores Docker, sin depender de software externo o interfaces gráficas, lo que facilita el análisis en entornos de servidores o laboratorios basados en terminal.
