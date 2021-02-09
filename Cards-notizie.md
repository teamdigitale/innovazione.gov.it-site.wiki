# Cards per le notizie

Tutti gli elementi di tipo notizia vengono presentati con delle card. Questi elementi sono:
- gli articoli (articles)
- comunicati stampa (press_releases)
- interventi (participations)
- interviste (interviews)
- articoli medium (medium_articles)
- avvisi pubblici (announcements)

Ci sono dei partial sia per le singole card che contengono questi elementi che per i diversi layout con cui vengono presentati. I tre layout principali sono:
 1. Liste di 3 elementi orizontale con o senza swiper in mobile
 2. Liste di 3 elementi verticali con o senza swiper in mobile
 3. Elementi "in evidenza" in alto alla homepage e alla pagina inistro

## 1. Layout orizontale

Per inserire un layout con 3 card horizontali occorre inserire il partial `partials/cards-horizontal-list.html` passando la collezioni di elementi da usare per le card come valore per la variabile `items`. 

Per ogni elemento il partial applica il card appropriato al tipo di elemento in maniera automatica.

### Variabili locali (`locals`)

E' possibile pasare una stringa per il titolo della sezione di card con la variabille `title`.

In più, per gli elementi di tipo `announcement` è possibile passare un booleano per la variabile `hide_shadow` che di default ha il valore `false`.

Invece per gli elementi di tipo`article`, `press_release`, `interview` e `participation` è possibile pasare dei valore specifici per le seguenti variabili:
- `large_title` (boolean, default `nil')
- `medium_title` (boolean, default `nil')
- `special_subtitle` (stringa, default `nil`, se viene passata come `true` viene mostrata la fonte (`source`) per gli elementi di tipo `interview`)
- `hide_image` (boolean, default `nil`)
- `unequal_height` (boolean, default `nil`, passare `true` per avere card di altezza diversa)
- `show_item_type` (boolean, default `nil`, passare `true` per mostrare il tipo di elemento in alto a sinistra, e.g. `articolo` o `comunicato stampa`, ecc.)
- `hide_shadow`(boolean, default `nil`, passare `true` per togliere l'ombreggiatura della card)
- `hide_tags` (boolean, default `false`, passare `true` per nascondere i tags in fondo allineati a destra).

### Mobile view

Il layout orizontale a 3 colonne viene mostrato con le card inserite dentro uno swiper in mobile con 3 puntini sotto per la paginazione. Lo swiper è inserito richiamando il partial `partials/text-gallery-card e viene nascosto in desktop.

### Bottone `Scopri di più`

In centro sotto la lista orizontale a 3 colonne viene mostrato un bottone con label `Scopri di più`. E' necessario passare un valore per la variabile locale `btb_url` quando viene chiamato il partial `partials/cards-horizontal-list` in modo tale che questo valore venga a sua volta passato al parziale responsabile per inserire l'url giusto nel bottone.

## 2. Layout verticale

Per inserire un layout con 3 card verticali occorre inserire il partial `partials/cards-vertical-list.html` passando la collezioni di elementi da usare per le card come valore per la variabile `items`. Come nel caso del layout orizontale, il partial richiama il card appropriato ad ogni tipo di elemento in maniera automatica.

### Variabili locali (`locals`)

E' possibile pasare dei valori specific per le stesse variabili che per il layout orizontali (vedere sezione sopra).

### Mobile view

A differenza del layout orizzontale, il layout verticale non inserisce le card in uno swiper. Invece, le card vengono mostrate una sopra l'altra con una larghezza del 100%.

### Bottone `Scopri di più`

In centro sotto la colonna di card viene mostrato un bottone con label `Scopri di più`. Come per il layout orizzontale, anche nel caso del layout verticale è necessario passare un valore per la variabile locale `btb_url` quando viene chiamato il partial `partials/cards-vertical-list` in modo tale che questo valore venga a sua volta passato al parziale responsabile per inserire l'url giusto nel bottone.

## 3. Layout degli elementi in evidenza

Questi elementi si trovano in alto alla homepage e alla pagina ministro. In questo caso il layout è definito nel partial `partials/featured-news.html` che ha un control flow per 3 possibilità:

La prima è che ci sia un solo elemento nella sezione featured. In questo caso, l'elemento viene inserito in una card a tutta lunghezza richiamando il parziale `partials/card-featured`.

La seconda possibilità è che ci siano più di un elemento e che il primo dei due nella collezione abbia un'immagine (`image_cover`). In questo caso, l'elemento con l'immagine viene mostrato a sinistra con lunghezza di 8 colonne richiamando il parziale `partials/card-featured.html`, mentre il secondo viene mostrato a destra, senza immagine, richiamando il parziale `partials/card.html`.

Infine, se c'è più di un elemento nella collezione ma il primo non ha un'immagine, vengono mostrate due card con lunghezza di 6 colonne ciascuna richiamando il parziale `partials/card.html`.

### Variabili locali

Quando si inserisce il parziale `partials/featured-news.html` è possibile passare dei valori per 2 variabili:
- `title` (stringa, passare se si desidera mostrare un titolo per la sezione featured)
- `show_item_type` (boolean, default `nil`, passare `true` per mostrare il tipo di elemento in alto a sinistra)

## Card per i singoli elementi

Gli elementi di tipo `article`, `press_release`, `interview` e `participation` vengono presentati usando lo stesso partial: `partials/card.html`.

Invece, gli elementi di tipo `announcement` devono richiamare il partial `partials/card-avvisi-pubblici` e gli elementi di tipo `medium_Article` il partial `partials/card-medium-elements`.
