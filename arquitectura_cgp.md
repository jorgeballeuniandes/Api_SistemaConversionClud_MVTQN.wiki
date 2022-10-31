# Arquitectura en cloud 

A continuación  se muestra el modelo de despliegue en un escenario desplegado en la nube. 

 
  
![image](https://user-images.githubusercontent.com/98784975/198913685-ac9ec2e4-f0ff-4cd1-85e7-b2af0d301297.png)


## Modelo de despliegue 


En este modelo de despliegue se observan los diferentes componentes de la aplicación desplegados en instancias de maquina virtual en CGP.

En esta entrega se lograron desacoplar los siguientes componentes : 

* Request reception -> encargado de recibir las solicitude via API de los usuarios.
* Data base SQL -> encargado de la persistencia de los datos. (en el modelo tradicional se tenia una base datos basada en archivo ) 
* NFS Server -> este nuevo componente permite compartir los archivos de audio  procesados y sin procesar entre las instancias de VM 
* worker -> encargado de recibir y procesar solicitudes de conversión de archivos de audio de forma asíncrona.  

 