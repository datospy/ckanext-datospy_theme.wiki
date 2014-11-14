## Instalar el DataStore.
Para más información consultar la documentación [oficial](http://docs.ckan.org/en/latest/maintaining/installing/deployment.html)  
Agregar al archivo de configuración del datastore dentro de los plugins instalados.  

``vim /etc/ckan/default/development.ini``
``ckan.plugins = datastore``   

DataStore necesita una  base de datos adicional y se procede a la creación de la misma.  
`sudo -u postgres createuser -S -D -R -P -l datastore_default`
`sudo -u postgres createdb -O ckan_default datastore_default -E utf-8`  

Modificar el archivo de configuración editando/agregando las siguientes líneas.  

`vim /etc/ckan/default/development.ini`  

`ckan.datastore.write_url = postgresql://ckan_default:pass@localhost/datastore_default`  
`ckan.datastore.read_url = postgresql://datastore_default:pass@localhost/datastore_default`  

Configurar los permisos para el DataStore.

`paster --plugin=ckan  datastore set-permissions postgres --config=/etc/ckan/default/development.ini`  

Para verificar el correcto funcionamiento, el siguiente comando debería devolver un json sin errores:

`curl -X GET "http://127.0.0.1:5000/api/3/action/datastore_search?resource_id=_table_metadata"`  

## Instalar el FileStore. 
Para más información consultar la documentación oficial
Crear el directorio donde se almacenarán los archivos subidos

`sudo mkdir -p /var/lib/ckan/default`  

Agregar en el archivo de configuración  la siguiente línea debajo de [app:main]

`vim /etc/ckan/default/development.ini`  
`ckan.storage_path = /var/lib/ckan/default`    

Configurar los permisos para el directorio

`sudo chown www-data /var/lib/ckan/default`  
`sudo chmod u+rwx /var/lib/ckan/default`  