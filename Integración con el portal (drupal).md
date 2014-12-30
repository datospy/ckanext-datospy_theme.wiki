Para la configuración e integración con drupal es necesario seguir los siguientes pasos:
 
1 - Realizar un clone de https://github.com/datospy/portal en el directorio web del apache.

2 - Seguir los pasos descritos en el README.md de https://github.com/datospy/portal


3 - Modificar la configuración del apache que se habia creado para el ckan y quedaria de la siguiente manera:


	<VirtualHost 127.0.0.1:8080>

		ServerName datos.org.py
		ServerAlias www.datos.org.py

		WSGIScriptAlias /datos /etc/ckan/default/apache.wsgi

		# Pass authorization info on (needed for rest api).
		WSGIPassAuthorization On

		#Drupal instance
		DocumentRoot /var/www/html/drupal/
		DirectoryIndex index.phtml index.html index.php index.htm

		# Deploy as a daemon (avoids conflicts between CKAN instances).
		WSGIDaemonProcess ckan_default display-name=ckan_default processes=2 threads=15

		WSGIProcessGroup ckan_default

		ErrorLog /var/log/apache2/ckan_default.error.log
		CustomLog /var/log/apache2/ckan_default.custom.log combined



		# Drupal has all requests apart form /data
		<Directory /var/www/html/drupal>
			Options Indexes FollowSymLinks MultiViews
			AllowOverride All
			Order allow,deny
			allow from all
		</Directory>

		<Directory /etc/ckan/default/>
			#Order deny,allow
			#Allow from all
			Options All
			AllowOverride All
			Require all granted
		</Directory>

		<IfModule mod_rpaf.c>
			RPAFenable On
			RPAFsethostname On
			RPAFproxy_ips 127.0.0.1
		</IfModule>.0.0.1:8080>

	</VirtualHost>

![](https://raw.githubusercontent.com/datospy/ckanext-datospy_theme/master/poral-catalogo-datospy.png)



4 - Integración de autenticacion entre CKAN y Drupal.Para lograr la integración agregar los siguientes parámentros al archivo de configuración:



    ckanext.drupal7.domain = <The domain that Drupal is on>

    ckanext.drupal7.sysadmin_role = <Drupal role that makes users sysadmins>

    ckanext.drupal7.connection = <database connection string>


Configuracion de Ejemplo::

    ckanext.drupal7.domain = localhost
    ckanext.drupal7.sysadmin_role = ckan admin
    ckanext.drupal7.connection = postgresql://drupal:pass@localhost/drupal


5 -  Hacer un clone del repositorio de la extensión y agregarla a la lista de extensiones en el archivo de configuración.
    

    cd <path-to-ckan-extension>
    git clone  https://github.com/datospy/ckanext-drupal7 
 








