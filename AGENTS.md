---
description: Estructura estándar global para proyectos web/producto con app, brand design system y docs/reportes en HTML
---

# Estructura Estándar de Proyectos

Cuando se cree o trabaje en un proyecto web, sitio o producto con identidad visual propia, utiliza la siguiente estructura en la carpeta raíz del proyecto:

```text
<raiz-del-proyecto>/
├── <nombre_proyecto>/   # Repositorio Git del código fuente (app / sitio web)
├── design_system/       # Repositorio Git del Brand Design System (fuente de verdad)
├── docs/                # Documentación e informes en HTML autocontenido
└── .agents/rules/       # Reglas específicas del proyecto (opcional)
```

## 1. Carpeta del proyecto (`<nombre_proyecto>/`)
- Mantén el código de la aplicación o sitio web en su propia subcarpeta con su propio repositorio **Git**.
- No mezcles reportes, auditorías ni archivos del design system sueltos dentro de esta carpeta.

## 2. Brand Design System (`design_system/`)
- Mantén el **Brand Design System** en su propia carpeta `design_system/` con su propio repositorio **Git**.
- Incluye allí la fuente de verdad visual (`design.md`, `tokens.css`, `tokens.json` y `harness/` si aplica).
- Antes de crear o modificar cualquier archivo visual (HTML, PHP, CSS, JS) en `<nombre_proyecto>/`, consulta `design_system/` y usa sus variables CSS/tokens en lugar de hardcodear valores.
- Si se requiere un nuevo token o ajuste global de estilo, documéntalo primero en `design_system/`.

## 3. Documentación y Reportes (`docs/`)
- **Ubicación obligatoria:** Guarda todos los informes, auditorías y análisis (Impeccable, `synthetic-user-feedback`, análisis visual, accesibilidad, performance, etc.) dentro de `docs/` en la raíz del proyecto.
- **Formato:** Prioriza archivos `.html` autocontenidos que consuman los tokens de `design_system/tokens.css` (puedes acompañar con `.md` cuando aporte valor en control de versiones).
- **Índice actualizado:** Mantén un `docs/index.html` que permita navegar entre todos los reportes. Actualízalo cada vez que agregues, renombres o elimines un informe.
- **Perfiles separados:** En reportes de `synthetic-user-feedback`, separa la vista de cada perfil (persona) mediante pestañas o secciones independientes.

## 4. Reglas específicas (`.agents/rules/`)
- Si un proyecto tiene particularidades (nombres de carpeta, tipografías, stack, flujos propios), agrégalas en `.agents/rules/` dentro de la raíz del proyecto. Estas reglas tienen prioridad sobre este archivo global.
