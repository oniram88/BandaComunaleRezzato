---
title: Insegnanti
layout: section
date: 2015-03-28T14:04:18+01:00
author: bandarezzato
permalink: /accademia-musicale/insegnanti
collection: insegnanti
sort_by: cognome_nome
description: "Conosci gli insegnanti dell’Accademia musicale della Banda Comunale di Rezzato e scopri i loro corsi e percorsi musicali."
sidebar:
  nav: side_accademia
intro:
  eyebrow: Accademia musicale
  heading: Gli insegnanti.
  description: "Un percorso fatto di persone, ascolto e passione. Conosci chi ti accompagna nello studio dello strumento e nella musica d’insieme."
  actions:
    - label: L’Accademia musicale
      url: /accademia-musicale
---

{% assign teachers = site[page.collection] | sort: page.sort_by %}
<section class="site-section" aria-label="Insegnanti dell’Accademia musicale">
  <ul class="teacher-grid">
    {% for teacher in teachers %}
      {% assign teacher_title = teacher.title | split: ' - ' %}
      <li class="teacher-card">
        <a href="{{ teacher.url | relative_url }}" aria-labelledby="teacher-name-{{ forloop.index }}" aria-describedby="teacher-course-{{ forloop.index }}">
          <figure>
            {% if teacher.header.teaser %}
              <div class="teacher-card__image">
                <img src="{{ teacher.header.teaser | relative_url }}" alt="" width="600" height="450" loading="lazy">
              </div>
            {% endif %}
            <figcaption class="teacher-card__caption">
              <h2 id="teacher-name-{{ forloop.index }}">{{ teacher_title[0] }}</h2>
              <p id="teacher-course-{{ forloop.index }}" class="teacher-card__course">{{ teacher_title[1] }}</p>
              <span class="teacher-card__more">Scopri il profilo <span aria-hidden="true">&rarr;</span></span>
            </figcaption>
          </figure>
        </a>
      </li>
    {% endfor %}
  </ul>
</section>
