L'aside viene mostrata in due versioni diverse, una per desktop ed una per mobile.

Mentre per la parte desktop l'aside è in `position: sticky` nella colonna sinistra, l'aside per mobile si posiziona come un *accordion* in `position: sticky` sopra il corpo dell'articolo, e rimane fissa in alto quando scrolliamo.


Nonostante la doppia implementazione, esiste un solo partial per questo componente, dove differenziamo *mobile* da *desktop*.

Questo componente viene inserito in diversi contesti, per esempio nell'indice delle categorie come negli articoli. Questo rende necessario che nel partial ci sia un po' di logica per gestire le diverse pagine dove inseriremo questo componente.

Il partial si chiama `_sticky-anchor.html.slim` e si presenta così:

## Variabili

La prima cosa che troviamo in testa al file sono le variabili:

``` ruby
ruby:
  page ||= nil
  categories ||= nil
  mobile ||= nil
  title ||= t("sections_nav_title")
  any_title_present = false
  if page.respond_to?(:content_blocks)
    page.content_blocks.each do |block|
      if block.respond_to?(:text_title) && block.text_title.present?
        any_title_present = true
      end
    end
  end
```

Descriviamo queste variabili:

- **page e categories**: Servono a capire se siamo su una pagina tipo Articolo o sulle categorie (**obbligatoria**).

- **mobile**: Variabile che definisce se vogliamo la versione mobile o desktop (**default: false**).

- **title**: Un titolo custom (**default: stringa I18n**).

- **any_title_present**: Definisce se, per le pagine, sia presente almeno un titolo, così da non mostrare l'aside nel caso non ci fossero *ancore*.

Il loop dopo controlla tra i titoli dei blocchi e, in caso trovasse almeno un titolo, aggiorna la variabile **any_title_present**.

## Contenuto condiviso
Essendo fondamentalmente due componenti diverss, lo slim cambierà sostanzialmente, ma la parte di contenuti è condivisa dalla variabile `content`, che usa il metodo `capture` per immagazzinare dello slim che verrà usato in entrambi i componenti.

``` ruby
- content = capture
  - if categories.present?
    - categories.each do |cat|
      li.nav-item
        = link_to cat.name,
          "##{cat.slug}",
          class: "nav-link pr-4",
          tabindex: "-1"

  - else
    - page.content_blocks.each do |block|
      - if block.respond_to?(:text_title) && block.text_title.present?
        li.nav-item
          = link_to block.text_title,
            "##{anchor_id(block.text_title)}",
            class: "nav-link pr-4",
            tabindex: "-1"
```
