---
layout: single
title: "Projects"
permalink: /projects/
author_profile: true
---

Open-source systems, demos, and prototypes from research and hackathons.

<div class="projects">
{% assign items = site.portfolio | sort: 'date' | reverse %}
{% for p in items %}{% unless p.hidden %}
  {% assign slug = p.slug %}
  <div class="proj-item">
    <div class="proj-thumb-wrap">
      <a href="/assets/portfolio/{{ p.image }}" class="proj-img-popup" data-title="{{ p.title }}">
        <img src="/assets/portfolio/{{ p.image }}" alt="{{ p.title }}" class="proj-thumb">
      </a>
    </div>
    <div class="proj-body">
      <h3 class="proj-title">{% if p.github %}<a href="{{ p.github }}" target="_blank" rel="noopener noreferrer">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</h3>
      {% if p.event %}<p class="proj-event">{{ p.event }}</p>{% endif %}
      {% if p.tags %}<div class="proj-tags">{% for t in p.tags %}<span class="proj-tag">{{ t }}</span>{% endfor %}</div>{% endif %}
      <div class="proj-links">
        {% if p.description %}<button class="proj-desc-btn" onclick="toggleDesc('{{ slug }}', this)">description ▾</button>{% endif %}
        {% if p.github %}<a href="{{ p.github }}" class="proj-chip" target="_blank" rel="noopener noreferrer">[GitHub]</a>{% endif %}
        {% if p.youtube_id and p.youtube_id != "" %}
          <button class="proj-video-btn" onclick="toggleVideo('{{ slug }}', this)">demo video ▾</button>
        {% else %}
          <span class="proj-chip proj-chip--soon">Demo video coming soon</span>
        {% endif %}
      </div>
      {% if p.description %}<div id="desc-{{ slug }}" class="proj-desc">{{ p.description }}</div>{% endif %}
      {% if p.youtube_id and p.youtube_id != "" %}
      <div id="video-{{ slug }}" class="proj-video" data-src="https://www.youtube-nocookie.com/embed/{{ p.youtube_id }}"></div>
      {% endif %}
    </div>
  </div>
{% endunless %}{% endfor %}
</div>

<div id="proj-img-modal">
  <div class="modal-inner">
    <button class="modal-close" aria-label="Close">&#x2715;</button>
    <img src="" alt="">
  </div>
</div>

<style>
.projects { max-width: 1000px; margin: 0 auto; padding: 4px 0 20px; }
.proj-item { display: flex; gap: 18px; margin-bottom: 28px; padding-bottom: 24px; border-bottom: 1px solid #eee; align-items: flex-start; }
.proj-item:last-child { border-bottom: none; }
.proj-thumb-wrap { flex-shrink: 0; width: 180px; }
.proj-img-popup { display: block; cursor: zoom-in; }
.proj-thumb { width: 180px; height: 117px; object-fit: contain; border-radius: 6px; border: 1px solid #e2e8f0; background: #fff; transition: opacity 0.15s ease; }
.proj-img-popup:hover .proj-thumb { opacity: 0.85; }
.proj-body { flex: 1; min-width: 0; }
.proj-title { color: #1E293B; margin: 0 0 2px; font-size: 1.05em; font-weight: 700; line-height: 1.4; }
.proj-title a { color: #1E293B; text-decoration: none; }
.proj-title a:hover { color: #2563EB; text-decoration: underline; }
.projects .proj-event { color: #64748B; font-size: 16px; margin: 0 0 4px; }
.proj-tags { display: flex; flex-wrap: wrap; gap: 5px; margin: 2px 0 6px; }
.proj-tag { display: inline-block; color: #64748B; padding: 2px 8px; border-radius: 4px; font-size: 13px; font-weight: 500; border: 1px solid #CBD5E1; }
.proj-desc { display: none; margin-top: 10px; padding: 12px 14px; background: #F8FAFC; border-left: 3px solid #7C3AED; border-radius: 0 6px 6px 0; font-size: 0.88em; color: #334155; line-height: 1.6; }
.proj-desc-btn { color: #7C3AED; background: #F5F3FF; border: 1px solid #DDD6FE; cursor: pointer; }
.proj-desc-btn:hover { background: #7C3AED; color: #fff; border-color: #7C3AED; }
.proj-links { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.proj-chip, .proj-video-btn, .proj-desc-btn { display: inline-flex; align-items: center; padding: 3px 10px; border-radius: 4px; font-size: 14px; font-weight: 500; line-height: 1.5; font-family: inherit; text-decoration: none !important; transition: all 0.15s; }
.proj-chip { color: #2563EB; background: #EFF6FF; border: 1px solid #BFDBFE; }
a.proj-chip:hover { background: #2563EB; color: #fff !important; border-color: #2563EB; }
.proj-chip--soon { color: #94A3B8; background: #F8FAFC; border: 1px dashed #CBD5E1; cursor: default; }
.proj-video-btn { color: #DB2777; background: #FDF2F8; border: 1px solid #FBCFE8; cursor: pointer; }
.proj-video-btn:hover { background: #DB2777; color: #fff; border-color: #DB2777; }
.proj-video { display: none; margin-top: 12px; position: relative; width: 100%; padding-top: 56.25%; border-radius: 8px; overflow: hidden; background: #000; }
.proj-video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
#proj-img-modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.75); z-index: 9999; align-items: center; justify-content: center; }
#proj-img-modal.active { display: flex; }
#proj-img-modal .modal-inner { position: relative; max-width: 90vw; max-height: 90vh; }
#proj-img-modal img { display: block; max-width: 90vw; max-height: 85vh; border-radius: 6px; background: #fff; }
#proj-img-modal .modal-close { position: absolute; top: -14px; right: -14px; width: 28px; height: 28px; border-radius: 50%; background: #fff; border: 1px solid #e2e8f0; color: #334155; cursor: pointer; display: flex; align-items: center; justify-content: center; box-shadow: 0 1px 4px rgba(0,0,0,0.15); }
@media (max-width: 600px) {
  .proj-item { flex-direction: column; }
  .proj-thumb-wrap, .proj-thumb { width: 100%; }
  .proj-thumb { height: auto; aspect-ratio: 1600 / 1040; }
}
</style>

<script>
function toggleDesc(slug, btn) {
  var el = document.getElementById('desc-' + slug);
  var open = el.style.display === 'block';
  el.style.display = open ? 'none' : 'block';
  btn.textContent = open ? 'description ▾' : 'description ▴';
}
function toggleVideo(slug, btn) {
  var el = document.getElementById('video-' + slug);
  var open = el.style.display === 'block';
  if (!open && !el.querySelector('iframe')) {
    el.innerHTML = '<iframe src="' + el.dataset.src + '" title="Demo video" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>';
  }
  el.style.display = open ? 'none' : 'block';
  btn.textContent = open ? 'demo video ▾' : 'demo video ▴';
}
(function () {
  var modal = document.getElementById('proj-img-modal');
  var img = modal.querySelector('img');
  document.querySelectorAll('.proj-img-popup').forEach(function (a) {
    a.addEventListener('click', function (e) { e.preventDefault(); img.src = a.href; img.alt = a.dataset.title; modal.classList.add('active'); });
  });
  modal.addEventListener('click', function (e) { if (e.target === modal || e.target.classList.contains('modal-close')) modal.classList.remove('active'); });
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') modal.classList.remove('active'); });
})();
</script>
