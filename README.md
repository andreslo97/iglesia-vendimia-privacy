# Iglesia Vendimia Internacional - Politica de Privacidad

Pagina estatica para publicar la Politica de Privacidad de la aplicacion movil **Iglesia Vendimia Internacional** mediante GitHub Pages.

## Estructura

```text
/
├── index.html
├── styles.css
└── README.md
```

## Vista local

Abre `index.html` directamente en el navegador o usa cualquier servidor estatico simple.

## Publicar con GitHub Pages

1. Crea un repositorio en GitHub llamado:

```text
iglesia-vendimia-privacy
```

2. Sube estos archivos a la rama principal `main`.

3. En GitHub, entra a:

```text
Settings > Pages
```

4. En **Build and deployment**, selecciona:

```text
Source: Deploy from a branch
Branch: main
Folder: / (root)
```

5. Guarda los cambios.

La URL quedara con este formato:

```text
https://TU_USUARIO.github.io/iglesia-vendimia-privacy/
```

Para la cuenta `andreslo97`, la URL esperada seria:

```text
https://andreslo97.github.io/iglesia-vendimia-privacy/
```

## Reemplazar el logo

El encabezado incluye una marca temporal. Cuando tengas el logo final:

1. Agrega el archivo `logo.png` en la raiz del repositorio.
2. En `index.html`, reemplaza el contenido de `.brand-mark` por:

```html
<img src="logo.png" alt="Logo Iglesia Vendimia Internacional" class="brand-logo" />
```

## Personalizacion

Los colores principales estan definidos en `styles.css`:

```css
--background: #111111;
--primary: #d99a1e;
--text: #ffffff;
```
