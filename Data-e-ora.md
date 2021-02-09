# Data e ora

GLi oggetti Data che venngono forniti dal CMS, sono gestiti generalmente tramite un partial `_formatted_date.html.slim` che si aspetta due parametri:

- date: l'oggetto data (obbligatorio)
- show_time: true (opzionale)
  
```slim
= partial "partials/formatted-date",
           locals: {date: announcement.updated_at}
```
Nel file `config.rb` è definita una variabile di ambiente per impostare il timezone in modo corretto. Purtroppo non è stato possibile mettere questa variabile nel file `.env` perché su Vercel TZ risulta essere una chiave privata.

```ruby
 ENV["TZ"] = "Europe/Rome"
```
Nel file `it.yml` ci sono le traduzioni dei mesi:

```yaml
time:
    month_names:
      - Gennaio
      - Febbraio
      - Marzo
      - Aprile
      - ecc.
```
