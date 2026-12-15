---
layout: post
title: "Ham-Rx Classic 1.1.58 for the Baofeng UV-32"
date: 2026-12-11
author: K4RJM
categories: [amateur-radio, firmware]
permalink: /ham-rx-classic/uv-32-v1-0/
last_modified_at: 2026-12-15
description: "Update the Baofeng UV-32 to Ham-Rx Classic 1.1.58 and try the new scan display, AM airband reception, FM audio profiles and experimental APRS messaging."
excerpt: "The UV-32 decoded a reply from my AnyTone. Here’s how to try APRS, switch audio profiles and get scanning again if squelch is off."
image:
  path: /assets/classic-1158/scanning.webp
  width: 1440
  height: 1440
  alt: "Classic 1.1.58 scanning a bank and receiving a repeater"
---

**Updated December 15, 2026** · [All projects](/#projects) · [Try APRS-4U](/aprs-4u/)

When I first wrote about Classic, my UV-32 could send a position beacon. I could hear packets coming back, but I couldn’t get the radio to decode them reliably. This time I got a text back from my AnyTone D890UV. It said **“AWESOME.”**

Classic 1.1.58 is available now. If you already have 1.1.57, the changes are the squelch prompt before scanning and a few display adjustments. Coming from 1.1.4? You’ll also find new receive modes, five FM audio profiles and [experimental APRS and USB KISS](#aprs).

<a href="/ham-rx/?radio=uv32" style="display:inline-block;padding:10px 18px;background:#145952;color:white;border-radius:5px;font-weight:700;text-decoration:none">Launch Ham-Rx →</a>

## Install or update Classic

Use desktop Chrome or Edge and a UV-32 USB programming cable. Save a backup before flashing. A DAT file saves programming data and can’t restore the factory firmware.

1. **Read your radio.** Plug in the cable, turn on the UV-32 and choose **Read Cable**. Select **Save .dat copy** and keep the file.
2. **If you’re running factory firmware**, choose **UV-32 firmware → Install Classic**. This replaces the factory firmware. You can also keep the stock firmware and just program your channels.
3. **If you’re already running Classic**, open **Firmware Update** after reading the radio. Check that the offered version is **1.1.58** before updating. If you already have that version, skip the flash.
4. **To flash**, select **Flash Ham-Rx Classic** and choose the UV-32 cable. Follow the on-screen prompts and keep the cable connected through verification. After the radio restarts and the installer releases the cable, return to **Read Cable** to confirm the version.

## Make the keys work the way you operate

In **Optional settings → Programmable keys**, you can assign short and long presses for SK1, SK2, P1 and P2. I like the same arrangement I use on my AnyTones. Set **SK1 short press** to **Scan** and **SK1 long press** to **Scan Skip**. Then tap to scan and hold to skip a noisy channel. Choose **Save Classic settings** to write the assignments.

For everyday channel changes you can use Bluetooth or the cable. Turn GPS off before programming over Bluetooth. Firmware installation uses USB.

## Scanning and the home screen

Hold **#** on the home screen to scan. The moving bar shows the scan advancing through the bank. When the radio finds a signal, the channel name, frequency and meter come back.

If scanning used to appear for just a moment, check **Radio Settings → Receive → Squelch**. With squelch off, the receiver stays open. Classic now prompts you to pick a level from 1 to 5 and leaves the choice to you.

<style>
.classic-pics{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px;margin:22px 0}
.classic-pics img{width:100%;height:auto;display:block;border-radius:6px}
.classic-pics a:focus-visible{outline:3px solid #145952;outline-offset:3px}
@media(max-width:600px){.classic-pics{grid-template-columns:1fr}}
</style>

<div class="classic-pics">
<a href="/assets/classic-1158/scanning.webp"><img src="/assets/classic-1158/scanning.webp" alt="Scanning a bank and receiving a signal on channel 009" width="360" height="360" loading="lazy" decoding="async"></a>
<a href="/assets/classic-1158/display.webp"><img src="/assets/classic-1158/display.webp" alt="The second channel gives way to the transmit frequency in single-channel view" width="360" height="360" loading="lazy" decoding="async"></a>
</div>

Choose **Radio Settings → Display & Sound → Subchannel → Hide** to see your transmit frequency below the receive frequency. It turns red when you transmit. Hiding the subchannel pauses Dual Watch. Choose **Show** to use your previous Dual Watch setting again. The active frequency stays centered at the same size in memory and VFO.

## Airband and FM audio

Under **Radio Settings → Receive → RX Mode**, Auto selects AM from 108 up to 137 MHz and from 225 up to 400 MHz, excluding the upper endpoints. My saved 128.300 MHz channel now uses AM without reprogramming. You can also choose FM, NFM, AM, AM Narrow or USB (upper sideband). AM, AM Narrow and upper sideband are receive-only.

<div class="classic-pics">
<a href="/assets/classic-1158/airband.webp"><img src="/assets/classic-1158/airband.webp" alt="RX Mode menu and an AM airband channel on 128.300 MHz" width="360" height="360" loading="lazy" decoding="async"></a>
<a href="/assets/classic-1158/fm-profiles.webp"><img src="/assets/classic-1158/fm-profiles.webp" alt="Five FM audio profiles with Voice Band selected" width="360" height="360" loading="lazy" decoding="async"></a>
</div>

On FM, try **Radio Settings → Receive → Audio Profile**. Assign **Audio Profile** to a short press of SK2 to compare Classic, Smooth, NR Low, Voice Band and Voice + NR while the same station is talking. The profiles affect receive audio only.

<h2 id="aprs">Experimental APRS and USB KISS</h2>

I sent a message from the PC through the UV-32 and received the D890UV’s acknowledgment three seconds later. In a separate test, the UV-32 decoded the text from the AnyTone and passed it to APRS-4U. I’d like to hear how well this works with other stations in your area.

1. **Listen on the radio.** Open **APRS** to start GPS and listen on **144.390 MHz** where that frequency is used for APRS. A GPS fix is only needed for your position beacon. Check **Stations**, **Messages** and **Weather** as packets come in.
2. **Connect a computer.** Disconnect the programmer, leave APRS open on the radio and choose **Connect USB** in [APRS-4U](/aprs-4u/). Other KISS clients can use 115200 baud and port 0.
3. **To send from the PC**, set your own callsign and SSID on both the radio and the client. Press **1** in APRS, then **OK** on the KISS screen to enable transmission. APRS messages and positions are public.

<div class="classic-pics">
<a href="/assets/classic-1158/aprs-reply.webp"><img src="/assets/classic-1158/aprs-reply.webp" alt="An APRS text received by the UV-32 from an AnyTone D890UV" width="360" height="360" loading="lazy" decoding="async"></a>
<a href="/assets/classic-1158/aprs-4u.webp"><img src="/assets/classic-1158/aprs-4u.webp" alt="APRS-4U demo showing the distance between two stations" width="360" height="360" loading="lazy" decoding="async"></a>
</div>

## APRS-4U 0.7 public beta

[Open APRS-4U](/aprs-4u/) and choose **Explore demo** to try it without a radio. Open **Messages**, select **M0XYZ** and click the callsign above the conversation. The map shows distance and bearing between the last reported positions. The line doesn’t trace the packet’s route.

You can also use APRS-IS over the Internet. Bluetooth support is experimental. Please use **Help** to report your radio model, firmware, browser and what happened. Leave out passcodes and personal details.

## GPS and position beacons

Open **APRS → Settings** and enter your callsign and SSID. Once GPS has a fresh fix, open **Send Beacon** and press **OK**. For automatic position reports, choose an interval, enable **Automatic** and leave APRS open. Opening the KISS controls turns automatic beaconing off.

*The screen examples use sample data rendered by Classic 1.1.58 and the APRS-4U demo. Select a graphic to see it full size.*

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

