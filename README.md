# RaiPlay Sound Feed

Questo repository genera dei feed RSS per i programmi di RaiPlay Sound, e sono generati automaticamente tramite GitHub Actions e GitHub Pages. In modo da potersi abbonare/ascoltare su qualsiasi client podcast e non esclusivamente tramite l’app RaiPlaySound.


## Podcast

| Programma | Feed RSS |
|----------|----------|
| GR Friuli Venezia Giulia | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/grfriuliveneziagiulia.xml |
| GR Lombardia | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/grlombardia.xml |
| GR Puglia | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/grpuglia.xml |
| GR Sicilia | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/grsicilia.xml |
| GR1 | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/gr1.xml |
| GR2 | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/gr2.xml |
| Radio anch'io | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/radioanchio.xml |
| Radio3 Scienza | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/radio3scienza.xml |
| Sei gradi | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/seigradi.xml |
| Trenta minuti | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/radio3trentaminuti.xml |
| Wikiradio. Le voci della storia | https://giuliomagnifico.github.io/raiplaysound-feed/rss/programmi/wikiradiolevocidellastoria.xml |

## Audiolibri

| Audiolibro | Feed RSS |
|------------|----------|
| Arancia meccanica | https://giuliomagnifico.github.io/raiplaysound-feed/rss/audiolibri/aranciameccanica.xml |
| Cuore di tenebra | https://giuliomagnifico.github.io/raiplaysound-feed/rss/audiolibri/cuoreditenebra.xml |
| Il grande Gatsby | https://giuliomagnifico.github.io/raiplaysound-feed/rss/audiolibri/ilgrandegatsby.xml |
| Racconti di Italo Calvino | https://giuliomagnifico.github.io/raiplaysound-feed/rss/audiolibri/raccontidiitalocalvino.xml |
| Ventimila leghe sotto i mari | https://giuliomagnifico.github.io/raiplaysound-feed/rss/audiolibri/ventimilaleghesottoimari.xml |

## Abbonarsi o aggiungere un feed

Per abbonarsi basta copiare l'URL del feed dalla tabella nel lettore podcast.

Per aggiungere programmi o audiolibri puoi forkare il repository e aggiungere manualmente i feed, oppure aprire una Pull Request modificando [static.ts](https://github.com/giuliomagnifico/raiplaysound-feed/blob/main/src/static.ts), esempio:

```ts
{
  title: "Radio3 Scienza",
  path: "programmi/radio3scienza"
}
```

oppure per un audiolibro:

```ts
{
  title: "Arancia meccanica",
  path: "audiolibri/aranciameccanica"
}
```

> [!NOTE]
> La tabella con i feed o audiolibri nuovi si aggiorna automaticamente con il nuovo feed, in ordine alfabetico, quando viene eseguita la Action. Non aggiungere o modificare manualmente la tabella.

## Aggiornamento ogni ora

I feed vengono aggiornati automaticamente tramite GitHub Actions ogni ora e viene controllata la validità degli URL vecchi ogni 14 giorni.

## INFO

Questo progetto è un'evoluzione di un mio [precedente repository](https://github.com/giuliomagnifico/raiplay-feed), il quale aveva il problema di non risolvere correttamente il redirect ed era quindi necessario scaricare il file prima di riprodurre certi podcast. Adesso gli URL vengono risolti fino alla CDN finale Rai, evitando i problemi causati dai redirect `relinkerServlet.htm` con alcuni client podcast, ad esempio [Pocket Casts](https://pocketcasts.com/).


> [!TIP]
> È una versione modificata del repository [frammenti/raiplaysoundrss](https://github.com/frammenti/raiplaysoundrss), costruita per poter funzionare usando solo GitHub, in modo da essere indipendente da un server esterno.

