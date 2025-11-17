.PHONY: help local prod up down restart logs clean backup restore status shell-wp shell-db

# Colores para output
RED=\033[0;31m
GREEN=\033[0;32m
YELLOW=\033[1;33m
BLUE=\033[0;34m
NC=\033[0m # No Color

help: ## Muestra esta ayuda
	@echo "$(GREEN)Comandos disponibles:$(NC)"
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "  $(YELLOW)%-15s$(NC) %s\n", $$1, $$2}'

local: ## Configura y levanta entorno LOCAL
	@echo "$(GREEN)Configurando entorno LOCAL...$(NC)"
	@if [ ! -f .env.local ]; then \
		echo "$(RED)Error: .env.local no existe$(NC)"; \
		echo "Crea el archivo .env.local con la configuración local"; \
		exit 1; \
	fi
	@cp .env.local .env
	@echo "ENV=local" >> .env
	@echo "$(GREEN)Levantando servicios en LOCAL...$(NC)"
	@docker compose -f docker-compose.yml -f docker-compose.local.yml up -d
	@echo "$(GREEN)✓ Servicios levantados$(NC)"
	@echo "WordPress: http://wordpress.local"
	@echo "phpMyAdmin: http://phpmyadmin.local"

prod: ## Configura y levanta entorno PRODUCCIÓN
	@echo "$(YELLOW)Configurando entorno PRODUCCIÓN...$(NC)"
	@if [ ! -f .env.prod ]; then \
		echo "$(RED)Error: .env.prod no existe$(NC)"; \
		echo "Crea el archivo .env.prod con la configuración de producción"; \
		exit 1; \
	fi
	@cp .env.prod .env
	@echo "ENV=prod" >> .env
	@echo "$(YELLOW)Levantando servicios en PRODUCCIÓN...$(NC)"
	@docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
	@echo "$(GREEN)✓ Servicios levantados en producción$(NC)"
	@echo "$(BLUE)Esperando a que Traefik obtenga certificados SSL...$(NC)"
	@sleep 10
	@make verify-prod

up: ## Levanta los servicios (usa .env actual)
	@echo "$(GREEN)Levantando servicios...$(NC)"
	@if grep -q "ENV=prod" .env 2>/dev/null; then \
		docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d; \
	else \
		docker compose -f docker-compose.yml -f docker-compose.local.yml up -d; \
	fi

down: ## Detiene y elimina los contenedores
	@echo "$(YELLOW)Deteniendo servicios...$(NC)"
	@docker compose down -v

restart: ## Reinicia los servicios
	@echo "$(YELLOW)Reiniciando servicios...$(NC)"
	@docker compose restart

logs: ## Muestra logs de todos los servicios
	@docker compose logs -f

logs-wp: ## Muestra logs de WordPress
	@docker logs -f wordpress_app

logs-db: ## Muestra logs de MariaDB
	@docker logs -f wordpress_db

logs-traefik: ## Muestra logs de Traefik
	@docker logs -f traefik_proxy

status: ## Muestra el estado de los contenedores
	@docker compose ps

clean: ## Detiene servicios y limpia volúmenes (¡CUIDADO! Borra datos)
	@echo "$(RED)⚠️  ADVERTENCIA: Esto eliminará TODOS los datos$(NC)"
	@echo "$(RED)¿Estás seguro? [y/N]$(NC)" && read ans && [ $${ans:-N} = y ]
	@docker compose down -v -v
	@rm -rf ./db_data/* ./wordpress_data/* ./db_backups/* ./traefik_letsencrypt/*
	@echo "$(GREEN)✓ Limpieza completada$(NC)"

clean-db: ## Limpia SOLO la base de datos
	@echo "$(RED)⚠️  Esto eliminará los datos de la BD$(NC)"
	@echo "$(RED)¿Estás seguro? [y/N]$(NC)" && read ans && [ $${ans:-N} = y ]
	@docker compose down -v
	@rm -rf ./db_data/*
	@echo "$(GREEN)✓ Base de datos limpiada$(NC)"

backup: ## Crea backup manual de la base de datos
	@echo "$(GREEN)Creando backup...$(NC)"
	@docker exec wordpress_db mysqldump -u$(shell grep WORDPRESS_DB_USER .env | cut -d '=' -f2) -p$(shell grep WORDPRESS_DB_PASSWORD .env | cut -d '=' -f2) $(shell grep WORDPRESS_DB_NAME .env | cut -d '=' -f2) > backup_manual_$(shell date +%Y%m%d_%H%M%S).sql
	@echo "$(GREEN)✓ Backup creado$(NC)"

restore: ## Restaura backup (usa: make restore FILE=backup.sql)
	@if [ -z "$(FILE)" ]; then \
		echo "$(RED)Error: Especifica el archivo con FILE=backup.sql$(NC)"; \
		exit 1; \
	fi
	@echo "$(YELLOW)Restaurando backup $(FILE)...$(NC)"
	@docker exec -i wordpress_db mysql -u$(shell grep WORDPRESS_DB_USER .env | cut -d '=' -f2) -p$(shell grep WORDPRESS_DB_PASSWORD .env | cut -d '=' -f2) $(shell grep WORDPRESS_DB_NAME .env | cut -d '=' -f2) < $(FILE)
	@echo "$(GREEN)✓ Backup restaurado$(NC)"

shell-wp: ## Accede al shell de WordPress
	@docker exec -it wordpress_app bash

shell-db: ## Accede al shell de MariaDB
	@docker exec -it wordpress_db bash

mysql: ## Accede al cliente MySQL
	@docker exec -it wordpress_db mysql -u$(shell grep WORDPRESS_DB_USER .env | cut -d '=' -f2) -p$(shell grep WORDPRESS_DB_PASSWORD .env | cut -d '=' -f2) $(shell grep WORDPRESS_DB_NAME .env | cut -d '=' -f2)

install: ## Primera instalación (crea estructura de directorios)
	@echo "$(GREEN)Creando estructura de directorios...$(NC)"
	@mkdir -p db_data wordpress_data db_backups traefik_letsencrypt
	@chmod 755 db_data wordpress_data db_backups traefik_letsencrypt
	@if [ ! -f .env ]; then \
		echo "$(YELLOW)Creando .env desde ejemplo...$(NC)"; \
		if [ -f .env.local ]; then \
			cp .env.local .env; \
		else \
			echo "$(RED)Crea .env.local o .env manualmente$(NC)"; \
		fi \
	fi
	@echo "$(GREEN)✓ Instalación completada$(NC)"
	@echo "$(BLUE)Siguiente paso: make local (o make prod)$(NC)"

update: ## Actualiza las imágenes de Docker
	@echo "$(GREEN)Actualizando imágenes...$(NC)"
	@docker compose pull
	@echo "$(GREEN)✓ Imágenes actualizadas. Ejecuta 'make restart' para aplicar$(NC)"

prune: ## Limpia recursos Docker no usados
	@echo "$(YELLOW)Limpiando recursos Docker...$(NC)"
	@docker system prune -f
	@echo "$(GREEN)✓ Limpieza completada$(NC)"

configure-wp: ## Configura WordPress para HTTPS (solo producción)
	@echo "$(BLUE)Configurando WordPress para HTTPS...$(NC)"
	@docker exec wordpress_app bash -c "if ! grep -q 'HTTP_X_FORWARDED_PROTO' /var/www/html/wp-config.php; then \
		sed -i \"/That's all, stop editing/i if (isset(\\\$$_SERVER['HTTP_X_FORWARDED_PROTO']) && \\\$$_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') {\n    \\\$$_SERVER['HTTPS'] = 'on';\n}\n\" /var/www/html/wp-config.php && \
		echo 'Configuración agregada'; \
	else \
		echo 'Ya configurado'; \
	fi"
	@echo "$(GREEN)✓ WordPress configurado para HTTPS$(NC)"

verify-prod: ## Verifica la configuración de producción
	@echo "$(BLUE)Verificando configuración de producción...$(NC)"
	@echo ""
	@echo "$(YELLOW)1. Verificando contenedores:$(NC)"
	@docker compose ps
	@echo ""
	@echo "$(YELLOW)2. Verificando certificados SSL:$(NC)"
	@if [ -f ./traefik_letsencrypt/acme.json ]; then \
		echo "$(GREEN)✓ Archivo acme.json existe$(NC)"; \
		if [ -s ./traefik_letsencrypt/acme.json ]; then \
			echo "$(GREEN)✓ Certificados obtenidos$(NC)"; \
		else \
			echo "$(RED)⚠ acme.json vacío - esperando certificados...$(NC)"; \
		fi \
	else \
		echo "$(RED)✗ acme.json no existe$(NC)"; \
	fi
	@echo ""
	@echo "$(YELLOW)3. Dominios configurados:$(NC)"
	@grep WORDPRESS_DOMAIN .env | sed 's/WORDPRESS_DOMAIN=/WordPress: https:\/\//'
	@grep PHPMYADMIN_DOMAIN .env | sed 's/PHPMYADMIN_DOMAIN=/phpMyAdmin: https:\/\//'
	@echo ""
	@echo "$(YELLOW)4. Próximos pasos:$(NC)"
	@echo "   - Verifica que tus dominios apunten a este servidor"
	@echo "   - Verifica puertos 80 y 443 abiertos en firewall"
	@echo "   - Ejecuta: make configure-wp (después de instalar WordPress)"
	@echo "   - Monitorea logs: make logs-traefik"

check-dns: ## Verifica la configuración DNS
	@echo "$(BLUE)Verificando DNS...$(NC)"
	@DOMAIN=$$(grep WORDPRESS_DOMAIN .env | cut -d '=' -f2); \
	echo "Verificando $$DOMAIN..."; \
	dig +short $$DOMAIN || nslookup $$DOMAIN

check-ports: ## Verifica que los puertos estén abiertos
	@echo "$(BLUE)Verificando puertos...$(NC)"
	@ss -tlnp | grep -E ':(80|443)' || netstat -tlnp | grep -E ':(80|443)'

test-ssl: ## Prueba el certificado SSL
	@DOMAIN=$$(grep WORDPRESS_DOMAIN .env | cut -d '=' -f2); \
	echo "$(BLUE)Probando SSL para $$DOMAIN...$(NC)"; \
	curl -I https://$$DOMAIN 2>&1 | head -n 5
