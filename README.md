# LumaBottle con Vue

Landing page creada con Vue.

```bash
npm install
npm run dev
```

`index.html` carga `src/main.js`, `main.js` monta `App.vue` y `App.vue`
organiza los componentes ubicados en `src/components`.

Los estilos se organizan en `src/styles`. `index.css` importa un archivo por
seccion y `base.css` contiene las variables del tema plomo con superficies
azules.

`ContactForm.vue` reutiliza `FormField.vue` para renderizar nombre, correo y
mensaje sin repetir la misma estructura.
