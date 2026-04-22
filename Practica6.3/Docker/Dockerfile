FROM php:7-apache

RUN a2enmod authnz_ldap

COPY Docker/ldap-demo.conf /etc/apache2/conf-enabled/

RUN echo "LogLevel debug" >> /etc/apache2/apache2.conf

WORKDIR /var/www/html/demo

COPY Docker/.htaccess ./.htaccess

COPY index.php ./
