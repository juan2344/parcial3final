## Tabla de Puertos del Proyecto

Esta tabla resume los puertos expuestos por los servicios del proyecto para acceder a la aplicación y a las herramientas de administración.

| Servicio   | Host → Contenedor | Descripción               |
|------------|-------------------|---------------------------|
| Nginx      | 8000 → 80         | Acceso al sitio web       |
| phpMyAdmin | 8081 → 80         | Gestión visual de la base de datos |

---

## Comandos de Despliegue

A continuación se muestran los comandos necesarios para descargar la imagen desde Docker Hub y desplegar todos los servicios definidos en Docker Compose.

### Descargar la imagen desde Docker Hub

Este comando obtiene la última versión disponible de la imagen publicada:

```bash
docker pull usuario/mi-app:latest
````

### Levantar los servicios con Docker Compose

Este comando inicia los contenedores definidos en el archivo `docker-compose.yml` en modo segundo plano:

```bash
docker-compose up -d
```
