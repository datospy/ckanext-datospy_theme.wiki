El proyecto CKAN está hecho con python y para esta implementación se utilizó la base de datos postgresql. Como servidor Web está configurado apache2 y utiliza nginx para proxy cache.

Se utilizó el módulo ckanext-drupal7 del CKAN para utilizar el registro y validación de sesión del Drupal y de esta manera lograr una mayor integración entre las dos plataformas.

Dentro del Catálogo se incluyó un servicio de reportes de bugs y mejoras de Doorbel.io1 para los usuarios.

En el Gráfico 1. se explica la arquitectura implementada y la integración realizada con el Portal Web de Datos Abierto (Drupal). 

![](https://raw.githubusercontent.com/datospy/ckanext-datospy_theme/master/poral-catalogo-datospy.png)
Gráfico 1 Arquitectura del Catálogo e integración con el Portal Web (Drupal)