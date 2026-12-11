---
layout: post
title: "Ham-Rx Classic v1.0 for the Baofeng UV-32"
date: 2026-12-11
author: K4RJM
categories: [amateur-radio, firmware]
permalink: /ham-rx-classic/uv-32-v1-0/
description: "K4RJM’s custom firmware for the Baofeng UV-32 brings a clearer tuning display and APRS position beacons. Here’s how it performed on the air."
excerpt: "Ham-Rx Classic is my custom firmware for the Baofeng UV-32. Version 1.0 brings a clearer channel display, GPS satellite details and manual or timed APRS position beacons."
image:
  path: /ham-rx-classic/v1.0/uv32-classic-v1.png
  width: 1200
  height: 630
  alt: "Ham-Rx Classic v1.0 with the UV-32 memory and VFO screens side by side"
---

I built Ham-Rx Classic for the Baofeng UV-32 because I wanted to glance at the radio and know which repeater I was on, which side the tuning knob would change, and how strong the signal was. Version 1.0 puts that information together on the home screen. It also gives the handheld a way to report its GPS position over the air.

In memory mode, the repeater name and receive frequency sit above the bank name and channel number. In VFO mode, the frequency gets the space, right down to the last two digits. Both sides have a signal bar beneath the meter scale.

<style>
.radio-screens {display:flex;flex-wrap:wrap;justify-content:center;gap:24px;margin:24px 0}.radio-screens figure {width:240px;max-width:100%;margin:0}.radio-screens img {display:block;width:100%;height:auto}.radio-screens figcaption {margin-top:8px;line-height:1.4}
</style>

<div class="radio-screens">
<figure><img src="/ham-rx-classic/v1.0/screens/Channel-preview.png" width="240" height="320" alt="Memory mode screen on the UV-32. The repeater name, bank and channel number appear together on side A."><figcaption><strong>Memory mode.</strong> The repeater name, bank and channel number appear together on side A.</figcaption></figure>
<figure><img src="/ham-rx-classic/v1.0/screens/VFO-preview.png" width="240" height="320" alt="VFO mode screen on the UV-32. MAIN marks side B, tuned to 144.39000 MHz."><figcaption><strong>VFO mode.</strong> MAIN marks side B, tuned to 144.39000 MHz.</figcaption></figure>
</div>

## GPS and position beacons

When the GPS shows a satellite count, you can see which satellites are contributing to the fix. Open the coordinates screen and press **3** to see the systems and satellite IDs reported by the receiver.

To send your position on **144.390 MHz**, enter your callsign and SSID under **APRS → Settings**. With a fresh GPS fix, open **Send Beacon** and press **OK**. If you want to report your position as you travel, choose an interval from **1 to 60 minutes**, turn on **Automatic**, and keep APRS open. Returning to the home screen stops the timer.

<div class="radio-screens">
<figure><img src="/ham-rx-classic/v1.0/screens/satellites.png" width="240" height="320" alt="Satellites used screen on the UV-32. Press 3 from Coordinates to see the systems and IDs used in the fix."><figcaption><strong>Satellites used.</strong> Press 3 from Coordinates to see the systems and IDs used in the fix.</figcaption></figure>
<figure><img src="/ham-rx-classic/v1.0/screens/send.png" width="240" height="320" alt="Send Beacon screen on the UV-32. Check the callsign, frequency, GPS fix and power before pressing OK."><figcaption><strong>Send Beacon.</strong> Check the callsign, frequency, GPS fix and power before pressing OK.</figcaption></figure>
</div>

*Firmware screen examples use simulated radio and GPS data.*

## The part I wanted to get working

My one regret with this release is APRS receive. In my on-air test, my AnyTone D890UV picked up the UV-32’s position beacon. When I sent a beacon back from the AnyTone, I could hear the packet burst on the UV-32, but I couldn’t get it to decode reliably. That’s why v1.0 lets you send your position and leaves out the station list and message inbox.

## Download and installation

**[Download Ham-Rx Classic v1.0 for the Baofeng UV-32](https://github.com/K4RJM/k4rjm.github.io/raw/main/ham-rx-classic/v1.0/Ham-Rx_Classic_UV32_v1.0_Complete.zip)**

The ZIP contains the firmware, Windows offline flasher, browser flasher, checksums, source code and illustrated owner’s manual. For a quick reference to keep with the radio, print page 32 of the manual at **Actual Size** and fold it into a wallet card.

On Windows, right-click the ZIP and open **Properties**. Under **General**, select **Unblock** if it appears, then **Apply** and **OK**. Choose **Extract All** and open **START-HERE.txt** for the backup and flashing instructions.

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
