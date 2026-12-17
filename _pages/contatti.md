---
title: Contatti
layout: section
date: 2022-03-07
permalink: /contatti
description: "Contatta la Banda Comunale di Rezzato e l’Accademia musicale: email, telefono e sede in Via Leonardo Da Vinci, 2, presso la Scuola Primaria Tito Speri."
sidebar:
  nav: "side_contatti"
intro:
  eyebrow: Contatti
  heading: Restiamo in contatto.
  description: "Per i corsi dell’Accademia, i concerti o la vita dell’associazione: scrivici, chiamaci o scopri dove trovarci."
  actions:
    - label: Scrivici
      url: mailto:musica@bandacomunalerezzato.it
    - label: Chiamaci
      url: tel:+393889208642
  details_title: I nostri recapiti
  details:
    - label: Email
      value: musica@bandacomunalerezzato.it
      url: mailto:musica@bandacomunalerezzato.it
    - label: Telefono
      value: 388 920 8642
      url: tel:+393889208642
    - label: Per urgenze
      value: 347 122 4964
      url: tel:+393471224964
      note: La presidente
sections:
  - id: recapiti
    label: Email e telefono
  - id: sede
    label: Dove trovarci
  - id: associazione
    label: L’associazione
address:
  street: Via Leonardo Da Vinci, 2
  postcode: "25086"
  city: Rezzato (BS)
  venue: Scuola Primaria “Tito Speri”
---

<section id="sede" class="site-section" aria-labelledby="location-title">
  <div class="section-ensemble section-contact-location">
    <div>
      <p class="site-eyebrow">Dove trovarci</p>
      <h2 id="location-title">La nostra sede.</h2>
      <p>Presso la {{ page.address.venue }}.</p>
    </div>
    <div>
      <address><strong>{{ page.address.street }}</strong><br>{{ page.address.postcode }} {{ page.address.city }}</address>
      {% assign map_query = page.address.street | append: ', ' | append: page.address.postcode | append: ' ' | append: page.address.city %}
      <a class="site-text-link" href="https://www.google.com/maps/search/?api=1&amp;query={{ map_query | url_encode }}" target="_blank" rel="noopener">Apri la mappa<span class="visually-hidden">, si apre in una nuova scheda</span> <span aria-hidden="true">&rarr;</span></a>
    </div>
  </div>
</section>

<section id="associazione" class="site-section section-contact-links" aria-labelledby="association-title">
  <div class="site-section__heading">
    <div>
      <p class="site-eyebrow">Conosci l’associazione</p>
      <h2 id="association-title">Persone e riferimenti utili.</h2>
    </div>
  </div>
  {% include section-links.html %}
</section>
