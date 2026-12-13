FROM nginx:alpine

COPY public/ /usr/share/nginx/html/
COPY nginx.conf.template /etc/nginx/templates/default.conf.template

ENV API_UPSTREAM=backend:8080

EXPOSE 8080
