# CCP-Proyect 🏢

Sistema de microservicios para la optimización de operaciones empresariales de CCP, una empresa dedicada a la distribución y venta de productos de consumo masivo.

## 📋 Descripción

CCP busca implementar un proceso de innovación tecnológica para optimizar sus operaciones y enfrentar diversos desafíos críticos. Este sistema tecnológico integral mejora:

- 📦 **Gestión de inventarios** - Control eficiente de stock y productos
- 🚚 **Optimización de rutas** - Procesos logísticos mejorados  
- 💰 **Reducción de pérdidas** - Minimización de costos operativos
- 👥 **Fortalecimiento de ventas** - Herramientas innovadoras para el equipo
- 🔄 **Integración operativa** - Conexión efectiva entre todas las áreas

## 🏗️ Arquitectura de Microservicios

El sistema está compuesto por los siguientes microservicios:

### 🌐 API Gateway (`api_gateway`)
- **Puerto**: 8020
- **Función**: Punto de entrada único para todas las peticiones
- **Tecnología**: Flask + Requests

### 📋 Gestión de Pedidos (`gestion_pedidos`)
- **Puerto**: 5000
- **Función**: Manejo de órdenes y pedidos de clientes
- **Base de datos**: SQLite

### 📦 Gestión de Inventarios (`gestion_inventarios`)
- **Puerto**: 3033
- **Función**: Control de stock y productos

### 🛒 Gestión de Compras (`gestion_compras`)
- **Puerto**: 4043
- **Función**: Optimización de procesos de compra

### 📊 Monitor (`monitor`)
- **Puerto**: 4053
- **Función**: Monitoreo del sistema y métricas
- **Dependencia**: RabbitMQ

### 🐰 RabbitMQ
- **Puerto**: 5672 (AMQP), 15672 (Management UI)
- **Función**: Sistema de mensajería entre microservicios

## 🛠️ Tecnologías Utilizadas

- **Python 3.12+** - Lenguaje de programación principal
- **Flask** - Framework web para microservicios
- **Docker** - Containerización de servicios
- **Docker Compose** - Orquestación de contenedores
- **RabbitMQ** - Sistema de mensajería
- **SQLite** - Base de datos para pedidos
- **Requests** - Cliente HTTP para comunicación entre servicios

## 🚀 Instalación y Ejecución

### Prerrequisitos
- Docker y Docker Compose instalados
- Python 3.12+ (para desarrollo local)

### Ejecutar con Docker Compose

1. Clona el repositorio:
```bash
git clone https://github.com/Migue765/cpp-proyect-cloud-1.git
cd cpp-proyect-cloud-1
```

2. Construye y ejecuta todos los servicios:
```bash
docker-compose up --build
```

3. Los servicios estarán disponibles en:
- **API Gateway**: http://localhost:8020
- **Gestión de Pedidos**: http://localhost:5000
- **Gestión de Inventarios**: http://localhost:3033
- **Gestión de Compras**: http://localhost:4043
- **Monitor**: http://localhost:4053
- **RabbitMQ Management**: http://localhost:15672

### Desarrollo Local

Para cada microservicio, puedes ejecutarlo localmente:

```bash
cd api_gateway
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

## 📡 API Endpoints

### A través del API Gateway (Puerto 8020)

```bash
# Ejemplo de uso del API Gateway
GET    /api/pedidos/health
POST   /api/pedidos/crear
GET    /api/inventarios/productos
POST   /api/compras/optimizar
GET    /api/monitor/metricas
```

## 🐳 Estructura de Docker

Cada microservicio incluye:
- `Dockerfile` - Configuración del contenedor
- `requirements.txt` - Dependencias de Python
- `app.py` - Aplicación principal

## 📊 Monitoreo

El sistema incluye:
- **RabbitMQ Management UI** para monitorear colas de mensajes
- **Microservicio Monitor** para métricas del sistema
- **Logs centralizados** a través de Docker

## 🔧 Configuración

### Variables de Entorno

- `DATABASE_HOST` - Host de la base de datos (pedidos)
- Configuración de puertos en `docker-compose.yml`

## 🧪 Testing

Para ejecutar pruebas en cada microservicio:

```bash
cd <microservicio>
python -m pytest tests/
```

## 📄 Documentación Adicional

### Historias de usuario
- [HUs CPP](https://github.com/users/Migue765/projects/1)

### Modelos de arquitectura
- [Modelo de contexto](https://github.com/Migue765/ccp-proyect/wiki/Modelo-de-contexto)
- [Modelo de dominio](https://github.com/Migue765/ccp-proyect/wiki/Modelo-de-dominio)
- [Modelo de componentes](https://github.com/Migue765/ccp-proyect/wiki/Modelo-de-componentes)
- [Modelo de Despliegue](https://github.com/Migue765/ccp-proyect/wiki/Modelo-de-despligue)

## 🤝 Contribuciones

Este proyecto fue desarrollado como parte de un proyecto académico de arquitectura de software.

### Metodología de Desarrollo
- **Arquitectura**: Microservicios
- **Patrones**: API Gateway, Service Discovery
- **Comunicación**: HTTP REST + Message Queues
- **Despliegue**: Containerización con Docker

## 📋 Roadmap

- [ ] Implementar autenticación y autorización
- [ ] Añadir métricas avanzadas y dashboards
- [ ] Implementar circuit breakers
- [ ] Añadir tests automatizados
- [ ] Configurar CI/CD pipeline
- [ ] Implementar logging distribuido

## 📄 Licencia

Este proyecto fue desarrollado como parte de un proyecto académico en la Universidad de los Andes.

## 👥 Equipo de Desarrollo

| Integrantes                             |  Correo | GitHub |
|-----------------------------------------|---------|--------|
| Juan Mejía | je.mejiai1@uniandes.edu.co | [@JUANES545](https://github.com/JUANES545) |
| Jazmin Cordoba | jn.cordobap1@uniandes.edu.co | [@JazminCorAndes](https://github.com/JazminCorAndes) |
| Natalia Arandio | a.arandio@uniandes.edu.co | [@nataliaarandio](https://github.com/nataliaarandio) |
| Miguel Gómez | ma.gomeza1@uniandes.edu.co | [@Migue765](https://github.com/Migue765) |

---

⭐ **Si te gusta este proyecto, no olvides darle una estrella!**
