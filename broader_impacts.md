---
layout: page
title: Broader Impacts
# slim: true

# Same format as the Lab Photos page (photos.md). Each photo can optionally set
# `crop_position` (e.g., top, bottom, "center 30%") to control how it is cropped.
broader_impacts:
  - year: 2026
    list:
      - month: September
        list:
          - event: Faculty visitors from Denmark, demo by Hao Jiang
            photo_url: /img/broader_impacts/2026_09_Denmark_Visit_1.png
          - event: Faculty visitors from Denmark, demo by Zinan Li and Yiyang Ling
            photo_url: /img/broader_impacts/2026_09_Denmark_Visit_2.png
      - month: July
        list:
          - event: USC Robotics REU Tour at JPL
            photo_url: /img/broader_impacts/2026_July_JPL_01.jpeg
          - event: USC Robotics REU Tour at JPL
            photo_url: /img/broader_impacts/2026_July_JPL_02.jpeg
  - year: 2025
    list:
      - month: April
        list:
          - event: Lab tours (ARX5 demo) by Ayano Hiranaka
            photo_url: /img/broader_impacts/IMG_8140_Ayano.jpeg
          - event: Lab tours (UR5 demo) by Zeyu Shangguan
            photo_url: /img/broader_impacts/IMG_8131_Zeyu.jpeg
  - year: 2024
    list:
      - month: July
        list:
          - event: USC Robotics REU Tour at JPL
            photo_url: /img/broader_impacts/2024_July_JPL_02.png
          - event: USC Robotics REU Tour at JPL
            photo_url: /img/broader_impacts/2024_July_JPL_01.png
---

<div class="row">
  {% for big_group in page.broader_impacts %}
    <h2 class="year-header" id="{{ big_group.year }}">{{ big_group.year }}</h2>
    {% for group in big_group.list %}
      {% if group.list.size > 0 %}
        {% if group.month %}
          <h3 style="text-align: left; margin-bottom: 20px;">{{ group.month }}</h3>
        {% endif %}
        <div class="row lab_photos-row">
          {% for photo in group.list %}
            <div class="col-xl-6 col-lg-6 col-md-6 text-center col-sm-12 col-xs-12 lab_photos-col">
              <img class="lab-photo img-responsive" src="{{ photo.photo_url }}" alt="{{ photo.event }}"{% if photo.crop_position %} style="object-position: {{ photo.crop_position }};"{% endif %}>
              <div class="photo-caption">{{ photo.event }}</div>
            </div>
          {% endfor %}
        </div>
      <br>
      {% endif %}
    {% endfor %}
  {% endfor %}
</div>
