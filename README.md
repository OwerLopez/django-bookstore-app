<div align="center">

<img src=".github/assets/banner.svg" alt="Bookstore — base de una librería online en Django" width="100%">

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4-092E20?logo=django&logoColor=white)
![Status](https://img.shields.io/badge/status-archivado-lightgrey)

</div>

> **Repositorio archivado.** Proyecto de 2023 del curso de Programación Web (UNSA). Contiene el proyecto Django base y el documento de planificación del equipo. Queda como registro histórico.

## Qué contiene

| Ruta | Contenido |
|---|---|
| `libreria_project/` | Proyecto Django con configuración, `urls.py` (admin habilitado) y `manage.py` |
| `Planificacion.docx` | Planificación del equipo: alcance de la librería (catálogo, carrito, pedidos), roles y cronograma |

## Ejecutar

```bash
cd libreria_project
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver        # http://127.0.0.1:8000/admin
```

## Equipo

Jose Alonzo Gordillo · Ower Lopez Arela · Rommel Chambi
