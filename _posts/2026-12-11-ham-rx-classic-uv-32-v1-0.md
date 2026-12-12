---
layout: post
title: "Ham-Rx Classic v1.1.4 for the Baofeng UV-32"
date: 2026-12-11
author: K4RJM
categories: [amateur-radio, firmware]
permalink: /ham-rx-classic/uv-32-v1-0/
description: "Install Classic v1.1.4, program your UV-32 and check for updates in Ham-Rx Programmer."
excerpt: "One browser page now handles firmware, channels, programmable keys and APRS beacon settings for the Baofeng UV-32."
image:
  path: /ham-rx-classic/v1.0/uv32-classic-v1.png
  width: 1200
  height: 630
  alt: "Ham-Rx Classic v1.0 with the UV-32 memory and VFO screens side by side"
---

I wanted to be able to pick up my UV-32, see which repeater I was on and know exactly what the tuning knob would change. That’s where Ham-Rx Classic started. With **Classic v1.1.4**, you can now install the firmware, set up your channels and check for future updates from the same browser page.

<a href="/ham-rx/?radio=uv32" style="display:inline-block;padding:10px 18px;background:#145952;color:white;border-radius:5px;font-weight:700;text-decoration:none">Launch Ham-Rx →</a>

## Install or update Classic

Use desktop Chrome or Edge and a UV-32 USB programming cable. Save a backup before flashing. A DAT file saves programming data and can’t restore the factory firmware.

1. **Read your radio.** Plug in the cable, turn on the UV-32 and choose **Read Cable**. Select **Save .dat copy** and keep the file.
2. **If you’re running factory firmware**, choose **UV-32 firmware → Install Classic**. This replaces the factory firmware. You can also keep the stock firmware and just program your channels.
3. **If you’re already running Classic**, select **Firmware update available** to see what’s changed since your version. Choose **Update to v1.1.4**. If the read shows v1.1.4, you’re up to date.
4. **To flash**, select **Flash Ham-Rx Classic** and choose the UV-32 cable. Follow the on-screen prompts and keep the cable connected through verification. After the radio restarts and the installer releases the cable, return to **Read Cable** to confirm the version.

## Make the keys work the way you operate

In **Optional settings → Programmable keys**, you can assign short and long presses for SK1, SK2, P1 and P2. I like the same arrangement I use on my AnyTones. Set **SK1 short press** to **Scan** and **SK1 long press** to **Scan Skip**. Then tap to scan and hold to skip a noisy channel. Choose **Save Classic settings** to write the assignments.

For everyday channel changes you can use Bluetooth or the cable. Turn GPS off before programming over Bluetooth. Firmware installation uses USB.

## What changed on the display

The channel name is shorter in height, the frequency sits between the name and the bank row, and there’s more space above the yellow divider for the S-meter. The secondary channel readout now has room for larger lettering.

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

*These earlier v1.0 screens illustrate the controls using simulated radio and GPS data.*

## The part I wanted to get working

My one regret with this release is APRS receive. In my on-air test, my AnyTone D890UV picked up the UV-32’s position beacon. When I sent a beacon back from the AnyTone, I could hear the packet burst on the UV-32, but I couldn’t get it to decode reliably. That’s why Classic lets you send your position and leaves out the station list and message inbox.

**[Open the UV-32 programmer](https://k4rjm.github.io/ham-rx/?radio=uv32)**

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
