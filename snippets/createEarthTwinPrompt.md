---
title: createEarthTwinPrompt
tags: string,beginner
firstSeen: 2026-03-08T00:00:00+00:00
---

Creates a reusable prompt for generating a realistic, browser-friendly 3D Earth digital twin.

- Use object destructuring with default values to allow optional customization.
- Use `String.prototype.trim()` to normalize whitespace in the resulting prompt.
- Focus the prompt on seamless zoom, realistic rendering and efficient loading in web browsers.

```js
const createEarthTwinPrompt = ({
  zoomRange = 'from outer space down to individual city streets',
  realism = 'a realistic planet Earth',
  assets = 'free publicly available assets, models and layers',
  performance = 'loads efficiently on a regular web browser'
} = {}) => `Build a fully interactive 3D digital twin of Earth that allows users to zoom seamlessly ${zoomRange}. Show ${realism}. Use ${assets} if needed. Make sure it ${performance}.`.trim();
```

```js
createEarthTwinPrompt();
// 'Build a fully interactive 3D digital twin of Earth that allows users to zoom seamlessly from outer space down to individual city streets. Show a realistic planet Earth. Use free publicly available assets, models and layers if needed. Make sure it loads efficiently on a regular web browser.'

createEarthTwinPrompt({ performance: 'runs smoothly on mid-range laptops' });
// 'Build a fully interactive 3D digital twin of Earth that allows users to zoom seamlessly from outer space down to individual city streets. Show a realistic planet Earth. Use free publicly available assets, models and layers if needed. Make sure it runs smoothly on mid-range laptops.'
```
