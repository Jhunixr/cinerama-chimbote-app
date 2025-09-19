# Sistema de Gestión Cinerama

## Descripción
Sistema de gestión integral para cines que permite la administración de salas, venta de boletos y control de productos.

## Equipo
- **Kylver** - Líder Técnico / Product Owner
- **Alex** - Desarrollador Backend
- **Anthony** - Desarrollador Backend
- **Estraver** - Frontend/UX
- **Juan** - QA/DevOps

## Tecnologías
- Backend: Spring Boot
- Base de datos: MySQL
- Control de versiones: Git/GitHub

## Estructura del Proyecto
```
src/
├── main/
│   ├── java/
│   │   └── com/utp/cinerama/
│   │       ├── controller/
│   │       ├── model/
│   │       └── service/
│   └── resources/
└── test/
```

## Configuración Local
1. Clonar el repositorio
```bash
git clone https://github.com/Jhunixr/cinerama-chimbote-app.git
```

2. Instalar dependencias
```bash
mvn install
```

3. Ejecutar el proyecto
```bash
mvn spring-boot:run
```

## Flujo de Trabajo Git

### Ramas
- `main`: Rama principal de producción
- `develop`: Rama de desarrollo principal
- `feature/*`: Ramas de características
  - `feature/auth`: Sistema de autenticación
  - `feature/tickets`: Gestión de boletos
  - `feature/products`: Gestión de productos

### Proceso de Desarrollo
1. Crear rama feature desde develop
```bash
git checkout develop
git checkout -b feature/nueva-caracteristica
```

2. Realizar cambios y commits
```bash
git add .
git commit -m "tipo: descripción del cambio"
```

3. Subir cambios y crear Pull Request
```bash
git push origin feature/nueva-caracteristica
```

### Convenciones de Commits
- `feat`: Nueva característica
- `fix`: Corrección de bug
- `docs`: Cambios en documentación
- `style`: Cambios de formato
- `refactor`: Refactorización de código
- `test`: Añadir/modificar tests