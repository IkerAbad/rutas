# rutas

Aplicación Angular 15 (febrero de 2023) para practicar el enrutado: dos páginas, `home` y `about`, con un menú de navegación y una redirección de la ruta vacía a `home`.

## Qué hay

- `app-routing.module.ts` con las rutas `/home`, `/about` y la redirección desde `/`.
- Componentes `HomeComponent` y `AboutComponent`, y un menú con `routerLink` en `app.component.html`.
- `ng build` compila sin errores.

## Cómo probarlo

```
npm ci
npx ng serve
```

y abre `http://localhost:4200/`.

## Licencia

MIT, ver [LICENSE](LICENSE).

---

# rutas (English)

An Angular 15 app (February 2023) to practice routing: two pages, `home` and `about`, with a navigation menu and a redirect from the empty path to `home`.

## What's inside

- `app-routing.module.ts` with the `/home` and `/about` routes and the redirect from `/`.
- `HomeComponent` and `AboutComponent`, and a `routerLink` menu in `app.component.html`.
- `ng build` compiles without errors.

## Trying it

```
npm ci
npx ng serve
```

then open `http://localhost:4200/`.

## License

MIT, see [LICENSE](LICENSE).
