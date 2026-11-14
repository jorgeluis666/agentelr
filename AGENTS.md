# agentelr.limaretail.com

La app del demo del agente de Lima Retail. Se publica sola en GitHub Pages con cada push a `main`.

Dos reglas que no se negocian:

- **El repositorio es público.** Aquí no entra un dato de un cliente, un identificador de Drive o
  de Sheets, una clave ni un token. Lo que necesite secreto vive en las Edge Functions de LR Suite.
- **El `CNAME` viaja en cada publicación.** Si un despliegue sube sin él, GitHub da por quitado el
  dominio propio y el sitio vuelve a `jorgeluis666.github.io`.

El plan del proyecto (fases, captura, topes del demo) está fuera de este repositorio, en la carpeta
privada de LR Suite.
