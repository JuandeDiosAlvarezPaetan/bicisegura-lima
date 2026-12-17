<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/portada-dark.svg">
  <img src="docs/portada-light.svg" alt="BiciSegura Lima: mapa de ciclovías, riesgos y estacionamientos" width="100%">
</picture>

# BiciSegura Lima

[![CI/CD](https://github.com/JuandeDiosAlvarezPaetan/bicisegura-lima/actions/workflows/ci-cd.yml/badge.svg?branch=main)](https://github.com/JuandeDiosAlvarezPaetan/bicisegura-lima/actions/workflows/ci-cd.yml)

Mapa web para ciclistas de Lima: muestra el estado de las ciclovías, las zonas con incidentes y los estacionamientos cercanos. Proyecto académico con datos simulados.

**[Abrir el mapa](https://juandediosalvarezpaetan.github.io/bicisegura-lima/)**

![Mapa de Lima con ciclovías por estado, incidentes y estacionamientos](docs/mapa.jpg)

## Objetivos

- Ayudar a elegir una ruta según el estado de la ciclovía y los incidentes de la zona.
- Permitir que cada ciclista reporte un problema desde el mapa.
- Practicar un flujo de entrega completo: pruebas, análisis de seguridad y despliegue automático.

## Funcionalidades

- Ciclovías coloreadas según su estado: bueno, regular o malo.
- Reporte de robos, accidentes, vías invadidas y tramos en mal estado.
- Nivel de riesgo por zona, según los incidentes validados en un radio de 300 m.
- Búsqueda de estacionamientos a menos de 500 m, ordenados por distancia (fórmula de Haversine).

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Interfaz | HTML, CSS, JavaScript, Leaflet, OpenStreetMap |
| Pruebas y calidad | Jest (17 pruebas), ESLint |
| Seguridad | CodeQL, gitleaks, npm audit, Dependabot |
| Entrega | GitHub Actions, GitHub Pages |

## Alcance actual

No hay backend: los reportes se guardan en el navegador de cada usuario (`localStorage`) y no se comparten. Las ciclovías, incidentes y estacionamientos iniciales son datos de ejemplo.

## Estructura

```
src/            Frontend (index.html, styles.css, app.js, utils.js, data.js)
tests/          Pruebas unitarias con Jest
scripts/        Script de build (copia src/ a dist/)
.github/        Pipeline CI/CD y Dependabot
```

## Ejecutar en local

```bash
npm ci
npm run lint
npm test
npm run build
```

Después abre `dist/index.html` en el navegador.

## Estrategia de ramas

| Rama | Uso |
| --- | --- |
| main | Producción. Cada push despliega a GitHub Pages. Solo recibe PRs desde test. |
| test | Pruebas e integración. El pipeline corre las pruebas y la seguridad, pero no despliega. |
| feature/HUxx-... | Una rama por historia de usuario; se fusiona en test mediante PR. |

## Pipeline CI/CD (.github/workflows/ci-cd.yml)

| Etapa | Qué hace |
| --- | --- |
| Build y pruebas | `npm ci`, ESLint con reglas de seguridad, 17 pruebas Jest con cobertura y build a `dist/` |
| Seguridad | gitleaks (secretos), `npm audit` (dependencias) y CodeQL (SAST) |
| Despliegue | Publica `dist/` en GitHub Pages, solo en push a main y si las etapas anteriores pasaron |

## Seguridad implementada

- **SAST:** CodeQL analiza el JavaScript en cada push y PR. Los hallazgos aparecen en Security > Code scanning.
- **Dependencias:** `npm audit --audit-level=high` corta el pipeline si hay vulnerabilidades altas, y Dependabot abre PRs semanales con las actualizaciones.
- **Secretos:** gitleaks revisa todo el historial de commits.
- **Linter de seguridad:** eslint-plugin-security.
- **En la app:**
  - Política CSP que solo permite scripts propios y de unpkg.
  - Integridad SRI en Leaflet.
  - Escape de HTML en el texto que escribe el usuario, para evitar XSS.
  - Validación de los reportes: tipo permitido, ubicación dentro de Lima y máximo 280 caracteres.
