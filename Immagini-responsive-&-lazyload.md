## URL delle immagini
DatoCMS utilizza imgix per offrire le immagini caricare. Nell'esempio sottostante viene utilizzato il metodo `.url()` su un campo image_cover dell'oggetto page.

I parametri richiesti sono relativi a larghezza, altezza, tipo di ridimensionamento (ritaglio entro le dimensioni specificate), con compressione automatica.

```ruby
page.image_cover.url(w: 719, h: 350, fit: 'crop', auto: 'compress')
```
Per informazioni sull'utilizzo delle immagini su Middleman con DatoCMS https://www.datocms.com/docs/middleman/image-manipulation

Per informazioni dettagliate sui possibili parametri https://docs.imgix.com/apis/rendering

## srcset
Standard usato per definire una mappa di URL in base al breakpoints

## lazysizes
Libreria JS usata per il caricamento asincrono https://github.com/aFarkas/lazysizes

## lqip_data_url
Offerto dalla gemma middleman-dato che permette di generare e includere l'immagine di preview nel codice della pagina, prima che venga caricata l'immagine della dimensione corretta. https://www.datocms.com/docs/middleman/image-manipulation

## proxy_image_tag
Helper costruito image_tag di Ruby per richiamare le immagini dal dominio corretto.

## Esempio
```ruby
    = proxy_image_tag page.image_cover.lqip_data_url(w: 10, h: 4,
      fit: "crop"), data: {"sizes": "100vw",
        "src": page.image_cover.url(w: 2500, h: 750,
          fit: "crop", auto: "compress"),
        "srcset": "#{page.image_cover.url(w: 480, h: 350,
          fit: 'crop', auto: 'compress')} 480w,
        #{page.image_cover.url(w: 719, h: 350,
          fit: 'crop', auto: 'compress')} 719w,
        #{page.image_cover.url(w: 1023, h: 450,
          fit: 'crop', auto: 'compress')} 1023w,
        #{page.image_cover.url(w: 1500, h: 550,
          fit: 'crop', auto: 'compress')} 1500w,
        #{page.image_cover.url(w: 1920, h: 650,
          fit: 'crop', auto: 'compress')} 1920w,
        #{page.image_cover.url(w: 2500, h: 750,
          fit: 'crop', auto: 'compress')} 2500w"},
      class: "lazyload d-block w-100",
      alt: page.image_cover.alt
```