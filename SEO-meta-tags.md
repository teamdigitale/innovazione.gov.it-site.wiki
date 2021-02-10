Gli attributi SEO meta sono gestiti su ciascuna risorsa creata nel CMS dove sia stato impostato il campo SEO.

Per una spiegazione del funzionamento dei campi SEO consultare la guida ufficiale: https://www.datocms.com/docs/content-modelling/seo-fields

La gestione degli attributi generali SEO si trova nell'area Contenuti, pagina Impostazioni.

Ogni template del frontend deve includere questo codice per fare in modo che gli tag della pagina siano presenti nel tag head.

```ruby
# templates/article.html.slim

- content_for(:head)
  == proxy_dato_meta_tags(page)
```