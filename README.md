# DSV GIT LABORATORIO (Base)

Estructura base para el laboratorio del Módulo 1 de Control de Versiones (Git + GitHub).

<details>
  <summary><strong>Estructura del proyecto</strong></summary>
  
```text
dsv-git-laboratorio/
├── README.md
├── .gitignore
└── site/
    ├── index.html
    ├── assets/
    │   ├── css/
    │   │   ├── style.css
    │   │   └── style-paleta-organizacional.css
    │   │   
    │   └── img/
    │       ├── logo-fisc.svg
    │       └── logo-utp.svg
    └── alumnos/
        └── apellidos-nombre/
            ├── about-apellidos-nombre.html
            └── assets/
                ├── css/
                │   └── style-apellidos-nombre.css
                └── img/
                    └── foto-apellidos-nombre.jpg

</details> ```

## Contenido

- `site/index.html` – Página principal
- `site/assets/css/style.css` – Estilos base
- `site/alumnos/` contiene subcarpetas por estudiante: `apellidos-nombre/`.
- `.gitignore` – Ignora configuración de VS Code y archivos comunes

## Uso sugerido

1. Clona este repositorio en tu equipo.
2. Crea una rama por funcionalidad (ej. 'feature/perfil-perez-juan').
   El slash (/) es muy común para agrupar ramas por tipo o propósito, como si fueran carpetas:
   feature/perfil-juan.perez
   fix/navbar-colores
   hotfix/login-timeout
   release/1.2.3
   Estos nombres no crean carpetas reales, pero en GitHub/GitLab las verás agrupadas y facilita ordenar el trabajo.
3. Realiza cambios y confirma con mensajes claros en los commits.
4. Fusiona a `main` mediante Pull Request.
