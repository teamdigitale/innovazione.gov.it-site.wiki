## Come iniziare

Il progetto è compilato attraverso il generatore di siti statici [Middleman](https://middlemanapp.com/).

Per installare l’ambiente necessario allo sviluppo è necessario avere installato sul proprio sistema i seguenti _package manager_:

* [Bundler](https://bundler.io/)
* [Yarn](https://yarnpkg.com/)

Una volta installati i _package manager_, è necessario eseguire i seguenti comandi:

```sh
bundle
yarn
```

e creare un file di configurazione `.env` personalizzato per la propria macchina:

```sh
BUILD_ENV=production
BASE_URL=http://localhost:4567/
DATO_API_TOKEN={{inserire la chiave API di sola lettura da DatoCMS}}
```

Il sito può essere testato in ambiente locale eseguendo il seguente comando:

`bundle exec middleman`

In questo modo il sito sarà disponibile all’indirizzo http://localhost:4567/.

## Maggiori informazioni

Per ulteriori dettagli di implementazione del sito si può fare riferimento al menù laterale.
