#Slim-lint

Per mantenere qualità nel codice e uniformità nel tempo, è stato adottato un controllo Lint specifico per Slim.

[Slim Lint](https://github.com/sds/slim-lint) è compreso nel bundle con `gem "slim_lint"`.

Sono state adottate delle convenzioni descritte nel file `slim-lint.yml`.
Riportiamo qui solo alcune soluzioni particolari utilizzate.

Gli errori più comuni sono

* Le righe non devono superare i 72 caratteri
* L'utilizzo di single e double quotes
* L'ottimizzazione di ruby in mezzo agli slim
* Controllo dell'indentazione non strutturale
* Whitespaces e trailing spaces
* Spaziature in funzioni, parametri e interpolazioni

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
