# Tarjetas digitales IASYN

Página pública: https://andagoya2025-design.github.io/tarjetas/

## Cómo está ordenado

```
tarjetas/
├── index.html        → Portada pública de venta (planes y precios). Debe quedarse afuera.
├── generador/        → Centro de control: llenas datos y copias la tarjeta. No compartir.
├── crear/            → PÚBLICO: el cliente diseña su tarjeta en vivo, elige plan, envía su diseño por WhatsApp y paga en la plataforma.
├── disenos/          → Vitrina de los 5 diseños (ejecutiva, elegante, minimal, portada, vibrante).
├── assets/           → tarjeta.css + tarjeta.js: el diseño común de TODAS las tarjetas. Cambiar aquí cambia todas.
├── plantilla/        → Tarjeta de ejemplo / plantilla maestra (bloque DATOS arriba, campo diseno).
└── clientes/
    ├── sonrisa/index.html
    ├── panaderia-lucy/index.html
    └── ...           → Una carpeta por cliente.
```

## Link de cada cliente

https://andagoya2025-design.github.io/tarjetas/clientes/NOMBRE-CARPETA/

## Reglas para el nombre de carpeta

- Minúsculas, sin espacios, sin tildes ni ñ, con guiones: `dra-maria-lopez`
- No empezar con guion bajo `_` (GitHub Pages ignora esas carpetas).

## Registro de clientes

| Carpeta | Cliente | Plan | Precio | Fecha | Pagado |
|---|---|---|---|---|---|
| (ejemplo) sonrisa | Estudio Dental Sonrisa | Pro | $35 | 2026-12-03 | No |
