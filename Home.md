Solution : Persistance des données avec Docker

Étapes pour la persistance des données
1. Lancer OpenLDAP avec des volumes persistants
Lorsque tu crées ton conteneur OpenLDAP, il est important de monter des volumes Docker pour persister les données et la configuration. Utilise la commande suivante pour lancer le conteneur LDAP avec des volumes :
docker run --name openldap -p 389:389 -p 636:636 \
-e LDAP_ORGANISATION="smdconsult" \
-e LDAP_DOMAIN="smdconsult.fr" \
-e LDAP_ADMIN_PASSWORD="adminpassword" \
-v /path/to/local/ldap-data:/var/lib/ldap \
-v /path/to/local/ldap-config:/etc/ldap/slapd.d \
-d osixia/openldap:1.5.0

Explication des paramètres :
-v /path/to/local/ldap-data:/var/lib/ldap : Ce volume est monté pour stocker les données LDAP de manière persistante.
-v /path/to/local/ldap-config:/etc/ldap/slapd.d : Ce volume est monté pour stocker la configuration LDAP, assurant ainsi que la configuration ne sera pas perdue.

2. Gestion des volumes Docker
Les volumes permettent de sauvegarder les données hors du conteneur. Ainsi, même si le conteneur est arrêté ou supprimé, tes données et configurations sont préservées.

Arrêter un conteneur sans perdre de données :
docker stop openldap

Redémarrer le conteneur sans perdre les données :
docker start openldap

Supprimer le conteneur et le recréer tout en conservant les données :
docker rm openldap
docker run --name openldap -p 389:389 -p 636:636 \
-v /path/to/local/ldap-data:/var/lib/ldap \
-v /path/to/local/ldap-config:/etc/ldap/slapd.d \
-d osixia/openldap:1.5.0
Les volumes montés continuent de contenir toutes les données et la configuration que tu avais avant la suppression du conteneur.

3. Sauvegarde des volumes Docker
Pour encore plus de sécurité, tu peux sauvegarder manuellement les volumes Docker avec cette commande. Cela te permet de conserver une copie de tes données dans un fichier compressé :
docker run --rm -v /path/to/local/ldap-data:/backup ubuntu tar czvf /backup/ldap-backup.tar.gz /var/lib/ldap
Cette commande crée un fichier de sauvegarde compressé appelé ldap-backup.tar.gz que tu peux restaurer plus tard.

4.Lancer un conteneur phpLDAPadmin

Tirer l'image Docker de phpLDAPadmin :
docker pull osixia/phpldapadmin:0.9.0

Lancer phpLDAPadmin et le lier à OpenLDAP :
docker run --name phpldapadmin -p 8080:80 /
-e PHPLDAPADMIN_LDAP_HOSTS=ldap://openldap /
--link openldap:openldap /
-d osixia/phpldapadmin:0.9.0

Accéder à phpLDAPadmin via le navigateur :
http://<ip_de_ton_serveur>:8080

tu peux tomber sur erreur 403
Ouvre le fichier de configuration Apache :
docker exec -it phpldapadmin vi /etc/apache2/sites-enabled/000-default.conf

Modifie la configuration pour qu'elle pointe vers le bon répertoire de phpLDAPadmin. 
La configuration devrait ressembler à ceci :
<VirtualHost *:80>
    DocumentRoot /var/www/phpldapadmin/htdocs
    <Directory /var/www/phpldapadmin/htdocs>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
DocumentRoot doit être défini sur /var/www/phpldapadmin/htdocs (c'est là que les fichiers de l'interface web sont situés).
Require all granted permet l'accès à tout le monde, évitant ainsi l'erreur 403 Forbidden.

Redémarre Apache pour appliquer les changements :
docker exec -it phpldapadmin service apache2 restart

Conclusion
En utilisant des volumes persistants avec Docker, tu assures que tes données et configurations LDAP sont sauvegardées et restaurées même après un redémarrage ou une suppression du conteneur. Cela garantit que ton serveur LDAP fonctionne toujours dans le même état que tu l’as laissé sans réinstallation ou reconfiguration manuelle.

