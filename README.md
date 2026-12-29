# PW-ARC

Proyecto web de Fernando Ivan Delgado Jimenez.

## Estructura

- `public/index.html` — página principal.
- `public/src/` — código fuente y recursos.

## Cómo probarlo

Abre `public/index.html` en el navegador o sirve la carpeta con un servidor estático:

```bash
npx serve public
```

## Mejoras aplicadas (2026-12-29)

- README con estructura y forma de ejecución.
- `.gitignore` para no subir dependencias ni archivos del sistema.

## Siguientes pasos sugeridos

- Separar estado, render e input: el render no debe mutar datos.
- Validar datos antes de mostrarlos y manejar errores de red con reintento seguro.
- Añadir pruebas para la lógica pura.
