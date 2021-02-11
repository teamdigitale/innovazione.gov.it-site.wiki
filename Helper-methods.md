I helpers sono dei metodi che possono essere usati all'interno dei slim templates per semplificare acuni task come per esempio l'inserimento e manipulazione di link, tags e asset. La [documentazione sui helper di Middleman](https://middlemanapp.com/basics/helper-methods/) ha molte informazioni utili sui helper disponibili.

In più, è possibile definire custom helpers direttamente in `config.rb` nel blocco dei `helper`:
```ruby
helpers do
  def some_method
    # ...do something here...
  end
end
```
 oppure altrove nel progetto, per esempio nella cartella `lib`. In questo progetto sono stati definiti 3 moduli di helper nella cartella `lib`, i quali sono stati poi importati in `config.rb`:
```ruby
# config.rb
require "lib/path_helpers"
require "lib/image_helpers"
require "lib/text_helpers"
...

helpers do
  include PathHelpers
  include ImageHelpers
  include TextHelpers
  ...

end
```

I helper sono sempre accessibili dentro le viste ma non funzionano ovunque in `config.rb` se chiamati fuori dal block di helper. Per questo motivo c'è dentro `config.rb` un module con `PresentationHelper` con dei metodi accessibili ovunque nel config. Spesso è stato definito un `PresentationHelper` e dopo un helper normale che usa il `PresentationHelper` e in questo modo lo fa arrivare alle viste.

Molte collezioni di contenuti da Dato sono prima organizzate (sorted) o filtrate (con sotto-selezioni di elementi) dentro il block di `helpers` di `config.rb` prima di essere passate alle viste, per esempio usando i helper `visible_articles`, `visible_press_conferences`, `visible_announcements`, etc.