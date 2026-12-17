# Development

# TAG speciali per post
Se vuoi far si che un post risulti in primo piano della home aggiungi il tag:
```text
tag: primo_piano
```

## Sviluppo locale con Docker Compose

Prerequisiti: Docker + Docker Compose plugin.

Dalla root del progetto (`BandaComunaleRezzato`), usa questi comandi:

```bash
docker compose up -d --build app
docker compose logs -f app
```

Il sito e' disponibile su `http://localhost:4000`.

Comandi utili:

```bash
docker compose ps app
docker compose exec app sh
docker compose down
```

## Stili e pagine principali

La homepage e le pagine Banda, Accademia e Contatti condividono i componenti in `_sass/_site-components.scss`, caricati da `assets/custom_style/site.scss`. Gli stili specifici restano in `home.scss` e `section.scss`.

Le pagine di sezione usano il layout `section`: la presentazione e i collegamenti iniziali si configurano nei campi `intro` e `sections` del front matter. Il campo `intro.details` permette di mostrare un riquadro di recapiti al posto della foto. I collegamenti alle altre pagine della sezione provengono da `_data/navigation.yml`, tramite `sidebar.nav`.

L’indice Insegnanti usa lo stesso layout e crea le schede in base a `collection` e `sort_by`, associando ogni nome all’immagine `header.teaser` del profilo.

Nei profili `_insegnanti`, il campo `strumenti` elenca gli strumenti associati alla scheda (per esempio `strumenti: [Clarinetto]`). La pagina Accademia usa queste associazioni per i collegamenti dall’elenco degli strumenti; in assenza di una scheda, rimanda ai Contatti.

## Simulazione action GitHub in locale

Flusso documentato nel repository:

1. entra in `.github/actions/build-dist-site`
2. builda l'immagine
3. dalla root del sito esegui il container con `LOCAL_BUILD=1`

```bash
cd .github/actions/build-dist-site
docker build -t immagine_banda .

cd /percorso/assoluto/BandaComunaleRezzato
docker run --rm -it -v "$PWD:/site_builder/repo" -e LOCAL_BUILD=1 immagine_banda
```
