---
layout: page
title: 一门生意 Overseas
description: "很好奇这是一门怎么样的生意 · 一门生意 Overseas 播客"
permalink: /podcast/
nav: true
---
{% include podcast_styles.html %}

<div class="pod-hero">
  <img class="pod-cover" src="{{ site.data.podcast_channel.cover | relative_url }}" alt="{{ site.data.podcast_channel.title }}" />
  <div class="pod-meta">
    <h1>{{ site.data.podcast_channel.title }}</h1>
    <div class="pod-tagline"><span class="i18n-zh">{{ site.data.podcast_channel.description }}</span><span class="i18n-en">{{ site.data.podcast_channel.description_en | default: site.data.podcast_channel.description }}</span></div>
    {% include podcast_subscribe.html %}
  </div>
</div>

<ul class="pod-list">
  {% assign episodes = site.podcast | sort: "number" | reverse %}
  {% for ep in episodes %}
  <li class="pod-ep">
    <a class="pod-ep-link" href="{{ ep.url | relative_url }}">
      <img class="pod-ep-thumb" src="{{ ep.image | default: site.data.podcast_channel.cover | relative_url }}" alt="" loading="lazy" />
      <div class="pod-ep-body">
        <div class="pod-ep-top">
          <h3><span class="i18n-zh">{{ ep.title }}</span><span class="i18n-en">{{ ep.title_en | default: ep.title }}</span></h3>
          <span class="pod-ep-date">{{ ep.date | date: "%Y-%m-%d" }}</span>
        </div>
        {% if ep.summary %}<div class="pod-ep-sum"><span class="i18n-zh">{{ ep.summary | truncate: 96 }}</span><span class="i18n-en">{{ ep.summary_en | default: ep.summary | truncate: 110 }}</span></div>{% endif %}
      </div>
    </a>
  </li>
  {% endfor %}
</ul>
