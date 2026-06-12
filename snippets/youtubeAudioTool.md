---
title: youtubeAudioTool
tags: browser,intermediate
firstSeen: 2026-06-12T00:00:00+00:00
---

Creates the markup and client-side behavior for a YouTube-to-audio conversion form.

- Use an HTML `<form>` to collect a YouTube URL and require confirmation that the user owns the content or has permission to convert it.
- Use `URL` and `URLSearchParams` to validate supported YouTube URL formats and extract the video id for an embedded preview.
- Use `Window.fetch()` to send the URL to a backend endpoint that performs the actual conversion for lawful, authorized content.
- **Note:** HTML cannot convert YouTube media to audio by itself; this snippet intentionally provides only the front-end UI and validation.

```html
<form id="youtube-audio-tool">
  <label>
    YouTube URL
    <input
      id="youtube-url"
      name="url"
      type="url"
      placeholder="https://www.youtube.com/watch?v=dQw4w9WgXcQ"
      required
    />
  </label>
  <label>
    <input id="youtube-permission" type="checkbox" required />
    I own this content or have permission to convert it.
  </label>
  <button type="submit">Create audio</button>
  <p id="youtube-audio-status" role="status"></p>
  <iframe
    id="youtube-preview"
    title="YouTube preview"
    hidden
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  ></iframe>
</form>

<script>
const form = document.querySelector('#youtube-audio-tool');
const urlInput = document.querySelector('#youtube-url');
const status = document.querySelector('#youtube-audio-status');
const preview = document.querySelector('#youtube-preview');

const getYouTubeVideoId = value => {
  const url = new URL(value);

  if (url.hostname === 'youtu.be') return url.pathname.slice(1);
  if (url.hostname.endsWith('youtube.com')) return url.searchParams.get('v');

  return null;
};

urlInput.addEventListener('input', () => {
  try {
    const videoId = getYouTubeVideoId(urlInput.value);
    preview.hidden = !videoId;
    preview.src = videoId ? `https://www.youtube-nocookie.com/embed/${videoId}` : '';
  } catch {
    preview.hidden = true;
    preview.src = '';
  }
});

form.addEventListener('submit', async event => {
  event.preventDefault();
  status.textContent = 'Preparing conversion...';

  const response = await fetch('/api/convert-audio', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ url: urlInput.value })
  });

  if (!response.ok) {
    status.textContent = 'Unable to start conversion.';
    return;
  }

  const { downloadUrl } = await response.json();
  const link = document.createElement('a');
  link.href = downloadUrl;
  link.textContent = 'Download audio';
  status.replaceChildren(link);
});
</script>
```

```html
<!-- The backend at /api/convert-audio should only process videos the user owns or has permission to convert. -->
<div id="converter-container"></div>
```
