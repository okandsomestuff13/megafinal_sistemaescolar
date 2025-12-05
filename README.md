
# Sistema Escolar –  Full-Stack

### **Backend: Django REST Framework | Frontend: Angular**

### **CRUD Completo para Usuarios, Administradores, Maestros y Gestión Escolar**

Este proyecto es una plataforma escolar full-stack que permite administrar usuarios, roles, eventos académicos y operaciones generales dentro de un entorno educativo.
Incluye autenticación, permisos basados en roles, panel administrativo y un frontend moderno en Angular.

## Tecnologías Utilizadas

### **Backend (API REST) – Django**

* Python 3.12.10
* Django 5.2.7
* Django REST Framework
* MySQL (desarrollo) / PostgreSQL (producción)
* Autenticación mediante tokens tipo Bearer


### **Frontend – Angular**

* Angular 16
* Angular Material
* UI responsiva
* Servicios para consumir API REST
* Session Storage para autenticación
* Routing protegido por roles


---

## Funcionalidades Principales

### Gestión de Usuarios

* CRUD completo para:

  * **Administradores**
  * **Maestros**
  * **Alumnos**
* Validación de campos
* Permisos basados en roles
* Login con autenticación y token

### Gestión Académica

* Registro de eventos escolares
* CRUD completo para eventos escolares
* Visualización de estadísticas

### Seguridad

* Tokens Bearer
* Middleware de autorización
* CORS configurado correctamente

### Interfaz (Frontend)

* Dashboard dinámico
* Tablas paginadas
* Componentes reutilizables

---

##  Estructura del Proyecto

```
proyecto-web/
│
├── dev_sistema_escolar_api/     # Backend Django
│   ├── models/                  # Modelos de BD
│   ├── views/                   # Lógica de la API
│   ├── serializers/             # Serialización DRF
│   ├── urls.py                  # Rutas del backend
│   ├── settings.py              # Configuración (CORS, DB, Tokens)
│   └── ...
│
└── dev-sistema-escolar-webapp/  # Frontend Angular
    ├── src/
    │   ├── app/
    │   │   ├── components/      # Pantallas CRUD
    │   │   ├── services/        # Conexión API
    │   │   ├── layouts/         # Estructuras del dashboard
    │   │   └── guards/          # Protección de rutas
    │   └── ...
    └── angular.json
```

---

## Instalación y Ejecución

###  **1. Backend – Django**

1. Crear y activar entorno virtual:

```bash
python -m venv env
env\Scripts\activate
```

2. Instalar dependencias:

```bash
pip install -r requirements.txt
```

3. Configurar la base de datos en `my.cnf.local` (o usar .env)

4. Migrar:

```bash
python manage.py migrate
```

5. Ejecutar servidor:

```bash
python manage.py runserver
```

---

### **2. Frontend – Angular**

1. Instalar dependencias:

```bash
npm install
```

2. Ejecutar el servidor Angular:

```bash
ng serve -o
```

---


## Autoría

Proyecto desarrollado por **Dayra Diaz Serrano**
Facultad de Ciencias de la Computación – BUAP
2025


