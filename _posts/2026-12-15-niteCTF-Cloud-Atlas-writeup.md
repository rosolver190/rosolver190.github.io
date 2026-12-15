---
title: niteCTF2026 - Cloud Atlas Writeup
author: rosolver190
date: 2026-12-15 13:30:00 +08:00
categories: [Writeup, niteCTF2026]
tags: [osint]
render_with_liquid: false
math: true
---

We are given a street view of somewhere in the world and our task is to find the location of the street view.

Firstly, I noticed this from the street view:


Putting the picture in google lens gives us some results. There is one result that shines due to its high resemblance to the original picture:

![Description](../assets/img/cloud1.png)

By going to the Instagram user and searching around the instagram user's instagram posts, we notice that this particular post contains the picture that we were looking to find the location for:

![Description](../assets/img/cloud2.png)

I figured out that the other pictures in the post most likely referred to somewhere nearby this location. So, I decided to Google lens this image, which is another image inside the post:

![Description](../assets/img/cloud3.png)

Google Lens results suggest that this is a place located in Mechuka Valley, Arunachal Pradesh, India, as shown in the image below:

![Description](../assets/img/cloud4.png)

Since this is a Google Street View, our search space would not be much. So, I decided to search from a place called "Camp D-Zang", by following the Google Street Path.

![Description](../assets/img/cloud5.png)

After following for some time, I reached the exact location in the challenge: https://maps.app.goo.gl/GyqpQUQfghU48dQc7

Hence solving this challenge.

Flag: nite{0ne_must_1mag1n3_s1syphus_h@ppy_30862f37}



