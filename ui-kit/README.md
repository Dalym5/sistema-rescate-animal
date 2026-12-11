# UI Kit · Sistema de Rescate y Adopción Animal

Librería de componentes de interfaz en **CSS3 puro** (sin frameworks) para la línea gráfica del sistema de gestión de rescates. Es la Actividad 5 de Desarrollo de Sistemas Informáticos (Universidad Técnica de Manabí).

## Archivos

| Archivo | Descripción |
|---|---|
| `style.css` | Variables, estilos base y todos los componentes |
| `index.html` | Página de demostración con cada componente |
| `README.md` | Esta guía de uso |

## Cómo usarlo

1. Copia `style.css` a tu proyecto.
2. Enlázalo en el `<head>` de cada página:

```html
<link rel="stylesheet" href="style.css">
```

3. Agrega las clases de los componentes a tu HTML.

## Variables (design tokens)

Todas están en `:root` de `style.css`. Cambia un valor y se actualiza en todo el sistema.

| Variable | Uso |
|---|---|
| `--color-primary` | Acciones principales |
| `--color-secondary` | Acciones secundarias y títulos |
| `--color-success` | Estados positivos |
| `--color-error` | Errores y acciones peligrosas |
| `--color-warning` | Advertencias y foco del enlace de salto |
| `--font-base` | Tipografía base |
| `--radius-sm`, `--radius-md`, `--radius-pill` | Bordes redondeados |
| `--shadow-card` | Sombra de las tarjetas |

La regla `box-sizing: border-box` se aplica a todos los elementos.

## Componentes

### Botones

Clase base `.btn` más un modificador.

```html
<button type="button" class="btn btn--primary">Reportar rescate</button>
<button type="button" class="btn btn--secondary">Ver detalles</button>
<button type="button" class="btn btn--danger">Eliminar caso</button>
```

Tienen estados `:hover`, `:focus`, `:focus-visible`, `:active` y `:disabled`.

### Formularios

Cada campo va dentro de `.form-field`, con su `label` asociado por `for`/`id`. El input y el select usan la misma clase `.form-control`.

```html
<div class="form-field">
  <label class="form-label" for="nombre">Nombre del animal</label>
  <input class="form-control" type="text" id="nombre">
</div>

<div class="form-field">
  <label class="form-label" for="especie">Especie</label>
  <select class="form-control" id="especie">
    <option>Perro</option>
    <option>Gato</option>
  </select>
</div>
```

Para mostrar un error agrega `form-control--error` al campo y un `<span class="form-error">` con el mensaje (enlazado con `aria-describedby`).

### Tarjetas

```html
<article class="card">
  <div class="card__media" aria-hidden="true">L</div>
  <div class="card__body">
    <h3 class="card__title">Luna</h3>
    <p class="card__meta">Perro mestizo · 2 años</p>
    <div class="card__badges">
      <span class="badge badge--high">Urgencia alta</span>
    </div>
  </div>
  <div class="card__footer">
    <button type="button" class="btn btn--primary">Ver caso</button>
  </div>
</article>
```

Para mostrarlas en cuadrícula adaptable, ponlas dentro de un contenedor `.grid`.

### Badges

| Clase | Significado |
|---|---|
| `.badge--high` | Urgencia alta |
| `.badge--medium` | Urgencia media |
| `.badge--low` | Urgencia baja |
| `.badge--info` | Estado informativo (ej. En tratamiento) |
| `.badge--done` | Estado finalizado (ej. Adoptado) |

```html
<span class="badge badge--high">Alta</span>
```

## Accesibilidad y responsive

- Foco visible en botones y campos, y enlace "Saltar al contenido".
- Etiquetas `label` asociadas a cada campo y `aria-invalid` en errores.
- Los badges de urgencia llevan un punto de color además del texto.
- Contraste de texto adecuado sobre los fondos de la paleta.
- Cuadrícula `auto-fit` y botones a todo el ancho en pantallas pequeñas.
- Respeta `prefers-reduced-motion`.

## Flujo de Git usado

```bash
git checkout develop
git checkout -b feature/ui-kit
git add index.html style.css README.md
git commit -m "feat: agrega UI kit con CSS3 puro"
git push -u origin feature/ui-kit
git checkout develop
git merge feature/ui-kit
git push origin develop
```
