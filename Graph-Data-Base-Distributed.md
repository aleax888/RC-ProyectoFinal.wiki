## Descripción
### Cliente
El cliente esencialmente va a encargarse de interpretar los comandos CRUD escritos por consola, identifica la función Create, Read, Update y Delete. También identifica los valores de los comandos, como los nodos de data, atributos y relaciones. Con todos estos datos extraídos de los comandos es capaz de armar un frame rigiéndose en el protocolo, el cual será enviado al Nodo principal.

### Cluster
Los componentes de este cluster son nodos, que se pueden distinguir entre un nodo principal (que actuará como servidor) y una cantidad indefinida de nodos de almacenamiento.

![Estructura](https://github.com/aleax888/RC-ProyectoFinal/blob/main/Images/Estructura.png)

### Nodo Principal
Se encarga de recibir el frame (enviado por el cliente), y mediante una función hash determina a cuál nodo almacenamiento se debe reenviar el frame. También se encarga de enviar al cliente la validación de recepción de la solicitud (Acuse), en el caso de la función Read, añadido al Acuse se enviará la información solicitada.

### Nodo Almacenamiento
Recibe el frame de parte del Nodo Principal, extrae los componentes del frame siguiendo las reglas del protocolo, uno de estos componentes indicará qué función CRUD se deberá realizar, asi mismo, dependiendo de la funcion CRUD se debe decidir si se aplicara la función CRUD en cascada con los demás nodos de almacenamiento (porque los datos estarán duplicados en diferentes nodos almacenamiento), cuando se dé el caso de aplicar una función CRUD en cascada, los nodos almacenamiento deberán hacer uso de la función hash para saber que otro nodo se debe manipular la información. 

## [Protocolos](https://docs.google.com/spreadsheets/d/1GBJLWFOP086h2bJ9CBntwlumGk2YIivpcXncU-gszEU/edit#gid=0)

## [Diagramas](https://lucid.app/lucidchart/48f8bf2d-b6e7-4ebe-bb23-8857eb633d5b/edit?invitationId=inv_73ac1b6a-9dea-486b-bde6-b75fce4275a9&page=0_0#)

## Comandos

1. ### CREATE
* **$ GDBD C NODO**

  > _$ GDBD C Julio_

* **$ GDBD C NODO RELACIÓN NODO**

  > _$ GDBD C Julio educador RC_

2. ### UPDATE
* **$ GDBD U NODO CA ATRIBUTO VALOR**

  > _$ GDBD U Julio CA email 1se.pe_

* **$ GDBD U NODO RELACIÓN NODO NODO RELACIÓN NODO**

  > _$ GDBD U Julio educador RC Julio educador RC_

* **$ GDBD U NODO NODO**

  > _$ GDBD U Julio Julius_

3. ### DELETE
* **$ GDBD D RELACIÓN**

  > _$ GDBD D RC_

* **$ GDBD D NODO RELACIÓN NODO**

  > _$ GDBD D Julio educador RC_

* **$ GDBD D NODO ATRIBUTO**

  > _$ GDBD D Julio Nacionalidad_

4. ### READ
* **$ GDBD R NODO R(RELACIÓN) NIVEL**

  > _$ GDBD R Julio R 5_

* **$ GDBD R NODO A (ATRIBUTO)**

  > _$ GDBD R Julio A_

* **$ GDBD R NODO I (INFORMACIÓN)**

  > _$ GDBD R Julio I_

## Progreso del Proyecto
### Interpretacion de consultas y generacion de protocolos
![Generacion de Protocolos](https://github.com/aleax888/RC-ProyectoFinal/blob/main/Images/protocolos_generados.png)



