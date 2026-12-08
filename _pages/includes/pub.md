<section class="publication-list" aria-labelledby="-publications">
  <h1 id="-publications">📝 Publications</h1>

  <nav class="publication-index" aria-label="Publication index">
    <p class="publication-index-title">Jump to</p>
    <ul class="publication-index-groups">
      {% for group in site.data.publications %}
      <li>
        <a class="publication-index-topic" href="#publications-{{ group.id | escape }}" target="_self">{{ group.topic | escape }}</a>
      </li>
      {% endfor %}
    </ul>
  </nav>

  {% for group in site.data.publications %}
  <section class="publication-group">
    <h2 id="publications-{{ group.id | escape }}" tabindex="-1">{{ group.topic | escape }}</h2>
    {% for paper in group.papers %}
    {% assign figure_url = paper.figure | prepend: 'images/publications/' %}
    <article class="paper-box" id="publication-{{ paper.id | escape }}" tabindex="-1">
      <figure class="paper-box-figure">
        <a class="paper-box-image" href="{{ figure_url }}" rel="noopener">
          <img src="{{ figure_url }}" alt="{{ paper.figure_alt | escape }}"
               width="{{ paper.figure_width }}" height="{{ paper.figure_height }}" loading="lazy" decoding="async">
        </a>
        {% if paper.figure_credit %}
        <figcaption>{{ paper.figure_credit | markdownify }}</figcaption>
        {% endif %}
      </figure>

      <div class="paper-box-text">
        {% if paper.venue %}
        <p class="paper-box-venue">{{ paper.venue | escape }}</p>
        {% endif %}
        <h3><a href="{{ paper.url | escape }}" rel="noopener">{{ paper.title | escape }}</a></h3>
        <p class="paper-box-authors">
          {%- for author in paper.authors -%}
            {%- if author == site.author.name -%}
              <strong>{{ author | escape }}</strong>
            {%- else -%}
              {{ author | escape }}
            {%- endif -%}
            {%- unless forloop.last %}, {% endunless -%}
          {%- endfor -%}
        </p>
        <p class="paper-box-summary">{{ paper.summary | escape }}</p>
        {% if paper.project or paper.code %}
        <div class="paper-box-links">
          {% if paper.project %}<a href="{{ paper.project | escape }}">Project</a>{% endif %}
          {% if paper.code %}<a href="{{ paper.code | escape }}" rel="noopener">Code</a>{% endif %}
        </div>
        {% endif %}
      </div>
    </article>
    {% endfor %}
  </section>
  {% endfor %}
</section>
