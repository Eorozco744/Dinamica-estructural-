# Simulador de Dinámica Estructural — 1GDL

Simulador interactivo para sistemas de **un grado de libertad** con respuesta de traslación o rotación.

## Características

- Vibración libre: no amortiguada, subamortiguada, crítica y sobreamortiguada.
- Vibración forzada armónica.
- Resonancia para una carga armónica.
- Modelo 3D con Three.js.
- Respuesta temporal y espacio de fase con Chart.js.
- Ejemplos precargados y diseño adaptable.

## Publicación en GitHub Pages

1. Abre **Settings** del repositorio.
2. Selecciona **Pages**.
3. En **Build and deployment**, configura:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Guarda los cambios.

El sitio quedará disponible en:

[https://eorozco744.github.io/Dinamica-estructural-/](https://eorozco744.github.io/Dinamica-estructural-/)

## Ejecución local

```bash
python -m http.server 8000
```

Después abre `http://localhost:8000/index.html`.
