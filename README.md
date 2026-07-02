# Proyecto Django CRUD: Empleados y Cargos

Este proyecto implementa un CRUD para administrar empleados y cargos en Django.

## Mejoras realizadas en esta versión

1. Se mejoró el apartado visual de todo el sistema:
   - Página de inicio más presentable.
   - Tarjetas para acceder a cada módulo.
   - Menú superior más limpio.
   - Tablas con mejor diseño.
   - Formularios más ordenados.
   - Botones diferenciados para crear, editar, eliminar y volver.
   - Diseño responsivo básico.

2. Se separó el acceso a VBF y VBC desde Inicio:
   - Inicio ahora muestra dos apartados principales.
   - Apartado VBF contiene solo las rutas de Vistas Basadas en Funciones.
   - Apartado VBC contiene solo las rutas de Vistas Basadas en Clases.
   - Ya no se mezclan Cargos VBF, Empleados VBF, Cargos VBC y Empleados VBC en el mismo menú principal.

## Estructura principal

- `config/`: configuración principal del proyecto Django.
- `empleados/models.py`: modelos Cargo y Empleado.
- `empleados/forms.py`: formularios CargoForm y EmpleadoForm.
- `empleados/views.py`: vistas VBF y VBC.
- `empleados/urls.py`: rutas del proyecto separadas por VBF y VBC.
- `empleados/templates/empleados/`: plantillas HTML.
- `empleados/fixtures/datos_iniciales.json`: datos de prueba.

## Comandos para ejecutar

Crear entorno virtual:

```bash
py -m venv env
```

Activar entorno virtual en Windows:

```bash
env\Scripts\activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

Aplicar migraciones:

```bash
py manage.py migrate
```

Ejecutar servidor:

```bash
py manage.py runserver
```

Abrir en el navegador:

```text
http://127.0.0.1:8000/
```

## Datos de prueba

Esta versión ya incluye una base de datos SQLite con datos de prueba.

Si en algún momento borras la base de datos y deseas cargar los datos nuevamente, ejecuta:

```bash
py manage.py loaddata datos_iniciales
```

## Rutas principales

Inicio:

```text
http://127.0.0.1:8000/
```

Apartado VBF:

```text
http://127.0.0.1:8000/vbf/
```

Cargos VBF:

```text
http://127.0.0.1:8000/vbf/cargos/
```

Empleados VBF:

```text
http://127.0.0.1:8000/vbf/empleados/
```

Apartado VBC:

```text
http://127.0.0.1:8000/vbc/
```

Cargos VBC:

```text
http://127.0.0.1:8000/vbc/cargos/
```

Empleados VBC:

```text
http://127.0.0.1:8000/vbc/empleados/
```

## Explicación breve para el video

El proyecto administra empleados y cargos. Un cargo puede tener varios empleados, pero cada empleado pertenece a un solo cargo. El CRUD fue desarrollado de dos maneras: con Vistas Basadas en Funciones y con Vistas Basadas en Clases.

En la página de Inicio se puede elegir de forma separada el apartado VBF o el apartado VBC. Dentro de cada apartado se puede acceder a la gestión de cargos y empleados.

Las VBF permiten entender la lógica paso a paso porque cada operación se programa mediante funciones. Las VBC permiten reutilizar código y trabajar de forma más organizada usando clases genéricas de Django como ListView, CreateView, UpdateView y DeleteView.
