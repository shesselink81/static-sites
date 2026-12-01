FROM nginx:mainline-alpine-otel

# Kopieer static site
COPY /hesselinkme-static /usr/share/nginx/html
# Kopieer nginx.conf
COPY nginx.conf /etc/nginx/nginx.conf

# Security updates for the Alpine base (base image is often weeks behind)
RUN apk upgrade --no-cache

# Rechten
RUN chown -R nginx:nginx /etc/nginx /usr/share/nginx/html

USER nginx
