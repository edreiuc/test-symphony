# Test Symphony

Un proyecto Symfony con soporte Docker para desarrollo y despliegue.

## Requisitos previos

- Docker
- Docker Compose
- PHP 8.1+ (para desarrollo local sin Docker)
- Composer

## Instalación

### Con Docker (Recomendado)

1. Clonar el repositorio:

```bash
git clone <repository-url>
cd test-symphony
```

2. Construir y ejecutar los contenedores:

```bash
docker-compose up -d
```

3. Instalar dependencias:

```bash
docker-compose exec php composer install
```

4. Crear la base de datos:

```bash
docker-compose exec php php bin/console doctrine:database:create
docker-compose exec php php bin/console doctrine:migrations:migrate
```

### Sin Docker (Desarrollo local)

1. Instalar dependencias:

```bash
composer install
```

2. Crear la base de datos:

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

3. Iniciar el servidor:

```bash
symfony serve
```

## Estructura del proyecto

```
src/              # Código fuente de la aplicación
config/           # Configuración de la aplicación
templates/        # Plantillas Twig
assets/           # Assets (CSS, JavaScript)
migrations/       # Migraciones de base de datos
tests/            # Pruebas unitarias
public/           # Punto de entrada (index.php)
```

## Comandos útiles

### Desarrollo

```bash
# Ejecutar servidor local
symfony serve

# Ver logs en tiempo real
docker-compose logs -f php
```

### Base de datos

```bash
# Crear base de datos
php bin/console doctrine:database:create

# Ejecutar migraciones
php bin/console doctrine:migrations:migrate

# Revertir última migración
php bin/console doctrine:migrations:migrate prev
```

### Pruebas

```bash
# Ejecutar todas las pruebas
php bin/phpunit

# Ejecutar pruebas de un archivo específico
php bin/phpunit tests/Controller/YourControllerTest.php
```

### Cache

```bash
# Limpiar caché
php bin/console cache:clear

# Limpiar caché de producción
php bin/console cache:clear --env=prod
```

## Configuración

Los archivos de configuración se encuentran en el directorio `config/`:

- `config/packages/` - Configuración de paquetes instalados
- `config/routes.yaml` - Rutas de la aplicación
- `config/services.yaml` - Servicios
- `config/security.yaml` - Configuración de seguridad

## Docker

El proyecto incluye:

- **PHP 8.1** - Servidor de aplicaciones
- **Nginx** - Servidor web
- **PostgreSQL** - Base de datos
- **Redis** - Cache (opcional)

Ver `docker-compose.yml` para más detalles.

## Contribuir

1. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
2. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
3. Push a la rama (`git push origin feature/AmazingFeature`)
4. Abrir un Pull Request

## Licencia

Este proyecto está licenciado bajo la Licencia MIT - ver el archivo LICENSE para más detalles.

## Soporte

Para reportar problemas o sugerencias, por favor abre un issue en el repositorio.
