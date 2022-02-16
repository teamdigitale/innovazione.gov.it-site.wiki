La ricerca del progetto è una funzione offerta da DatoCMS. Per una spiegazione dettagliata del fuzionamento consultare la guida ufficiale https://www.datocms.com/docs/site-search

## Componente di ricerca
Il progetto include una versione customizzata del widget di ricerca offerto da DatoCMS https://github.com/datocms/datocms-search

Il codice javascript del widget customizzato è incluso in questo percorso: 
`javascripts/plugins/datocms-search.widget.js`

Il tema base del widget è incluso in questo file:
`stylesheets/plugins/_datocms.scss`

La personalizzazione di questo stile, per uniformarsi all'aspetto grafico del tema è stata scritta in questo file:
`stylesheets/custom/_mid-search.scss`

## Escludere parti di frontend dalla ricerca
E' possibile impostare un data-attribute sui tag HTML per evitare che il contenuto sia indicizzato durante l'operazione di spidering. Questo è particolarmente importante nelle parti di layout del frontend come header e footer che contengono i menù di navigazione.

```ruby
footer#footer.it-footer data-datocms-noindex=true
  .it-footer-main
```