---
layout: page
title: Lab Photos
# slim: true

lab_photos:
  - year: 2026
    list:
      - month: December
        list:
          - event: "Lab social before the RSS 2027 deadline"
            photo_url: /img/lab_photos/2026_12_SLURM_PreRSS_Social.jpeg
      - month: September
        list:
          - event: "SLURM Lab members and alumni at IROS 2026 in Pittsburgh"
            photo_url: /img/lab_photos/2026_09_IROS_SLURM.jpg
          - event: "Zeyu Shangguan and Daniel Seita with the IARL Workshop Best Paper Award for PREFAIL at IROS 2026"
            photo_url: /img/lab_photos/2026_09_IROS_Zeyu_award.jpg
            crop_position: top
      - month: April
        list:
          - event: "Minjune Hwang presenting at ICLR 2026 in Rio de Janeiro"
            photo_url: /img/lab_photos/ICLR_2026_Minjune.png
          - event: "Daniel Seita presenting at ICLR 2026 in Rio de Janeiro"
            photo_url: /img/lab_photos/ICLR_2026_Daniel.png
      - month: March
        list:
          - event: "Lab social: hiking (northwest LA background)"
            photo_url: /img/lab_photos/2026_03_LA_hike_1.jpg
          - event: "Lab social: hiking (downtown LA background)"
            photo_url: /img/lab_photos/2026_03_LA_hike_2.jpg
      - month: February
        list:
          - event: Pizza and healthy snacks before the IROS 2026 deadline
            photo_url: /img/lab_photos/2026_02_pre_IROS.jpeg
  - year: 2025
    list:
      - month: July
        list:
          - event: "ISER 2025: Wenhao Liu and Hanyang Zhou during a panel discussion"
            photo_url: /img/lab_photos/ISER1.png
          - event: "ISER 2025: Hiking event with Wenhao, Hanyang, and Daniel"
            photo_url: /img/lab_photos/ISER2.jpg
      - month: June
        list:
          - event: "RSS 2025 🤖 & Volunteers at USC"
            photo_url: /img/lab_photos/RSS1.jpg
          - event: "RSS 2025 🤖 & Volunteers at USC"
            photo_url: /img/lab_photos/RSS2.jpg
      - month: May
        list:
          - event: "Lab social: 7 wonders"
            photo_url: /img/lab_photos/lab_social_2025_summer.jpg
      - month: March
        list:
          - event: New PhD admits welcome dinner with Geometry, Vision, and Learning Lab
            photo_url: /img/lab_photos/new_PhD_admits_welcome_dinner.JPEG
      - month: February
        list:
          - event: Post-RSS deadline lunch with lead authors
            photo_url: /img/lab_photos/Post_RSS2025.jpg
  - year: 2024
    list:
      - month: September
        list:
          - event: Welcome Ph.D. students
            photo_url: /img/lab_photos/phd_welcome.jpg
      - month: August
        list:
          - event: Unitree G1 demo
            photo_url: /img/lab_photos/Unitree_G1.jpg
          - event: Unitree Go2 demo
            photo_url: /img/lab_photos/Unitree_Go2.jpg
          - event: "Lab social: Detroit Pizza Depot"
            photo_url: /img/lab_photos/Lab_social.jpg
          - event: Happy birthday to Daniel!🎂
            photo_url: /img/lab_photos/Birthday.jpg
---

<!-- ## Summer 2024
### August

<div style="display: flex; justify-content: space-between; align-items: center;">  
    <div style="flex: 1;">  
        <img src="/img/lab_photos/Lab_social.jpeg" alt="Detroit Pizza Depot" style="width: 90%; display: block;">  
        <p style="text-align: center; margin-top: 10px;">Detroit Pizza Depot</p>  
    </div>  
    <div style="flex: 1;">  
        <img src="/img/lab_photos/Birthday.jpeg" alt="Happy birthday to Daniel!" style="width: 90%; display: block;">  
        <p style="text-align: center; margin-top: 10px;">Happy birthday to Daniel!🎂</p>  
    </div>  
</div> -->

<div class="row">
  {% for big_group in page.lab_photos %}
    <h2 class="year-header" id="{{ big_group.year }}">{{ big_group.year }}</h2>
    {% for group in big_group.list %}
      {% if group.list.size > 0 %}
        {% if group.month %}
          <h3 style="text-align: left; margin-bottom: 20px;">{{ group.month }}</h3>
        {% endif %}
        <div class="row lab_photos-row">  
          {% for lab_photos in group.list %}  
            <div class="col-xl-6 col-lg-6 col-md-6 text-center col-sm-12 col-xs-12 lab_photos-col">  
              <img class="lab-photo img-responsive" src="{{ lab_photos.photo_url }}" alt="{{ lab_photos.event }}"{% if lab_photos.crop_position %} style="object-position: {{ lab_photos.crop_position }};"{% endif %}>    
              <div class="photo-caption">{{ lab_photos.event }}</div>  
            </div>  
          {% endfor %}  
        </div>
      <br>
      {% endif %}
    {% endfor %}
  {% endfor %}
</div>

