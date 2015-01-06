Manual extraido de la [wiki](https://github.com/SENATICS/ckanext-opendatagovpy/wiki/Manual-del-Usuario:-Proceso-de-Creaci%C3%B3n-de-Datasets) del manual del portal de gobierno datos.gov.py  

1.  [Introducción](#introducci%C3%B3n)
2.  [Registro de Usuario](#registro-de-usuario)
3.  [Inicio de Sesión](#inicio-de-sesi%C3%B3n)
4.  [Requisitos adicionales](#requisitos-adicionales)
5.  [Creación del Dataset](#creaci%C3%B3n-del-dataset)


Introducción
============

El proceso de publicación de un dataset consta de dos etapas: la
creación de un dataset privado por parte del usuario y la posterior
aprobación del administrador de la organización. La siguiente figura
presenta el proceso general de publicación de un dataset.

![dataset\_publish\_2.png](http://datosparaguay.org/xwiki/bin/download/herramientas/creacion_dataset/dataset_publish_2.png?width=800)

Este tutorial presenta la serie de pasos correspondientes a la etapa de
creación de datasets por parte de un usuario. Se incluyen los pasos
necesarios para crear una cuenta, iniciar sesión, crear un dataset y
registrar recursos asociados al mismo. La siguiente figura presenta el
proceso de creación de datasets por parte de un usuario.

![dataset\_create\_2.png](http://datosparaguay.org/xwiki/bin/download/herramientas/creacion_dataset/dataset_create_2.png?width=1000)


Requisitos adicionales
======================

Luego de completarse el registro del usuario, es necesario cumplir con
dos requisitos para la creación de un dataset:

-   Un dataset pertenece necesariamente a una organización, por lo tanto
    la organización para la cual se desea crear el dataset DEBE existir.
    
     Para solicitar la creación de una organización, es necesario completar el formulario que 
     aparece luego de intentar crear un dataset.
    
    ![contact\_ckan.png](http://datos.org.py/datos/doc/dataset/1.png?width=800)

-   El usuario DEBE pertenecer a la organización para la cual se desea
    crear el dataset en calidad de **editor**.
   

Creación del Dataset
====================

Una vez que se cuente con una cuenta de usuario, la cual pertenece a una
organización en calidad de **editor**, es posible crear un dataset. Para
hacerlo deben seguirse los siguientes pasos:

**1.** Hacer click en el submenú de “Catalogo”  que dice “Crear Dataset”

![create\_dataset.png](http://datos.org.py/datos/doc/dataset/2.png?width=800)

**2.** A continuación, será redirigido al formulario de creación de datasets. En este formulario se definen los campos básicos necesarios para crear un dataset, como:
* Título: que identificará al dataset.
* URL: a través de la cual podrá accederse al dataset.
* Descripción: un comentario breve acerca del dataset.
* Etiquetas: palabras claves asociadas al dataset.
*Licencia: bajo la cual se distribuye el contenido del dataset.
* Organización: a la cual pertenece el dataset. 


Un dataset privado es accesible únicamente por los miembros de la organización. Un dataset público es accesible por cualquier usuario o visitante del portal. Únicamente el administrador de una organización puede crear datasets públicos y cambiar la visibilidad de datasets privados creados por otros miembros. 
Una vez completado el formulario de creación de datasets, presionar el botón "Siguiente: Agregar Datos" en la parte inferior del mismo.
![create\_dataset.png](http://datos.org.py/datos/doc/dataset/3.png?width=800)

**3.** El siguiente formulario en desplegarse será el de creación de un recurso. Un recurso puede ser un archivo o un enlace a un archivo que contiene datos de utilidad. Un dataset está compuesto por uno o más recurso. Para crear un recurso, se definen los siguientes campos:

-   Título: que identificará al dataset.
-   URL: a través de la cual podrá accederse al dataset.
-   Descripción: un comentario breve acerca del dataset.
-   Etiquetas: palabras claves asociadas al dataset.
-   Licencia: bajo la cual se distribuye el contenido del dataset.
-   Organización: a la cual pertenece el dataset.

![create\_dataset.png](http://datos.org.py/datos/doc/dataset/4.png?width=800)

En la parte inferior del formulario, puede presionarse uno de los siguientes botones:
*Anterior: para volver al paso previo y editar el dataset.
*Guardar y Agregar otro: para persistir el recurso y añadir un recurso adicional.
*Siguiente: Información Adicional: para persistir el recurso y pasar al siguiente paso del proceso de creación de datasets.
Una vez creados todos los recursos del dataset, presionar el botón "Siguiente: Información Adicional" en la parte inferior del formulario de creación de recursos.


**4.** El último formulario en mostrarse es el de información adicional del dataset. Este formulario permite registrar datos adicionales del dataset como:

* Fuente: URL del origen de los datos.
* Versión: en caso de tratarse de un dataset que se actualiza periódicamente.
* Autor e email del autor: para contacto con el responsable de la creación del dataset.
* Mantenedor e email del mantenedor: para contacto con el responsable del mantenimiento del dataset.
* Válido desde y váĺido hasta: para establecer el periodo de validez temporal del dataset.
* Validez espacial: para establecer la zona geográfica de validez del dataset.
* Frecuencia de actualización: para establecer la periodicidad con la cual se actualizan los datos del dataset.

Una vez completo el formulario de información adicional, presionar el botón "Terminar" en la parte inferior del mismo. 

**5.** Una vez creado el conjunto de datos, se desplegará en pantalla un resumen descriptivo del mismo. Los grupos del catálogo de datos representan otra manera de categorizar los conjuntos de datos, adicional a las organizaciones y las etiquetas.
Los grupos pueden utilizarse para agrupar los conjuntos de datos relacionados a un mismo tema, como educación, salud, cultura, etc. De modo a añadir el conjunto de datos recientemente creado a un grupo, se debe acceder a la pestaña de "Grupos" en la página del conjunto de datos.


**6.** Los datos estarán publicados en forma privada, de modo que no podrá ser visto por ningún usuario que no sea parte de la organización. Quedara a disposición del administrador aprobarlo para hacerlo publico.


**7.** Finalmente, seleccionar el grupo al cual se desea asociar el conjunto de datos y presionar el botón "Añadir al Grupo". Este paso puede repetirse para todos los grupos a los cuales se desea asociar el conjunto de datos.