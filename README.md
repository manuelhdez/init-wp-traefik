# TRAEFIK / PHPMYADMIN

## .env.prod

```
ACME_EMAIL=tu@email.com
PHPMYADMIN_DOMAIN=pma.tudominio.com
DASHBOARD_ENABLED=false
DASHBOARD_PORT=8080
LOG_LEVEL=INFO
```
1. Modifica `ACME_EMAIL`
2. Modifica `PHPMYADMIN_DOMAIN`

# SITES

## Estructura del `.env.local`
```
SITE_NAME=site1

WORDPRESS_DB_USER=wp_user
WORDPRESS_DB_PASSWORD=devpassword
WORDPRESS_DB_NAME=wordpress
MARIADB_ROOT_PASSWORD=rootpassword

WORDPRESS_DOMAIN=wordpress.local

# Timezone
TZ=America/Mexico_City
```

## Estructura del `.env.prod`

```
SITE_NAME=site1

WORDPRESS_DB_USER=wp_user_prod
WORDPRESS_DB_PASSWORD=CAMBIA_ESTE_PASSWORD_123456
WORDPRESS_DB_NAME=wordpress_prod
MARIADB_ROOT_PASSWORD=CAMBIA_ESTE_ROOT_PASSWORD_654321

WORDPRESS_DOMAIN=tudominio.com

# Email para Let's Encrypt (notificaciones de renovación)
ACME_EMAIL=tu@email.com

# Timezone
TZ=America/Mexico_City
```

## Agregar un sitio
Copiar `dummy-site`

```
cp -r dummy-site site1.com
```
