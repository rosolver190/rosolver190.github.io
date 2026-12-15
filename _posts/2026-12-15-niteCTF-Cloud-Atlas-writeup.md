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

![Description](../assets/img/cloud0.png)

Putting the picture in google lens gives us some results. There is one Instagram link result that shines due to its high resemblance to the original picture, posted by an Instagram account:

![Description](../assets/img/cloud1.png)

By viewing the Instagram account user's profile and searching around her Instagram posts, I noticed that this particular post contains the picture that we were looking to find the location for:

![Description](../assets/img/cloud2.png)

I figured out that the other pictures in the post most likely also referred to somewhere nearby this location. So, I decided to Google lens this image, which is another image inside the post:

![Description](../assets/img/cloud3.png)

Google Lens results suggest that this is a place located in Mechuka Valley, Arunachal Pradesh, India, as shown in the image below:

![Description](../assets/img/cloud4.png)

Therefore, I decided to search around Mechuka Valley in Google Maps. In particular, I decided to search from a place called "Camp D-Zang", by following the Google Street View coverage. The reason for picking this place is because it is located near the hills/mountains and it only contains a singular path.

![Description](../assets/img/cloud5.png)

After following the street view coverage for some time, I reached the exact location as shown in the challenge: [https://maps.app.goo.gl/GyqpQUQfghU48dQc7](https://maps.app.goo.gl/GyqpQUQfghU48dQc7)

Challenge solved.

Flag: nite{0ne_must_1mag1n3_s1syphus_h@ppy_30862f37}



