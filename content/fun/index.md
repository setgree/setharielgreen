---
title: "Fun Seth"
build:
  list: never
---

<style>
  /* text on the left, photos on the right, same top and bottom edges */
  .content { max-width: 800px; }
  .home { display: grid; grid-template-columns: minmax(0, 1fr) 400px; gap: 40px; }
  .home-text { display: flex; flex-direction: column; justify-content: space-between; margin: -8px 0 0; }
  .article-content .home-text p { margin: 0; }
  .home img { display: block; width: 100%; height: auto; border-radius: 6px; }
  /* half-screen windows: still side by side, with smaller type */
  @media (max-width: 860px) {
    .content { font-size: 16px; line-height: 1.6; }
    .home { grid-template-columns: minmax(0, 1fr) 50%; gap: 28px; }
    .home-text { margin-top: -5px; }
  }
  @media (max-width: 660px) {
    .home { grid-template-columns: minmax(0, 1fr); gap: 28px; }
    .home-text { gap: 18px; margin: 0; }
    .home-photos { order: -1; max-width: 400px; }
  }
</style>

<div class="home">
<div class="home-text">

Hi I’m Seth!

I am a research scientist at the [Humane and Sustainable Food Lab](https://www.foodlabstanford.com/). I am soon to join the [animal welfare cohort](https://ambitiousimpact.substack.com/p/aims-first-ever-dedicated-animal) at [Ambitious Impact](https://www.ambitiousimpact.com/) (AIM).

I live in Brooklyn, I’m [vegan](https://setharielgreen.com/blog/i-m-an-ethical-vegan-and-not-the-fun-kind/), and I [thru-hiked the AT](https://journeys.appalachiantrail.org/issue/spring-summer-2022/traveling-north/) in 2021.

I write a [newsletter](https://regressiontothemeat.substack.com/) about meat reduction research and a [blog](/blog).

Here is my [CV](https://www.dropbox.com/scl/fi/gcrf1q5aidkh87yzr4l5m/Seth_Green_CV.pdf?rlkey=03l6tm8bi4m75j15hmg308gye&dl=0) and [date-me doc](https://docs.google.com/document/d/1zyQGt7hMgV3iKj8vKlPMgS1ese2L3-ACGZixJAT0re0/edit?tab=t.0).

Here is a more [professional bio](/).

</div>
<div class="home-photos">
  <img src="/./_index_files/homepage-photos/seth-compendium.png" alt="Photos of Seth" />
</div>
</div>
