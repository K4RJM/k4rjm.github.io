---
layout: post
title: "Ham-Rx Classic v1.0 for the Baofeng UV-32"
date: 2026-12-11
author: K4RJM
categories: [amateur-radio, firmware]
permalink: /ham-rx-classic/uv-32-v1-0/
description: "Download Ham-Rx Classic v1.0 for the UV-32. See the new display, GPS satellite IDs, and what worked in my APRS beacon tests."
excerpt: "I’ve put the firmware, both flashers, the illustrated owner’s manual and the wallet card in one ZIP. Here’s what changed on the UV-32, and where I landed on APRS."
image:
  path: /ham-rx-classic/v1.0/uv32-classic-v1.png
  width: 1200
  height: 630
  alt: "Ham-Rx Classic v1.0 with the UV-32 memory and VFO screens side by side"
---

I’ve put everything in one ZIP this time. One download gets you the Windows offline flasher, the browser flasher, the v1.0 firmware, checksums, source code, and the updated 7 × 5 owner’s manual with screenshots. If you like a paper reference by the radio, print page 32 at **Actual Size** and fold it into a wallet card.

**[Download the complete Ham-Rx Classic v1.0 ZIP](https://github.com/K4RJM/k4rjm.github.io/raw/main/ham-rx-classic/v1.0/Ham-Rx_Classic_UV32_v1.0_Complete.zip)**

![Ham-Rx Classic memory mode shows the channel name, bank and channel number. VFO mode shows 144.39000 MHz.]({{ page.image.path | relative_url }})

The channel and VFO screens are easier to read. The signal bar sits below the meter scale, and those last two little frequency digits finally line up. On the GPS screen, press **3** from the coordinate view to see which satellites the radio is using for its fix.

## My one regret is APRS receive

My AnyTone D890UV received a position beacon from the UV-32. Going the other way, I could hear the D890UV’s packet burst on the UV-32, but I couldn’t get it to decode reliably. I took the unfinished receive menus out of v1.0.

You can send your position on **144.390 MHz**. Enter your callsign and SSID under **APRS → Settings**. Once you have a GPS fix, open **Send Beacon** and press **OK** to send once. For automatic updates, set an interval from **1 to 60 minutes**, switch **Beacon mode** to **Automatic**, and keep APRS open. Returning to the home screen stops the timer.

## Installing on Windows

Right-click the downloaded ZIP and open **Properties**. On the **General** tab, select **Unblock** if it appears, then click **Apply** and **OK**. Choose **Extract All** and open **START-HERE.txt**. It walks you through backing up the radio and selecting the firmware in the flasher.

73,  
Rob, K4RJM

{% assign article_url = page.url | absolute_url %}
<div aria-label="Share this post" role="group" class="uv32-share">
  <a class="uv32-share-action" href="https://www.facebook.com/sharer/sharer.php?u={{ article_url | url_encode }}" target="_blank" rel="noopener noreferrer">Share on Facebook</a>
  <button class="uv32-share-action" type="button" id="uv32-copy" hidden>Copy link</button>
  <input id="uv32-url" aria-label="Link to this post" type="text" value="{{ article_url | escape }}" readonly hidden>
  <span id="uv32-status" role="status" aria-live="polite"></span>
</div>
<style>
.uv32-share {display:flex; flex-wrap:wrap; gap:10px; align-items:center; border-top:1px solid #d1d8dd; padding-top:18px; margin-top:28px;}
.uv32-share .uv32-share-action {display:inline-flex; box-sizing:border-box; align-items:center; min-height:44px; padding:8px 16px; border:1px solid #174761; border-radius:5px; background:#174761; color:white; font:inherit; cursor:pointer; text-decoration:none;}
.uv32-share button.uv32-share-action {background:white; color:#174761;}
.uv32-share .uv32-share-action:hover {text-decoration:underline;}
.uv32-share input {box-sizing:border-box; width:100%; padding:8px; font:inherit;}
.uv32-share [hidden] {display:none;}
</style>
<script>
(function () {
  const button = document.getElementById('uv32-copy');
  const address = document.getElementById('uv32-url');
  const status = document.getElementById('uv32-status');
  button.hidden = false;
  button.addEventListener('click', async function () {
    try {
      await navigator.clipboard.writeText(address.value);
      address.hidden = true;
      status.textContent = 'Link copied.';
    } catch {
      address.hidden = false;
      address.focus();
      address.select();
      status.textContent = 'Copy the selected link to share this post.';
    }
  });
}());
</script>
