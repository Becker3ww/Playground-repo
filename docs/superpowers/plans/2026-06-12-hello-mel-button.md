# Hello Mel Button App Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single `index.html` file with a Big & Fun button that reveals a "hello Mel 👋" message and Kermit flailing GIF on click.

**Architecture:** One self-contained `index.html` — HTML structure, `<style>` block for all visual design, and `<script>` block for click behavior. No build step, no dependencies, open directly in any browser.

**Tech Stack:** Plain HTML5, CSS3 (keyframe animations, transitions), vanilla JavaScript (no libraries)

---

### Task 1: Initialize repo and create HTML skeleton

**Files:**
- Create: `index.html`

- [ ] **Step 1: Initialize git repo**

```bash
git init
git add docs/
git commit -m "chore: add design spec and plan"
```

- [ ] **Step 2: Create `index.html` with bare skeleton**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hello Mel</title>
  <style>
    /* styles go here */
  </style>
</head>
<body>
  <!-- content goes here -->
  <script>
    // behavior goes here
  </script>
</body>
</html>
```

- [ ] **Step 3: Open in browser and verify it loads without errors**

Open `index.html` by double-clicking it in Explorer or dragging it into a browser tab.
Expected: blank page, no console errors (open DevTools → Console to check).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "chore: add bare HTML skeleton"
```

---

### Task 2: Dark background centered layout

**Files:**
- Modify: `index.html` — add body/container CSS and layout markup

- [ ] **Step 1: Replace the `/* styles go here */` comment with layout CSS**

```css
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  background: #1a1a2e;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 32px;
}
```

- [ ] **Step 2: Replace the `<!-- content goes here -->` comment with a container div**

```html
<div class="container">
  <!-- button and response go here -->
</div>
```

- [ ] **Step 3: Open in browser and verify**

Expected: solid dark navy (`#1a1a2e`) full-screen background, no scrollbars, no errors.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add dark centered layout"
```

---

### Task 3: Big & Fun button

**Files:**
- Modify: `index.html` — add button markup and button CSS

- [ ] **Step 1: Add the button inside `.container` (replace `<!-- button and response go here -->`)**

```html
<button class="big-btn" id="helloBtn">🎉 PRESS ME</button>
<!-- response goes here -->
```

- [ ] **Step 2: Add button styles inside the `<style>` block (after the `.container` rule)**

```css
.big-btn {
  background: linear-gradient(135deg, #ff6ec7, #ff4757);
  color: white;
  border: none;
  border-radius: 50px;
  padding: 20px 56px;
  font-size: 24px;
  font-weight: 900;
  letter-spacing: 2px;
  text-transform: uppercase;
  cursor: pointer;
  box-shadow: 0 8px 30px rgba(255, 71, 87, 0.5);
  transition: transform 0.1s ease, box-shadow 0.1s ease;
}

.big-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 40px rgba(255, 71, 87, 0.65);
}

.big-btn:active {
  transform: translateY(0);
  box-shadow: 0 4px 16px rgba(255, 71, 87, 0.4);
}
```

- [ ] **Step 3: Open in browser and verify**

Expected: Large pill-shaped hot pink-to-red gradient button centered on the dark background. Hovering lifts it slightly; clicking depresses it.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add Big & Fun button"
```

---

### Task 4: Hidden response section (message + GIF)

**Files:**
- Modify: `index.html` — add response markup and hidden/visible CSS

- [ ] **Step 1: Add the response section inside `.container` (replace `<!-- response goes here -->`)**

```html
<div class="response" id="response">
  <p class="hello-text">hello Mel 👋</p>
  <img
    class="kermit"
    src="https://media.giphy.com/media/MaEENvEIReQjO8x9RT/giphy.gif"
    alt="Kermit the Frog flailing arms excitedly"
    width="320"
  >
</div>
```

- [ ] **Step 2: Add styles for the response section (append to `<style>` block)**

```css
.response {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  visibility: hidden;
  opacity: 0;
}

.response.visible {
  visibility: visible;
}

.hello-text {
  color: #ff6ec7;
  font-size: 36px;
  font-weight: 800;
  opacity: 0;
}

.kermit {
  border-radius: 16px;
  opacity: 0;
  display: block;
}
```

- [ ] **Step 3: Open in browser and verify**

Expected: Response section is invisible — button is the only thing on screen. No layout shift, no errors.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add hidden response section"
```

---

### Task 5: CSS animations + JavaScript click behavior

**Files:**
- Modify: `index.html` — add keyframes, animation classes, and click handler

- [ ] **Step 1: Add keyframe animations (append to `<style>` block)**

```css
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes bounceIn {
  0%   { opacity: 0; transform: scale(0.5); }
  60%  { opacity: 1; transform: scale(1.08); }
  80%  { transform: scale(0.97); }
  100% { transform: scale(1); }
}

.hello-text.animate {
  animation: fadeIn 0.4s ease forwards;
}

.kermit.animate {
  animation: bounceIn 0.6s ease forwards;
  animation-delay: 0.15s;
}
```

- [ ] **Step 2: Replace `// behavior goes here` in the `<script>` block with the click handler**

```javascript
const btn = document.getElementById('helloBtn');
const response = document.getElementById('response');
const helloText = response.querySelector('.hello-text');
const kermit = response.querySelector('.kermit');

btn.addEventListener('click', () => {
  // Reset any previous animation so it replays cleanly
  helloText.classList.remove('animate');
  kermit.classList.remove('animate');
  response.classList.remove('visible');

  // Force a reflow so removing + re-adding the class triggers the animation again
  void response.offsetWidth;

  response.classList.add('visible');

  // Stagger the animation starts via rAF to ensure class changes are applied fresh
  requestAnimationFrame(() => {
    helloText.classList.add('animate');
    kermit.classList.add('animate');
  });
});
```

- [ ] **Step 3: Open in browser and verify the full flow**

1. Page loads — only the button is visible
2. Click the button — "hello Mel 👋" fades up from below, then Kermit bounces in
3. Click the button again — animations reset and replay from the start
4. No console errors throughout

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add click behavior and animations"
```

---

### Task 6: Final polish and `.gitignore`

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Create `.gitignore` to exclude brainstorm files**

```
.superpowers/
```

- [ ] **Step 2: Final manual test checklist**

Open `index.html` and confirm each item:
- [ ] Dark navy background fills the entire viewport
- [ ] Button is centered with pink-to-red gradient and glow shadow
- [ ] Hovering the button lifts it; clicking depresses it
- [ ] First click: "hello Mel 👋" fades in, then Kermit bounces in below
- [ ] Second click: sequence resets and plays again cleanly
- [ ] GIF loads (requires internet connection to Giphy CDN)
- [ ] No console errors

- [ ] **Step 3: Commit**

```bash
git add .gitignore
git commit -m "chore: add gitignore for superpowers brainstorm files"
```
