# Vistas 3x3 — Solución (2 modelos)

Versión estática (HTML/CSS/JS) para compartir con estudiantes: muestra el modelo 3D y las soluciones (lateral/alzado/planta) **siempre visibles**.

## Modelos incluidos

Por defecto: `I09` y `I12`.

Para cambiar los modelos, edita `SOLUTION_PIECE_IDS` en `app.js`.

## Controles

- Rotación táctil/mouse: siempre activa.
- Botón `Giroscopio`: activa control por sensor (en iPhone/iPad puede pedir permiso).

## Ejecutar en local

> No funciona bien con `file://` porque usa módulos ES.

Desde esta carpeta:

```bash
python -m http.server 5173 --bind 127.0.0.1
```

Luego abre:

`http://127.0.0.1:5173/index.html`

Nota: si tu Windows no reconoce `py`, usa `python` (como arriba).
