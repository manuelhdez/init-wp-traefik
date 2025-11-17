.PHONY: help local prod up down restart logs clean status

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
		docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d; \
	else \
		docker-compose -f docker-compose.yml -f docker-compose.local.yml up -d; \
	fi

down: ## Detiene y elimina los contenedores
	@echo "$(YELLOW)Deteniendo servicios...$(NC)"
	@docker compose down -v

restart: ## Reinicia los servicios
	@echo "$(YELLOW)Reiniciando servicios...$(NC)"
	@docker compose restart

logs: ## Muestra logs de todos los servicios
	@docker compose logs -f

logs-traefik: ## Muestra logs de Traefik
	@docker logs -f traefik_proxy

status: ## Muestra el estado de los contenedores
	@docker compose ps

clean: ## Detiene servicios y limpia volúmenes (¡CUIDADO! Borra datos)
	@echo "$(RED)⚠️  ADVERTENCIA: Esto eliminará TODOS los datos$(NC)"
	@echo "$(RED)¿Estás seguro? [y/N]$(NC)" && read ans && [ $${ans:-N} = y ]
	@docker compose down -v -v
	@rm -rf ./letsencrypt
	@echo "$(GREEN)✓ Limpieza completada$(NC)"

install: ## Primera instalación (crea estructura de directorios)
	@echo "$(GREEN)Creando estructura de directorios...$(NC)"
	@mkdir -p letsencrypt
	@chmod 755 letsencrypt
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

check-ports: ## Verifica que los puertos estén abiertos
	@echo "$(BLUE)Verificando puertos...$(NC)"
	@ss -tlnp | grep -E ':(80|443)' || netstat -tlnp | grep -E ':(80|443)'
