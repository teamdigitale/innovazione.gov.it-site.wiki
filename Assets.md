Di default, gli URL degli asset puntano a un URL di DatoCMS.

Gli asset di questo progetto vanno recuperati tramite un proxy
a "https://assets.innovazione.gov.it/".

Per questo motivo sono stati implementati degli helper:

* `proxy_link_to`,
* `proxy_image_tag`,
* `proxy_dato_meta_tags`.

che assegnano l'URL corretto del proxy.

Per questo motivo, sono da **evitare** gli helper di default:

* `link_to`,
* `image_tag`,
* `dato_meta_tags`.
