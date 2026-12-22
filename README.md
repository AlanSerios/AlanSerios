![Alan Serios · Software for education and agriculture · Cagayan de Oro, Philippines](./header.png)

<p align="center">
  <a href="https://shore-edu.vercel.app">SHORE-Skwela hub</a> &nbsp; · &nbsp;
  <a href="https://kabaw-landmonitoring.vercel.app">KABAW land map</a> &nbsp; · &nbsp;
  <a href="https://unibot-animation.vercel.app">UniBot Studio</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/alan-serios-050358322/">LinkedIn</a>
</p>

## Hi, I’m Alan.

I study Computer Engineering at **USTP** in Cagayan de Oro and teach math online to Filipino and non-Filipino students in Japan. I founded **SHORE.edu** and **KABAW** to put what I learn in the classroom to work for volunteer educators and farmers.

### [SHORE.edu](https://github.com/AlanSerios/SHORE.edu) · Scholarship exam preparation

I joined SHORE-Skwela as a student hoping to earn a scholarship. Today I lead the program as Director General. Each year, our volunteers help 50 to 60 students prepare for exams.

I built SHORE.edu so students can practice on paper and volunteers can grade a test from a photo. A breakdown by topic helps volunteers decide what to review next.

<details>
<summary><strong>Two students scored 30/40. Would you give them the same lesson?</strong></summary>

These fictional results follow the math section of our 160-question pretest.

| Topic | Student A | Student B |
| --- | ---: | ---: |
| Arithmetic | 7/8 | 7/8 |
| Algebra | **3/9** | 8/9 |
| Geometry | 10/11 | **5/11** |
| Trigonometry | 5/6 | 5/6 |
| Statistics and probability | 5/6 | 5/6 |
| **Total** | **30/40** | **30/40** |

A volunteer could start with algebra for Student A and geometry for Student B. Both missed six questions in one topic, but the total alone hides which one.

[See the question ranges](https://github.com/AlanSerios/SHORE.edu/blob/main/frontend/src/utils/assessmentBlueprint.js#L1-L17) · [Follow the scoring logic](https://github.com/AlanSerios/SHORE.edu/blob/main/frontend/src/utils/assessmentBlueprint.js#L152-L181) · [Inspect the printable answer sheets](https://github.com/AlanSerios/SHORE.edu/blob/main/backend/scripts/generate_bubble_sheets.py)

</details>

`React` `JavaScript` `Python` `Flask` `Firebase`

### KABAW · Weather and land monitoring

I built two maps for farmers. One follows weather moving across a region. The other shows how vegetation and surface water change around a selected location.

| Project | What to explore | Source |
| --- | --- | --- |
| [Weather](https://github.com/AlanSerios/KABAWv2) | Rainfall, wind and typhoon tracks | [Leaflet map](https://github.com/AlanSerios/KABAWv2/blob/main/src/components/LiveMapView.jsx) |
| [Land monitoring](https://github.com/AlanSerios/kabaw_landmonitoring) | Vegetation and water indices from Sentinel-2 imagery | [Index calculations](https://github.com/AlanSerios/kabaw_landmonitoring/blob/main/backend/main.py#L148-L150) |

**Demo data** · [Super Typhoon Kabaw](https://github.com/AlanSerios/KABAWv2/blob/main/src/components/LiveMapView.jsx#L199-L220) is a fictional fallback storm. The land API [labels simulated readings](https://github.com/AlanSerios/kabaw_landmonitoring/blob/main/backend/main.py#L72-L99) when Earth Engine authentication is unavailable.

`React` `Leaflet` `Next.js` `FastAPI` `Google Earth Engine`

### [UniBot Studio](https://github.com/AlanSerios/unibot_animation) · Browser animation

I built a small studio for animating SVG facial expressions. [Open the studio](https://unibot-animation.vercel.app) to try a wave or a sleepy expression, or [see how the GIF exporter captures frames](https://github.com/AlanSerios/unibot_animation/blob/main/code.html#L1629-L1719).

`JavaScript` `SVG` `Anime.js` `gif.js`
