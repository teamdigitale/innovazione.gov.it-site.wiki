[Slim](http://slim-lang.com/) è il templating engine usato per scrivere html all'interno del template e dei partial Middleman.

Middleman imposta ERB come linguaggio di default ma abbiamo ritenuto slim più snello e leggibile e il risultato finale molto pulito.

Slim è compreso nel bundle con `gem "slim"`.

I file devono avere estensione `.html.slim` per essere interpretati.
I file il cui nome inzia con `_underscore`, non vengono generati in html ma vengono usati come file ausiliari per templating o per i partial.
I file dentro la cartella `templates` sono anch'essi ignorati come impostato in config.rb

    ignore "/templates/*"


## Le basi di slim

* I tag html sono senza <> e non richiedono chiusura </>
* Slim è rigoroso nell'indentazione senza la quale da errore di compilazione.
* Le classi iniziano con un punto `.nome-classe`. Una classe senza tag da per scontato che si tratti di un div
* Gli ID si asegnano con un cancelletto `#id-elemento`

Ad esempio:
```slim
  section#main-hero.hero
    h1 Titolo

  #main-hero.section.hero
    h1 title
```

Viene interpretato così:
```html
<section id="main-hero" class="hero">
  <h1>Titolo</h1>
</section>

<div id="main-hero" class="section hero">
  <h1>Titolo</h1>
</div>
```

## Slim e ruby

Slim si integra perfettamente con Ruby. La [documentazione](https://rdoc.info/gems/slim/Slim) è esaustiva per tutti. Riportiamo qui solo alcuni pattern usati più frequentemente nel progetto.

È possibile usare `#{}` come elemento per interpretare ruby in alcuni contesti.

```slim
  h1 page.title
  h1 = page.title
  h1 = "Titolo: #{page.title}"
```

Viene interpretato così:
```html
  <h1>page.title</h1>
  <h1>La Repubblica Digitale</h1>
  <h1>Titolo: La Repubblica Digitale</h1>
```
Gli attributi dei tag sono sempre identificati tramite un chiave=valore

```slim
  a href="/" target="_blank" Un link
```
```html
  <a href="/" target="_blank">Un link</a>
```

Anche gli attributi di un teg possono essere valorizzati con ruby.

```slim
    h1 aria-label=page.title = page.title
```

Le righe che inziano con - (meno) sono righe ruby e vengono ginorate nell'output html. Le righe ruby devono rispettare l'indentazione.

```slim
    - my_classes = "my-5 pb-5 text-center"

    - page.title.present?
      h1 class=my_classes = page.title
```
Questo pu essere scritto anche

```slim
      h1 class=my_classes = page.title if page.title.present?
```
In caso negativo, il tag non viene scritto nell'output html.


È possibile racchiudere più righe ruby attraverso l'apertura di una area definita con : (ruby: javascript: style:). In uesti casi, il simbolo - non è più necessario

```slim
  ruby:
    my_classes = "my-5 pb-5 text-center"
    title ||= page.title

  h1 class=my_classes = title
```

## Slim Lint

Per mantenere qualità nel codice e uniformità nel tempo, è stato adottato un controllo Lint specifico per Slim.

[Slim Lint](https://github.com/sds/slim-lint) è compreso nel bundle con `gem "slim_lint"`.

Sono state adottate delle convenzioni descritte nel file `slim-lint.yml`.
Gli errori più comuni sono:

* Le righe oltre le 72 colonne
* Utilizzo di single e double quotes
* Ottimizzazione di ruby in mezzo agli slim
* Controllo dell'indentazione non strutturale
* Whitespaces e trailing spaces
* Spaziature in funzioni, parametri e interpolazioni

Riportiamo qui solo alcune soluzioni particolari utilizzate.

## Righe entro i 72 caratteri

È comune che un tag possa avere numerose classi e attributi e quindi superare le 72 colonne standard. Questa eventualità è stata risolta in vari modi, a seconda dei casi

```slim
  .col-lg-2.pt-5.d-ml-flex.align-items-left.justify-content-lg-around
    p Testo
```
Può essere risolta grazie ad una variabile temporanea che 

```slim
  ruby:
    classes = %(col-lg-2
                pt-5 d-ml-flex align-items-left
                justify-content-lg-around)
  
    div class=classes
      p Testo
```
In alternativa è possibile agire dirattamente sull'attributo class del tag:
```slim
  div class=["col-lg-2",
              "pt-5", "d-ml-flex", "align-items-left",
              "justify-content-lg-around"].join(" ")
    p Testo
```

Per gestire gli attributi, slim permette di raggrupparli tra parentesi quadre e andare su più righe. Il seguente è anche un esempio di *formattazione non strutturale*, ovvero che è assolutamente visuale e, a differenza dell'indentazione dei tag, non compromette l'interpretazione dello slim:

```slim
  button [aria-controls="accordion-test"
          aria-expanded="false"
          data-target="#accordion-test"
          data-toggle="collapse"
          role="tab"]
    span Apri accordion
```