# Agente LR

La página del demo del agente de Lima Retail, en `agentelr.limaretail.com`.

Hoy sirve una página de cortesía mientras se construye el demo. La captación vive en
`limaretail.com` (WordPress); esto es solo la app.

## Cómo se publica

Cada push a `main` dispara «Publicar Agente LR»: arma `_site`, le sella el commit al `index.html`,
lo sube a GitHub Pages y comprueba que el sitio en vivo sirve ese mismo commit. Si el sitio no trae
el sello, el workflow falla en vez de dejarte creer que publicó.

## El dominio

Un solo registro en la zona de `limaretail.com`:

    CNAME   agentelr   jorgeluis666.github.io

No un registro A, y no un «Subdominio» de cPanel: eso crearía una carpeta y un A al servidor.
