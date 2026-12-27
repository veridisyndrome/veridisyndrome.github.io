---
layout: compact
title: Overview
nav_order: 1
description: Pablo Robin Guerrero studies animal communication and behavior using computational linguistics and representation learning at École Normale Supérieure.
---

<div id="overview">
  <div class="updates" id="news">
    <h2>News</h2>
    {% include news.html %}
  </div>
  <div class="research">
    <h2>Research</h2>
    {{ site.data.bio.description | markdownify }}
    <details>
      <summary>More about my research</summary>
      {{ site.data.bio.more | markdownify }}
    </details>
  </div>
  <aside id="collaborators">
    <h2>Collaborators</h2>
    <ul class="people">
      {% for person in site.data.collaborators %}
        <li>
          <a href="{{ person.url | escape }}">{{ person.name | escape }}</a><span class="profile-arrow" aria-hidden="true">&nbsp;↗</span>
          {% if person.affiliation %}
            <div class="affiliation">{{ person.affiliation | escape }}</div>
          {% endif %}
        </li>
      {% endfor %}
    </ul>
  </aside>
</div>
