---
layout: default
title: About
permalink: /about.html
---

<div class="about-container">
  <div class="about-text">
    <h2>About Me</h2>
    <p>
      Hey! I'm <strong>Arman Singh Jaryal</strong>, currently an MSc student at the
      <a href="https://www.niser.ac.in/">National Institute of Science Education and Research</a>,
      Bhubaneswar. I am interested in bioacoustics, biodiversity monitoring,
      machine learning, and acoustic signal processing.
    </p>
    <p>
      My current thesis research focuses on understanding species richness in
      Ensiferan communities through passive acoustic monitoring, and machine learning algorithms.
    </p>
    <p>
      Outside academics, I enjoy climbing, badminton, reading philosophy, and engaging in nature.
      
    </p>
    <p><a href="{{ site.baseurl }}/assets/cv.pdf">CV</a></p>
  </div>

  <div class="about-photo">
    <img src="{{ site.baseurl }}/assets/post/about.webp" alt="Arman Singh Jaryal" class="profile-photo">
  </div>
</div>

<style>
.about-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  flex-wrap: wrap;
  padding: 2rem 0;
}

.about-text {
  flex: 1;
  min-width: 300px;
}

.about-photo {
  flex: 1;
  text-align: center;
}

.about-photo {
  flex: 1;
  text-align: center;
  margin-top: -6rem;
}

.about-photo img {
  max-width: 100%;
  border-radius: 50%;
  width: 250px;
  height: 250px;
  object-fit: cover;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

</style>
