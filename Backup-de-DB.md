## Creation de la sauvegarde

Aller dans le dossier deployment.
```
docker-compose exec database pg_dump -U userNameDatabase nantral > dump.sql
```

Cela crée un fichier dump.sql qui reprend toute la base de données.

Pour rappartrier le fichier dans un nouveau terminal:
```
scp -i nantral_platform.pem ec2-user@nantral-platform.fr:~/nantralPlatform/deployment/dump.sql ./dump.sql
```

## Utilisation de la sauvegarde

Transférer le fichier.
scp vers le server
transferer fichier dans le container
sudo docker cp dump.sql fb5246de5d33:dump.sql
Puis aller dans le container
sudo docker-compose exec database  bin/sh
Restorer:
psql -U username dbname < dump.sql
Supprimer le fichier rm dump.sql