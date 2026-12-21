---
title: Home
description: "A free Windows 11 app that fixes out-of-sync subtitles by shifting .srt files forward or backward, one at a time or in a batch."
---

<div class="hero">
  <div class="hero-header">
    <img class="hero-icon" src="{{ site.icon | relative_url }}" alt="Hyperbolic Warper icon">
    <div>
      <span class="hero-badge">Windows 11</span>
      <h1>Hyperbolic Warper</h1>
    </div>
  </div>
  <p class="hero-lead">Fixes subtitles that are out of sync. Shift the times in <code>.srt</code> files forward or backward, one at a time or in a batch. Free and public domain.</p>
  <div class="hero-actions">
    <a class="btn btn-primary" href="{{ site.releases_url }}">Download Latest Release</a>
    <a class="btn btn-secondary" href="https://github.com/coreydwillis/hyperbolic-warper">Source Code</a>
  </div>
  <div class="hero-shot">
    <img src="{{ '/docs/images/warper.png' | relative_url }}" alt="Hyperbolic Warper with three subtitle files shifted">
  </div>
</div>

## Fix Your Subtitles

1. Drag your `.srt` files into the window, or click **Add files**.
2. Choose how to shift them:
   - **Shift by amount** moves every subtitle by the time you enter.
   - **Set first timecode to** gives the first subtitle a new start time, and the rest follow.
3. Process the files, then check the summary under each one.

## Good to Know

- **Your originals are safe by default.** The result is saved next to the original as `name.shifted.srt`, unless you choose to overwrite.
- **Each file can have its own shift.** Turn off the option that applies the same shift to all files.
- **Times never go below zero.** If a shift would do that, the time is set to zero and the summary tells you.
- **You can check the result.** The details show the first and last subtitle before and after, and you can save them as a text log.

## Install

Download the latest release, then run the `.exe`. To build it yourself, see [Building from Source](https://github.com/coreydwillis/hyperbolic-warper#building-from-source).
