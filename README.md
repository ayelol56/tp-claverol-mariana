# Explorador de Episodios - Rick and Morty

Aplicación web desarrollada para la asignatura **Fundamentos de Desarrollo Web** (Ingeniería en Informática). Permite buscar y filtrar episodios de la serie *Rick and Morty* consumiendo su API REST pública.

**Autor:** Mariana Claverol · Fundamentos de Desarrollo Web · UCSA
**Variante del TP:** [C]

## Sitios publicados

- GitHub Pages: https://ayelol56.github.io/tp-claverol-mariana/
- Vercel: https://tp-claverol-mariana.vercel.app
## Captura

![Captura de la aplicación](img/captura2.png)

## Funcionalidades

* Búsqueda combinada por nombre del episodio y filtro por temporada (`S01` a `S05`).
* Renderizado dinámico de tarjetas mediante manipulación segura del DOM (`createElement` y `textContent`).
* Gestión de estados de interfaz: indicador de carga, manejo de respuestas `404` como «sin resultados» y captura de errores de red.
* Persistencia automática de la última búsqueda realizada utilizando `localStorage`.
* Diseño adaptable (*responsive*) construido con CSS Grid, Flexbox y variables CSS.

## Tecnologías

- HTML5, CSS3, JavaScript (ES6+)
- Fetch API
- localStorage
- API de Rick and Morty


## Estructura del proyecto

```
tp-claverol-mariana/
├── index.html        # Página principal
├── README.md         # Documentación técnica
├── .gitignore        # Archivos excluidos del repositorio
├── css/              # Estilos de la aplicación
├── js/               # Lógica: consumo de la API y manejo del DOM
└── img/              # Imágenes del proyecto
```

## Cómo ejecutarlo localmente

1. Clonar el repositorio:
   ```
   git clone https://github.com/ayelol56/tp-claverol-mariana.git
   ```
2. Abrir `index.html` en el navegador (o con Live Server).

## Despliegue

La aplicación se publica desde la rama `main` en GitHub Pages y en Vercel/Netlify. Ambas plataformas están conectadas al repositorio, por lo que cada `git push` a `main` actualiza los sitios automáticamente.