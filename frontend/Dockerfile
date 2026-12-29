FROM node:24-alpine

COPY . /opt/
WORKDIR /opt
RUN npm install && npm run build

RUN apk update && apk add apache2 apache2-proxy
RUN rm -f /var/www/localhost/htdocs/*
RUN cp -rf dist/* /var/www/localhost/htdocs/

RUN sed -i 's/^#LoadModule slotmem_shm_module/LoadModule slotmem_shm_module/' /etc/apache2/httpd.conf
RUN printf 'ProxyPass /api http://backend-svc:8080/api\nProxyPassReverse /api http://backend-svc:8080/api\n' > /etc/apache2/conf.d/zz-api.conf

EXPOSE 80
CMD ["httpd", "-D", "FOREGROUND"]
