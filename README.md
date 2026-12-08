# llunix.github.io

Sitio raíz de GitHub Pages. Sirve para:

- `.well-known/assetlinks.json`: verificación de la app de Android (Trusted Web Activity) de Llunix Studio Ink.
  Debe contener las huellas SHA-256 de la clave de PWABuilder y de la **firma de apps de Google Play**.
- `index.html`: redirige a la app, https://llunix.github.io/llunixstudioink/
- `.nojekyll`: para que GitHub Pages publique la carpeta `.well-known` (Jekyll ignora carpetas que empiezan por punto).
