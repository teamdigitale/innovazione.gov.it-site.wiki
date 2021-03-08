## Gemfile

Ogni progetto generato con `Middleman` ha un Bundler `Gemfile` dove vengono specificate le dipendenze. Siccome lo stesso `Middleman` è una `gem` di Ruby, essa viene definita (insieme alla versione di Middleman in uso) nel `Gemfile`.

Tutte le altre librerie e plugins `gem` in uso dentro il progetto si trovano nel `Gemfile`.


## Struttura file Middleman

```
data/
lib/
locales/
source/images/
source/javascripts/
source/layouts/
source/partials/
source/stylesheets/
source/templates/
config.rb
```

Nella cartella `source` sono inoltre presenti i file delle favicon, generati da https://realfavicongenerator.net/

## config.rb
Il file config.rb si occupa della completa configurazione di Middleman. In particolare vengono svolte queste operazioni:

* Attivazione e configurazione di i18n per la localizzazione
* Attivazione e configurazione delle gemme middleman-dato, middleman-paginate, middleman-search_engine_sitemap, middleman-livereload, redcarpet
* Definizione dei PresentationHelpers, per la gestione delle collezioni
* Definizione degli helpers per utilizzare le collezioni nei templates
* Configurazione dei proxies per generare le pagine
* Integrazione con webpack per la gestione degli assets

Sono inoltre inclusi ulteriori helpers, definiti in questi file:

`lib/image_helpers.rb`
`lib/path_helpers.rb`
`lib/text_helpers.rb`

## Partial di Middleman

I partial sono dei file ERB (embedded ruby code, in questo caso usiamo il linguaggio `slim`) in cui viene scritto un componente grafico (e.g. una card, header, sidebar, footer, ecc.) che può essere aggiunto in qualsiasi template o layout. In questo modo, il contenuto di un partial può essere usato più volte senza duplicare il codice, e il componente può essere modificato per l'intero sito cambiando il codice in un singolo partial.

Note:
- Il nome dei partial inizia sempre con un trattino basso.
- Un partial (per esempio il partial `_file-name.html.slim`) viene inserito dentro un template o layout con il codice
```ruby
= partial "partials/file-name"
```
- E' possibile passare valori specifici per le variabili locali dentro i partial. Per esempio, se il partial `_file-name.html.slim` ha una variabile con nome `title` che riceve un valore di tipo stringa, è possibile definire la variabile in questo modo:
```ruby
= partial "partials/file-name", locals: {title: "This is the title"}
```

Per maggiori informazioni, consultare la documentazione di Middleman sui partials in https://middlemanapp.com/basics/partials/
