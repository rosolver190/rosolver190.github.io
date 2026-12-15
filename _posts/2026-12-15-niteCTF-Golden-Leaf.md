---
title: niteCTF2026 - Golden Leaf Writeup
author: rosolver190
date: 2026-12-15 12:30:00 +08:00
categories: [Writeup, niteCTF2026]
tags: [osint]
render_with_liquid: false
---

We are given a Street View of a location and we are tasked to find where it is.

Firstly, notice that in the picture, there are clues of Simplified Chinese text being used. Hence, I narrowed this location down to China.

Looking around the street view, we notice that there is a shop called "上品二部 鑫澤宾馆 商务...". The word "宾馆" likely indicated that it is a location, as "宾馆" translated to english is "hotel".

By searching up this hotel in Baidu, we get:

![Description](../assets/img/golden1.png)

Notice that there is an interesting result:

![Description](../assets/img/golden2.png)

As I know a little bit of Chinese, I realised that the title of the result most likely referred to the location of the picture. Turns out, searching up the location of the title on Baidu maps indeed gives us the location:

![Description](../assets/img/golden3.png)

Hence solving this challenge. (Link: https://j.map.baidu.com/53/lHZM)

Flag: nite{l3ts_put_1t_t1p2t1p_¬‿¬}


