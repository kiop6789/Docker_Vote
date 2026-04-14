# Image de base : nginx
FROM nginx:alpine
# copier default.conf dans : /etc/nginx/conf.d/default.conf
COPY default.conf /etc/nginx/conf.d/default.conf
# Fichier HTML pour réponses BACKEND-NOT-FOUND : à copier dans /var/www/html/backend-not-found.html
COPY proxy.conf /etc/nginx/includes/proxy.conf
# Configuration du proxy : copier proxy.conf dans /etc/nginx/includes/
COPY backend-not-found.html /var/www/html/backend-not-found.html
