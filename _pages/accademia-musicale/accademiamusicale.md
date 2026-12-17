---
title: Accademia musicale
layout: section
date: 2022-03-07
author: bandarezzato
permalink: /accademia-musicale
description: "L’Accademia musicale della Banda Comunale di Rezzato: corsi dai 6 anni, lezioni di strumento e musica d’insieme. Percorsi, insegnanti e iscrizioni."
sidebar:
  nav: side_accademia
intro:
  eyebrow: Il primo passo nella musica
  heading: Accademia musicale.
  description: "Ascoltare, scoprire uno strumento, imparare a suonare insieme. Un percorso nella musica con l’Accademia della Banda Comunale di Rezzato, a partire dai 6 anni."
  image: /assets/images/accademia-musicale/ztr1000_01.jpeg
  image_alt: Due trombe, una dorata e una argentata, tra gli strumenti dell’Accademia musicale
  image_width: 1015
  image_height: 767
  caption: Ogni percorso comincia da una nuova nota.
  actions:
    - label: Scopri i percorsi
      url: '#percorsi'
    - label: Gli insegnanti
      url: /accademia-musicale/insegnanti
sections:
  - id: percorsi
    label: I percorsi
  - id: strumenti
    label: Gli strumenti
  - id: opportunita
    label: Le opportunità
  - id: informazioni
    label: Informazioni e iscrizioni
instruments:
  - Clarinetto
  - Corno
  - Fagotto
  - Flauto
  - Oboe
  - Percussioni
  - Sax
  - Tromba
  - Trombone
  - Violoncello
---

<section class="site-section section-facts" aria-label="L’Accademia in breve">
  <dl>
    <div><dt>Dai 6 anni</dt><dd>Dalla prima elementare.</dd></div>
    <div><dt>Iscrizioni a settembre</dt><dd>Il mese per iniziare il tuo percorso.</dd></div>
    <div><dt>Lezioni da ottobre</dt><dd>Si comincia nella prima settimana.</dd></div>
  </dl>
</section>

<section id="percorsi" class="site-section" aria-labelledby="courses-title">
  <div class="site-section__heading">
    <div><p class="site-eyebrow">Crescere con la musica</p><h2 id="courses-title">Un percorso, passo dopo passo.</h2></div>
  </div>
  <div class="section-cards section-cards--two">
    <article class="section-card">
      <p class="site-eyebrow">Prima, seconda e terza elementare</p>
      <h3>Scoprire giocando.</h3>
      <p>Giochi musicali e corsi propedeutici per avvicinarsi alla musica attraverso il gioco e l’ascolto.</p>
      <p class="section-card__detail">1 ora a settimana</p>
    </article>
    <article class="section-card">
      <p class="site-eyebrow">Dalla quarta elementare in poi</p>
      <h3>Il tuo strumento, il nostro insieme.</h3>
      <p>Una lezione individuale di strumento e un incontro di ritmica e musica d’insieme, ogni settimana.</p>
      <ul class="section-card__schedule">
        <li><strong>45 minuti</strong> di lezione individuale</li>
        <li><strong>1 ora</strong> di ritmica e musica d’insieme</li>
      </ul>
    </article>
  </div>
</section>

<section id="strumenti" class="site-section" aria-labelledby="instruments-title">
  <div class="site-section__heading">
    <div><p class="site-eyebrow">Tanti suoni da scoprire</p><h2 id="instruments-title">Quale sarà il tuo strumento?</h2></div>
    <a class="site-text-link" href="{{ '/accademia-musicale/insegnanti' | relative_url }}">Conosci gli insegnanti <span aria-hidden="true">&rarr;</span></a>
  </div>
  <ul class="section-instruments">
    {% for instrument in page.instruments %}
      {% assign teacher = site.insegnanti | where_exp: 'entry', 'entry.strumenti contains instrument' | first %}
      <li>
        {% if teacher %}
          {% assign instrument_caption = teacher.title | split: ' - ' | first %}
          <a class="section-instruments__profile" href="{{ teacher.url | relative_url }}">
            <span>{{ instrument }} <span aria-hidden="true">&rarr;</span></span>
            <span class="section-instruments__teacher">{{ instrument_caption }}</span>
          </a>
        {% else %}
          <div class="section-instruments__info">
            <span>{{ instrument }}</span>
            <a class="section-instruments__contact" href="{{ '/contatti' | relative_url }}">Chiedi informazioni</a>
          </div>
        {% endif %}
      </li>
    {% endfor %}
  </ul>
</section>

<section class="site-section" aria-labelledby="ensemble-title">
  <div class="section-ensemble">
    <div>
      <p class="site-eyebrow">Ascoltarsi, incontrarsi, suonare</p>
      <h2 id="ensemble-title">La bellezza di suonare insieme.</h2>
    </div>
    <div>
      <p>Il laboratorio di musica d’insieme aiuta a crescere nell’ascolto, nella condivisione delle esperienze e nel piacere di fare musica.</p>
      <p>Chi frequenta già un corso di strumento in un’altra scuola può partecipare <strong>solo al laboratorio</strong>, della durata di <strong>1 ora a settimana</strong>, con una quota d’iscrizione ridotta.</p>
    </div>
  </div>
</section>

<section id="opportunita" class="site-section" aria-labelledby="opportunities-title">
  <div class="site-section__heading">
    <div><p class="site-eyebrow">Accompagnare ogni percorso</p><h2 id="opportunities-title">Un aiuto per cominciare. Uno spazio per crescere.</h2></div>
  </div>
  <div class="section-cards section-cards--three">
    <article class="section-card section-card--plain">
      <p class="section-card__number" aria-hidden="true">01 /</p>
      <h3>Lo strumento in prestito</h3>
      <p>Nei limiti delle disponibilità, l’Accademia assicura il prestito dello strumento per <strong>tutto il primo anno</strong> di frequenza ai corsi.</p>
    </article>
    <article class="section-card section-card--plain">
      <p class="section-card__number" aria-hidden="true">02 /</p>
      <h3>Le borse di studio</h3>
      <p>A inizio maggio vengono assegnate borse di studio per merito: <strong>tre coprono l’intera iscrizione annuale</strong> e <strong>tre il 50%</strong>.</p>
      <p>Si aggiungono le borse di studio in base al reddito istituite annualmente dal Comune di Rezzato.</p>
    </article>
    <article class="section-card section-card--plain">
      <p class="section-card__number" aria-hidden="true">03 /</p>
      <h3>Il saggio di fine anno</h3>
      <p>Alla fine dell’anno accademico tutti gli iscritti partecipano al saggio, con un’esibizione <strong>individuale e collettiva</strong>.</p>
    </article>
  </div>
</section>

<section id="informazioni" class="site-section section-story" aria-labelledby="information-title">
  <div>
    <p class="site-eyebrow">Informazioni e iscrizioni</p>
    <h2 id="information-title">Il prossimo passo è conoscerci.</h2>
    <p>Le iscrizioni sono aperte durante il <strong>mese di settembre</strong>. Le lezioni iniziano nella <strong>prima settimana di ottobre</strong>.</p>
    <p>Per informazioni sui corsi e sulle iscrizioni, scrivi a <a href="mailto:musica@bandacomunalerezzato.it">musica@bandacomunalerezzato.it</a>.</p>
    <a class="site-text-link" href="{{ '/contatti' | relative_url }}">Tutti i contatti e dove trovarci <span aria-hidden="true">&rarr;</span></a>
  </div>
  <aside class="section-resources" aria-labelledby="resources-title">
    <p class="site-eyebrow">Da tenere a portata di mano</p>
    <h3 id="resources-title">Persone e informazioni utili.</h3>
    <ul class="section-links section-links--single">
      <li><a href="{{ '/accademia-musicale/insegnanti' | relative_url }}">Gli insegnanti <span aria-hidden="true">&rarr;</span></a></li>
      <li><a href="{{ '/assets/files/REGOLAMENTO-ACCADEMIA-UFFICIALE.pdf' | relative_url }}" target="_blank" rel="noopener">Il regolamento (PDF)<span class="visually-hidden">, si apre in una nuova scheda</span> <span aria-hidden="true">&rarr;</span></a></li>
    </ul>
  </aside>
</section>

<section class="site-contact" aria-labelledby="academy-contact-title">
  <div>
    <p class="site-eyebrow">Iniziamo da una domanda</p>
    <h2 id="academy-contact-title">Facciamo spazio alla tua musica.</h2>
    <p>Ti aiutiamo a conoscere i corsi e a trovare il tuo percorso.</p>
  </div>
  <a class="site-button site-button--light" href="mailto:musica@bandacomunalerezzato.it">Scrivici <span aria-hidden="true">&rarr;</span></a>
</section>
