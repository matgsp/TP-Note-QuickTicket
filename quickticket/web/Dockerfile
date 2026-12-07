FROM nginx:1.27-alpine

# Fichiers statiques du site.
COPY public/ /usr/share/nginx/html/

# Modele de config : l'entrypoint officiel nginx fait l'envsubst (${CATALOG_URL}, ${ORDERS_URL})
# sur tout fichier *.template depose dans /etc/nginx/templates/ au demarrage du conteneur.
COPY default.conf.template /etc/nginx/templates/default.conf.template

EXPOSE 80
