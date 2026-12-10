# Web Tech Exam — Last-Minute Revision Guide

> **Paper pattern (as you told me):** 2 questions.
> **Q1:** HTML + CSS + JS (practical). **Q2:** React (practical).
> This guide is built from your 5 PPTs: HTML, CSS, Tailwind, JavaScript, and **React (Experiment 4 — Single Page E-Commerce Application)**.
> The React PPT's official experiment is the **e-commerce SPA**; its conditional-rendering demo is a **login/logout** example, which may also be your practical task. Both are covered.
> Read **Exam Strategy**, **React Login/Logout**, and **E-Commerce SPA** even if you skip the rest.

---

## 0. Exam Strategy (read this first)

### Time plan (assume ~2 hours)

| Time | What |
|---|---|
| 0–10 min | Read both questions. Pick the one you can finish 100%. |
| 10–60 min | Q1: build HTML structure → CSS → JS. **Working page > beautiful page.** |
| 60–100 min | Q2: React — Router + pages + `map()` first, then cart/login state, styling last. |
| 100–120 min | Test, fix console errors, add comments, submit. |

### What examiners actually check

1. **It runs without errors.** Open DevTools console; zero red errors.
2. **All asked features exist.** A feature not visible = not done.
3. **Semantic/valid HTML** (`<header>`, `<main>`, `<form>`, labels).
4. **CSS is external or in `<style>`** — not 50 inline styles.
5. **JS uses `addEventListener`** and handles empty/invalid input.
6. **React uses components + `useState`** — not one giant 300-line file if avoidable.
7. **React Router works** — clicking links must change the view without a page reload.
8. **Comments** on tricky logic. Cheap marks.

### Emergency rule

If React setup fails, still write the component code on paper/editor and explain it. If the browser preview fails, check:
`npm run dev` running? correct file imported? `export default App`? JSX tags closed? key prop on lists?

---

## 1. HTML — High-Yield Revision

### 1.1 Boilerplate (memorize)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Page</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- page content -->

  <script src="script.js"></script>
</body>
</html>
```

### 1.2 Basic tags cheat sheet

| Purpose | Tags |
|---|---|
| Headings | `<h1>` … `<h6>` |
| Paragraph | `<p>` |
| Line break / horizontal rule | `<br>`, `<hr>` |
| Bold / strong | `<b>`, `<strong>` |
| Italic / emphasis | `<i>`, `<em>` |
| Small / mark / delete / insert | `<small>`, `<mark>`, `<del>`, `<ins>` |
| Subscript / superscript | `<sub>`, `<sup>` (H₂O, x²) |
| Comment | `<!-- comment -->` |
| Link | `<a href="https://...">Text</a>` |
| Image | `<img src="pic.jpg" alt="description" width="300">` |
| Container | `<div>` (block), `<span>` (inline) |

**Link variants:**

```html
<a href="page.html">Internal page</a>
<a href="https://google.com" target="_blank" rel="noopener">New tab</a>
<a href="#section2">Jump to section</a>
<a href="mailto:a@b.com">Email</a>
<a href="tel:+919999999999">Call</a>
```

**Image path tip:** same folder → `src="pic.jpg"`; subfolder → `src="images/pic.jpg"`.

### 1.3 Lists

```html
<!-- Ordered -->
<ol type="1">
  <li>HTML</li>
  <li>CSS</li>
</ol>

<!-- Unordered -->
<ul type="disc">
  <li>React</li>
  <li>Node</li>
</ul>

<!-- Description -->
<dl>
  <dt>HTML</dt>
  <dd>Structure of the page</dd>
  <dt>CSS</dt>
  <dd>Presentation of the page</dd>
</dl>
```

### 1.4 Tables (very common exam task)

```html
<table border="1" cellpadding="8">
  <caption>Student Marks</caption>
  <thead>
    <tr>
      <th>Roll No</th>
      <th>Name</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>101</td>
      <td>Prath</td>
      <td>95</td>
    </tr>
    <tr>
      <td>102</td>
      <td>Amit</td>
      <td>88</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2">Total</td>
      <td>183</td>
    </tr>
  </tfoot>
</table>
```

- `colspan="2"` → merge columns, `rowspan="2"` → merge rows.
- `<thead>`, `<tbody>`, `<tfoot>` are optional but good practice.

### 1.5 Forms — the most likely Q1 task

**Form tag:**

```html
<form action="/submit" method="post">
  ...
</form>
```

| Attribute | Meaning |
|---|---|
| `action` | URL where data is sent on submit |
| `method="get"` | Data appended to URL (default); visible, length-limited; for search |
| `method="post"` | Data sent in request body; for passwords/files |
| `target` | Where response opens |
| `novalidate` | Disable built-in browser validation |

**Every important input type:**

```html
<form id="regForm" action="#" method="post">

  <!-- Text + label (always use for/id) -->
  <label for="name">Full Name:</label>
  <input type="text" id="name" name="name"
         placeholder="Enter name" maxlength="30" required>

  <!-- Password -->
  <label for="pass">Password:</label>
  <input type="password" id="pass" name="pass" minlength="6" required>

  <!-- Email / phone / URL / number -->
  <input type="email" name="email" placeholder="a@b.com" required>
  <input type="tel" name="phone" pattern="[0-9]{10}" placeholder="10-digit">
  <input type="url" name="site" placeholder="https://...">
  <input type="number" name="age" min="1" max="100" value="18">

  <!-- Date/time family -->
  <input type="date" name="dob">
  <input type="datetime-local" name="meeting">
  <input type="time" name="slot">
  <input type="month" name="month">
  <input type="week" name="week">

  <!-- Range / color / search / file -->
  <input type="range" name="rating" min="1" max="10" value="5">
  <input type="color" name="favColor" value="#ff0000">
  <input type="search" name="q" placeholder="Search...">
  <input type="file" name="resume" accept=".pdf,.docx">

  <!-- Radio: same name = one choice -->
  <p>Gender:</p>
  <input type="radio" id="male" name="gender" value="male" checked>
  <label for="male">Male</label>
  <input type="radio" id="female" name="gender" value="female">
  <label for="female">Female</label>

  <!-- Checkbox: multiple choices -->
  <p>Skills:</p>
  <input type="checkbox" id="html" name="skills" value="html" checked>
  <label for="html">HTML</label>
  <input type="checkbox" id="css" name="skills" value="css">
  <label for="css">CSS</label>

  <!-- Dropdown -->
  <label for="course">Course:</label>
  <select id="course" name="course" required>
    <option value="">-- Select --</option>
    <optgroup label="Web">
      <option value="html">HTML</option>
      <option value="react">React</option>
    </optgroup>
    <optgroup label="Other">
      <option value="python">Python</option>
    </optgroup>
  </select>

  <!-- Datalist = suggestions, but user can type anything -->
  <label for="city">City:</label>
  <input list="cities" id="city" name="city">
  <datalist id="cities">
    <option value="Mumbai">
    <option value="Pune">
    <option value="Delhi">
  </datalist>

  <!-- Textarea -->
  <label for="address">Address:</label>
  <textarea id="address" name="address" rows="4" cols="30"
            placeholder="Full address"></textarea>

  <!-- Hidden field -->
  <input type="hidden" name="formVersion" value="1.0">

  <button type="submit">Submit</button>
  <button type="reset">Reset</button>
</form>
```

**HTML5 validation attributes:** `required`, `minlength`, `maxlength`, `min`, `max`, `pattern`, `type="email"`, `type="url"`, `type="number"`.

**`<output>`, `<meter>`, `<progress>`:**

```html
<output name="result" for="a b">0</output>
<meter value="70" min="0" max="100" low="40" high="80">70%</meter>
<progress value="30" max="100">30%</progress>
```

### 1.6 HTML5 semantic layout (likely asked: "use semantic tags")

```html
<body>
  <header>
    <h1>My Website</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section id="home">
      <h2>Hero Section</h2>
      <p>Welcome to my page.</p>
    </section>

    <article>
      <h2>Latest Blog</h2>
      <p>Independent, self-contained content.</p>
    </article>

    <aside>
      <h3>Quick Links</h3>
      <p>Indirectly related content.</p>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 Prath. All rights reserved.</p>
  </footer>
</body>
```

| Semantic tag | Meaning |
|---|---|
| `<header>` | Intro / logo / nav |
| `<nav>` | Major navigation links |
| `<main>` | Main content (only one) |
| `<section>` | Thematic grouping, usually with heading |
| `<article>` | Self-contained (blog/forum/news) |
| `<aside>` | Sidebar / indirectly related |
| `<figure>` + `<figcaption>` | Image/diagram + caption |
| `<footer>` | Copyright/contact/links |
| `<details>` + `<summary>` | Collapsible content |
| `<mark>`, `<time>`, `<progress>`, `<meter>` | Inline semantic helpers |

> Non-semantic: `<div>`, `<span>`. Semantic: `<form>`, `<table>`, `<article>`, `<nav>`.

### 1.7 Audio / Video / YouTube

```html
<video width="400" controls autoplay muted loop poster="thumb.jpg">
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  Your browser does not support video.
</video>

<audio controls>
  <source src="song.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>

<iframe width="560" height="315"
        src="https://www.youtube.com/embed/VIDEO_ID"
        title="YouTube video" frameborder="0" allowfullscreen></iframe>
```

**Gotchas:** `autoplay` usually needs `muted`; `controls` shows play/pause/volume; `<source>` lets the browser pick the first supported format.

### 1.8 Canvas vs SVG (theory + small code)

```html
<canvas id="myCanvas" width="200" height="100"
        style="border:1px solid #000"></canvas>

<script>
  const c = document.getElementById("myCanvas");
  const ctx = c.getContext("2d");
  ctx.fillStyle = "blue";
  ctx.fillRect(10, 10, 100, 50);        // rectangle
  ctx.beginPath();
  ctx.arc(150, 50, 25, 0, 2 * Math.PI); // circle
  ctx.stroke();
  ctx.font = "16px Arial";
  ctx.fillText("Hello", 20, 90);
</script>
```

```html
<svg width="200" height="100">
  <rect x="10" y="10" width="100" height="50" fill="blue" />
  <circle cx="150" cy="50" r="25" stroke="black" fill="none" />
  <text x="20" y="90">Hello</text>
</svg>
```

| Canvas | SVG |
|---|---|
| Pixel-based, drawn via JS | XML-based vector shapes |
| Redraw whole scene to change | Each shape is an object; can re-render |
| Good for games/animations/heavy drawing | Good for icons/logos/charts, scalable |
| Not searchable | Searchable/indexable |

### 1.9 Geolocation (probably theory only)

```html
<button onclick="getLocation()">Get My Location</button>
<p id="demo"></p>

<script>
function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(showPosition, showError);
  } else {
    document.getElementById("demo").textContent = "Geolocation not supported.";
  }
}
function showPosition(pos) {
  document.getElementById("demo").textContent =
    "Latitude: " + pos.coords.latitude +
    ", Longitude: " + pos.coords.longitude;
}
function showError(err) {
  document.getElementById("demo").textContent = "Error: " + err.message;
}
</script>
```

`watchPosition()` tracks continuously; `clearWatch()` stops it.

---

## 2. CSS — High-Yield Revision

### 2.1 Syntax + 3 ways to add CSS

```css
selector {
  property: value;
  property2: value2;
}
```

**1. Inline** (highest priority, hardest to maintain):

```html
<h1 style="color:#36C; margin-left:40px;">Hello</h1>
```

**2. Embedded / internal:**

```html
<head>
  <style>
    body { background-color: linen; }
    h1 { color: maroon; margin-left: 40px; }
  </style>
</head>
```

**3. External** (best practice):

```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

**4. `@import`** (inside CSS or `<style>`):

```css
@import url("mystyle.css");
```

> Priority: inline > internal/external (whichever comes later) > browser default.
> For equal specificity, **last rule wins**.

### 2.2 Selectors + specificity

```css
* { }                  /* universal */
h1 { }                 /* type */
.box { }               /* class */
#main { }              /* id */
h1, h2, h3 { }         /* group */
div p { }              /* descendant (any depth) */
div > p { }            /* direct child */
h1 + p { }             /* adjacent sibling */
h1 ~ p { }             /* general sibling */
input[type="text"] { } /* attribute */
a:hover { }            /* pseudo-class */
p::first-line { }      /* pseudo-element */
```

**Specificity (highest → lowest):**
`!important` > inline style > `#id` > `.class`, `[attr]`, `:hover` > `tag`, `::pseudo-element` > universal.

**Common text properties:**

```css
p {
  color: #333;                 /* name, hex, rgb(), hsl() */
  background-color: #f5f5f5;
  font-family: Arial, sans-serif;
  font-size: 16px;
  font-weight: bold;           /* 100–900 */
  font-style: italic;
  text-align: center;          /* left | right | center | justify */
  text-decoration: underline;
  text-transform: uppercase;   /* lowercase | capitalize */
  line-height: 1.6;
  letter-spacing: 1px;
  text-shadow: 1px 1px 2px gray;
}
```

### 2.3 Box model

```
+---------------------------+
|        margin             |
|  +---------------------+  |
|  |      border         |  |
|  |  +---------------+  |  |
|  |  |    padding    |  |  |
|  |  |  +---------+  |  |  |
|  |  |  | content |  |  |  |
|  |  |  +---------+  |  |  |
|  |  +---------------+  |  |
|  +---------------------+  |
+---------------------------+
```

```css
* { box-sizing: border-box; }  /* width includes padding + border */

.box {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  margin: 10px auto;           /* auto centers a block */
  border-radius: 8px;
}
```

### 2.4 Backgrounds, display, position

```css
.hero {
  background-color: #111;
  background-image: url("bg.jpg");
  background-size: cover;        /* cover | contain */
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
}

/* Shorthand */
.hero { background: #111 url("bg.jpg") center/cover no-repeat; }
```

| `display` | Behaviour |
|---|---|
| `block` | Full width, new line (`div`, `p`, `h1`) |
| `inline` | Only content width, no width/height (`span`, `a`) |
| `inline-block` | Inline but accepts width/height |
| `none` | Removed from layout |
| `flex` / `grid` | Layout containers |

```css
.parent { position: relative; }
.child  { position: absolute; top: 10px; right: 10px; }
.fixed  { position: fixed; bottom: 20px; right: 20px; }
.sticky { position: sticky; top: 0; }
```

`z-index` controls stacking (higher = on top; needs positioned element).

### 2.5 Pseudo-classes (order matters — LVHA)

```css
a:link    { color: blue; }
a:visited { color: purple; }
a:hover   { color: red; }
a:active  { color: green; }
input:focus { outline: 2px solid blue; }
li:first-child { font-weight: bold; }
li:last-child  { border: none; }
li:nth-child(2n) { background: #eee; }
```

> `:hover` must come after `:link`/`:visited`; `:active` after `:hover`.
> Pseudo-class names are case-insensitive.

### 2.6 Flexbox (must know)

```css
.container {
  display: flex;
  flex-direction: row;        /* row | column | row-reverse | column-reverse */
  justify-content: center;    /* main axis: flex-start | center | space-between | space-around | space-evenly */
  align-items: center;        /* cross axis: stretch | center | flex-start | flex-end */
  flex-wrap: wrap;            /* nowrap | wrap */
  gap: 16px;
}
```

Item properties:

```css
.item {
  flex: 1;              /* grow */
  flex-grow: 1;
  flex-shrink: 0;
  flex-basis: 200px;
  align-self: flex-end; /* override align-items for one item */
  order: 2;             /* reorder visually */
}
```

**Centering trick (memorize):**

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

### 2.7 Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 equal columns */
  grid-template-rows: 100px auto;
  gap: 10px;
}

.span-2 {
  grid-column: 1 / 3;       /* start line 1, end line 3 */
  /* or */ grid-column: span 2;
}

.grid-area {
  grid-column: 2 / 4;
  grid-row: 1 / 2;
}
```

**Flex vs Grid:** Flex = one dimension (row **or** column). Grid = two dimensions (rows **and** columns).

### 2.8 Media queries (responsive)

```css
/* Mobile-first base styles */
.card { width: 100%; }

/* Tablet and up */
@media (min-width: 768px) {
  .card { width: 48%; }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .card { width: 30%; }
}

/* Print */
@media print {
  nav, footer { display: none; }
}
```

Add this to every page: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.

### 2.9 Complete Q1-style static page (copy/adapt)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>College Landing Page</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial, sans-serif; color: #222; }

    header {
      background: #1e293b; color: white; padding: 16px 40px;
      display: flex; justify-content: space-between; align-items: center;
      position: sticky; top: 0; z-index: 10;
    }
    nav a { color: white; text-decoration: none; margin-left: 20px; }
    nav a:hover { color: #38bdf8; }

    .hero {
      min-height: 70vh; display: flex; flex-direction: column;
      justify-content: center; align-items: center; text-align: center;
      background: linear-gradient(135deg, #e0f2fe, #f8fafc); padding: 40px 20px;
    }
    .hero h1 { font-size: 3rem; margin-bottom: 12px; }
    .hero p { max-width: 600px; margin-bottom: 24px; color: #475569; }

    .btn {
      background: #2563eb; color: white; padding: 12px 24px;
      border: none; border-radius: 8px; cursor: pointer; font-size: 1rem;
    }
    .btn:hover { background: #1d4ed8; }

    .cards {
      display: grid; grid-template-columns: repeat(3, 1fr);
      gap: 20px; padding: 40px;
    }
    .card {
      background: #f8fafc; border: 1px solid #e2e8f0;
      border-radius: 12px; padding: 24px; box-shadow: 0 2px 8px rgba(0,0,0,.06);
    }
    .card h3 { margin-bottom: 8px; }

    footer { background: #1e293b; color: #cbd5e1; text-align: center; padding: 16px; }

    @media (max-width: 768px) {
      header { flex-direction: column; gap: 10px; }
      .hero h1 { font-size: 2rem; }
      .cards { grid-template-columns: 1fr; padding: 20px; }
    }
  </style>
</head>
<body>
  <header>
    <h1>My College</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#courses">Courses</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <h1>Learn. Build. Ship.</h1>
      <p>Hands-on courses in web development, React, and modern JavaScript.</p>
      <button class="btn" onclick="alert('Admission form coming soon!')">Apply Now</button>
    </section>

    <section class="cards" id="courses">
      <article class="card"><h3>HTML & CSS</h3><p>Build responsive layouts.</p></article>
      <article class="card"><h3>JavaScript</h3><p>Control flow, loops, DOM.</p></article>
      <article class="card"><h3>React</h3><p>Components, state, hooks.</p></article>
    </section>
  </main>

  <footer id="contact">
    <p>&copy; 2026 My College | contact@mycollege.edu</p>
  </footer>
</body>
</html>
```

---

## 3. Tailwind CSS — High-Yield Revision

### 3.1 Setup (play CDN — perfect for exams)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tailwind Page</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-slate-100">
  <!-- content -->
</body>
</html>
```

> PPT says: copy the Play CDN script into `<head>`, install Node.js, and optionally the "Tailwind CSS IntelliSense" VS Code extension. For production: `npm install tailwindcss`, config, `@tailwind base/components/utilities`.

### 3.2 Utility classes you will actually use

| Category | Classes |
|---|---|
| Spacing | `p-4`, `px-6`, `py-2`, `m-4`, `mx-auto`, `mt-8`, `gap-4` |
| Sizing | `w-full`, `w-1/2`, `w-80`, `h-screen`, `min-h-screen`, `max-w-5xl` |
| Text | `text-sm`, `text-xl`, `text-4xl`, `font-bold`, `text-center`, `text-white` |
| Colors | `bg-blue-600`, `text-slate-700`, `border-gray-300` |
| Flex | `flex`, `flex-col`, `items-center`, `justify-between`, `justify-center` |
| Grid | `grid`, `grid-cols-1`, `grid-cols-3`, `gap-6` |
| Border/radius | `border`, `border-2`, `border-purple-900`, `rounded`, `rounded-xl`, `rounded-full` |
| Shadow | `shadow`, `shadow-md`, `shadow-lg` |
| Hover/focus | `hover:bg-white`, `hover:text-purple-900`, `focus:outline-none`, `focus:ring-2` |
| Responsive | `md:grid-cols-3`, `lg:text-6xl`, `sm:flex-row` |
| Misc | `hidden`, `block`, `object-cover`, `transition`, `duration-300` |

### 3.3 Navbar + hero (from the PPT, cleaned up)

```html
<nav class="bg-white shadow-md px-6 py-4 flex items-center justify-between">
  <div class="flex items-center gap-2">
    <img src="logo.png" alt="Logo" class="h-10 w-10 rounded-full">
    <span class="text-xl font-bold text-purple-900">PhoneHub</span>
  </div>

  <ul class="hidden md:flex gap-8 text-gray-700">
    <li><a href="#" class="hover:text-purple-700">Home</a></li>
    <li><a href="#" class="hover:text-purple-700">Products</a></li>
    <li><a href="#" class="hover:text-purple-700">About</a></li>
  </ul>

  <button class="bg-purple-800 text-white px-4 py-2 rounded-lg
                 hover:bg-white hover:text-purple-900 hover:border-2
                 hover:border-purple-900 transition">
    Login
  </button>
</nav>

<main class="bg-fuchsia-100 flex flex-col md:flex-row justify-around items-center px-6 py-20">
  <div class="max-w-xl">
    <h1 class="text-5xl md:text-6xl font-bold leading-tight">The best phones in the town</h1>
    <p class="py-4 text-gray-700">
      Lorem ipsum dolor sit amet consectetur adipisicing elit.
      Laudantium nesciunt sed quibusdam harum sequi iure.
    </p>
    <div class="my-4 flex gap-3">
      <button class="bg-purple-800 px-4 py-2 rounded-2xl text-white
                     hover:bg-white hover:text-purple-900 hover:border-2
                     hover:border-purple-900 transition">Buy Now</button>
      <button class="bg-purple-800 px-4 py-2 rounded-2xl text-white
                     hover:bg-white hover:text-purple-900 hover:border-2
                     hover:border-purple-900 transition">Contact Us</button>
    </div>
  </div>
  <img src="bg.png" alt="Phone" class="h-80 object-contain">
</main>
```

**Mental model:** `bg-*` background, `text-*` text color/size, `p-*` padding, `m-*` margin, `flex` + `items-*`/`justify-*` alignment, `md:` = ≥768px, `hover:` = on hover.

---

## 4. JavaScript — High-Yield Revision

> Your Exp 3 is specifically **control flow statements and loops**. The JS question is very likely a small program + form/DOM interaction. Prioritize sections 4.5, 4.6, 4.9, 4.10.

### 4.1 Three ways to include JS

```html
<!-- 1. Embedded -->
<script>
  console.log("Hello");
</script>

<!-- 2. Inline event -->
<button onclick="alert('Clicked')">Click me</button>

<!-- 3. External -->
<script src="script.js"></script>
```

Put `<script>` at the end of `<body>` (or use `defer`) so the DOM exists before JS runs.

### 4.2 Variables, scope, const

```js
var   a = 10;   // function-scoped, can redeclare, hoisted (undefined)
let   b = 20;   // block-scoped, cannot redeclare, must declare before use
const c = 30;   // block-scoped, cannot redeclare/reassign
```

| Scope | Meaning |
|---|---|
| Global | Declared outside any function — accessible everywhere |
| Function/local | Declared inside a function — only inside it |
| Block | Inside `{ }` with `let`/`const` |

```js
const user = { name: "Prath", age: 20 };
user.age = 21;          // ✅ allowed (mutating property)
// user = {};           // ❌ TypeError (reassigning constant reference)

const nums = [1, 2, 3];
nums.push(4);           // ✅ allowed
// nums = [5];          // ❌
```

> `const` = constant **reference**, not constant value.

### 4.3 Data types + operators

```js
// Primitive: string, number, boolean, null, undefined, symbol, bigint
// Object: object, array, function

let x = 5;
x == "5"    // true  (loose, type coercion)
x === "5"   // false (strict, value + type)
```

| Operator | Meaning |
|---|---|
| `+ - * / ** %` | Arithmetic (`**` exponent, `%` remainder) |
| `++ --` | Increment / decrement |
| `= += -= *= /= %= **=` | Assignment |
| `== !=` | Loose equality (coerces) |
| `=== !==` | Strict equality (recommended) |
| `> < >= <=` | Comparison |
| `&& \|\| !` | Logical AND / OR / NOT |
| `? :` | Ternary |

```js
let age = 17;
let voteable = (age < 18) ? "Too young" : "Old enough";
```

**String + number trap:**

```js
"5" + 2   // "52"  (string concatenation)
"5" - 2   // 3     (numeric subtraction)
5 + 2 + "1" // "71"
```

**Display methods:**

```js
document.getElementById("demo").innerHTML = "Hello"; // into element
document.write("Hello");                             // into page (avoid)
window.alert("Hello");                               // alert box
console.log("Hello");                                // console
```

### 4.4 Conditionals

```js
let marks = 78;

if (marks >= 90) {
  console.log("A+");
} else if (marks >= 75) {
  console.log("A");
} else if (marks >= 60) {
  console.log("B");
} else {
  console.log("Fail");
}

// switch
let day = 3;
switch (day) {
  case 1: console.log("Monday"); break;
  case 2: console.log("Tuesday"); break;
  case 3: console.log("Wednesday"); break;
  default: console.log("Other day");
}
```

> Forgetting `break` causes **fall-through** (executes next cases too).

### 4.5 Loops (the core of Exp 3)

```js
// for
for (let i = 1; i <= 5; i++) {
  console.log(i);
}

// while
let i = 1;
while (i <= 5) {
  console.log(i);
  i++;
}

// do-while: runs at least once
let j = 10;
do {
  console.log(j);
  j++;
} while (j < 5);   // prints 10 once

// for...of — values of iterable (array, string)
for (const ch of "Hi") console.log(ch);
for (const n of [10, 20, 30]) console.log(n);

// for...in — keys/properties of object
const student = { name: "Prath", age: 20 };
for (const key in student) {
  console.log(key, student[key]);
}

// forEach — array method
[10, 20, 30].forEach(function (val, index) {
  console.log(index, val);
});

// break / continue
for (let k = 1; k <= 10; k++) {
  if (k === 5) break;       // stop loop
  if (k % 2 === 0) continue; // skip this iteration
  console.log(k);
}
```

**Nested loop — star pattern:**

```js
for (let r = 1; r <= 5; r++) {
  let row = "";
  for (let c = 1; c <= r; c++) row += "* ";
  console.log(row);
}
// *
// * *
// * * *
// * * * *
// * * * * *
```

### 4.6 Must-know loop programs (write these from memory)

```js
// 1. Sum 1..n
let n = 10, sum = 0;
for (let i = 1; i <= n; i++) sum += i;
console.log(sum); // 55

// 2. Factorial
function factorial(n) {
  let fact = 1;
  for (let i = 2; i <= n; i++) fact *= i;
  return fact;
}
console.log(factorial(5)); // 120

// 3. Even/odd in a range
for (let i = 1; i <= 20; i++) {
  console.log(i, i % 2 === 0 ? "Even" : "Odd");
}

// 4. Prime check
function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) return false;
  }
  return true;
}
console.log(isPrime(17)); // true

// 5. Reverse a string
function reverse(str) {
  let out = "";
  for (let i = str.length - 1; i >= 0; i--) out += str[i];
  return out;
}
console.log(reverse("React")); // tcaeR

// 6. Palindrome
function isPalindrome(str) {
  const clean = str.toLowerCase().replace(/[^a-z0-9]/g, "");
  return clean === reverse(clean);
}

// 7. Fibonacci series
let a = 0, b = 1;
for (let i = 1; i <= 8; i++) {
  console.log(a);
  [a, b] = [b, a + b];
}

// 8. Sum of digits
let num = 1234, digitSum = 0;
while (num > 0) {
  digitSum += num % 10;
  num = Math.floor(num / 10);
}
console.log(digitSum); // 10

// 9. Multiplication table
let t = 7;
for (let i = 1; i <= 10; i++) console.log(`${t} x ${i} = ${t * i}`);

// 10. Largest of three
function largest(a, b, c) {
  return a > b ? (a > c ? a : c) : (b > c ? b : c);
}

// 11. Count vowels
let str = "Web Technology", vowels = 0;
for (const ch of str.toLowerCase()) {
  if ("aeiou".includes(ch)) vowels++;
}
console.log(vowels);
```

### 4.7 Functions + arrays + objects

```js
// Function declaration (hoisted)
function add(a, b) { return a + b; }

// Function expression
const sub = function (a, b) { return a - b; };

// Arrow function
const mul = (a, b) => a * b;
const square = n => n * n;

// Default + rest
function greet(name = "Guest") { return `Hello, ${name}!`; }
function total(...nums) { return nums.reduce((s, n) => s + n, 0); }

// Arrays
const arr = [1, 2, 3];
arr.push(4);            // add end
arr.pop();              // remove end
arr.unshift(0);         // add start
arr.shift();            // remove start
arr.length;
arr.includes(2);
arr.indexOf(3);
arr.slice(1, 3);        // copy [2,3]
arr.splice(1, 1);       // remove 1 item at index 1 (mutates)
arr.join(", ");
arr.reverse();
arr.sort((a, b) => a - b);

// Higher-order
const nums = [1, 2, 3, 4];
nums.map(n => n * 2);            // [2,4,6,8]
nums.filter(n => n % 2 === 0);   // [2,4]
nums.reduce((s, n) => s + n, 0); // 10
nums.find(n => n > 2);           // 3
nums.some(n => n > 3);           // true
nums.every(n => n > 0);          // true

// Objects
const user = {
  name: "Prath",
  age: 20,
  greet() { return `Hi ${this.name}`; }
};
console.log(user.name);
console.log(user["age"]);
const { name, age } = user;   // destructuring
```

### 4.8 DOM basics

```html
<h1 id="title">Old</h1>
<p class="msg">First</p>
<input id="nameInput" type="text">
<button id="btn">Click</button>
```

```js
// Select
const title = document.getElementById("title");
const msg = document.querySelector(".msg");          // first match
const all = document.querySelectorAll(".msg");       // NodeList
const byTag = document.getElementsByTagName("p");

// Read / write
title.textContent = "New Title";
title.innerHTML = "<em>New</em> Title";
document.getElementById("nameInput").value;          // input value
msg.style.color = "red";
msg.classList.add("active");
msg.classList.remove("hidden");
msg.classList.toggle("dark");

// Create + append
const li = document.createElement("li");
li.textContent = "New item";
document.querySelector("ul").appendChild(li);

// Events
document.getElementById("btn").addEventListener("click", function (e) {
  e.preventDefault();
  alert("Clicked!");
});
```

**Common events:** `click`, `dblclick`, `submit`, `change`, `input`, `keydown`, `keyup`, `mouseover`, `mouseout`, `load`, `focus`, `blur`.

> Use `textContent` for plain text, `innerHTML` only when inserting HTML. Always `preventDefault()` on form submit when validating with JS.

### 4.9 Form elements collection (from the PPT)

```html
<form id="myForm" action="/action_page.php">
  First name: <input type="text" name="fname" value="Sharvari"><br>
  Last name: <input type="text" name="lname" value="Patil"><br>
  <input type="submit" value="Submit">
</form>

<button onclick="myFunction()">Try it</button>
<p id="demo"></p>

<script>
function myFunction() {
  const form = document.getElementById("myForm");
  let text = "";
  for (let i = 0; i < form.length; i++) {
    text += form.elements[i].value + "<br>";
  }
  document.getElementById("demo").innerHTML = text;
}
</script>
```

Output shows every control’s value: `Sharvari`, `Patil`, `Submit`.

### 4.10 Complete form validation (very likely Q1 JS task)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Registration Form</title>
  <style>
    body { font-family: Arial; background: #f1f5f9; }
    form { max-width: 420px; margin: 40px auto; background: white;
           padding: 24px; border-radius: 10px; box-shadow: 0 2px 10px #0002; }
    label { display: block; margin-top: 12px; font-weight: bold; }
    input, select { width: 100%; padding: 9px; margin-top: 4px;
                    border: 1px solid #cbd5e1; border-radius: 6px; }
    button { margin-top: 18px; width: 100%; padding: 10px; border: none;
             background: #2563eb; color: white; border-radius: 6px; cursor: pointer; }
    .error { color: #dc2626; font-size: 13px; margin-top: 4px; }
  </style>
</head>
<body>
  <form id="regForm" novalidate>
    <h2>Register</h2>

    <label for="name">Name</label>
    <input type="text" id="name" placeholder="Your name">
    <div class="error" id="nameErr"></div>

    <label for="email">Email</label>
    <input type="email" id="email" placeholder="a@b.com">
    <div class="error" id="emailErr"></div>

    <label for="pass">Password</label>
    <input type="password" id="pass" placeholder="Min 6 characters">
    <div class="error" id="passErr"></div>

    <label for="confirm">Confirm Password</label>
    <input type="password" id="confirm" placeholder="Repeat password">
    <div class="error" id="confirmErr"></div>

    <button type="submit">Create Account</button>
    <p id="success" class="error" style="color:green"></p>
  </form>

  <script>
    const form = document.getElementById("regForm");

    form.addEventListener("submit", function (e) {
      e.preventDefault();

      // clear old errors
      ["nameErr", "emailErr", "passErr", "confirmErr", "success"].forEach(id => {
        document.getElementById(id).textContent = "";
      });

      const name = document.getElementById("name").value.trim();
      const email = document.getElementById("email").value.trim();
      const pass = document.getElementById("pass").value;
      const confirm = document.getElementById("confirm").value;

      let valid = true;

      if (name.length < 3) {
        document.getElementById("nameErr").textContent = "Name must be at least 3 characters.";
        valid = false;
      }
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        document.getElementById("emailErr").textContent = "Enter a valid email.";
        valid = false;
      }
      if (pass.length < 6) {
        document.getElementById("passErr").textContent = "Password must be at least 6 characters.";
        valid = false;
      }
      if (pass !== confirm) {
        document.getElementById("confirmErr").textContent = "Passwords do not match.";
        valid = false;
      }

      if (valid) {
        document.getElementById("success").textContent = "Registration successful!";
        form.reset();
      }
    });
  </script>
</body>
</html>
```

### 4.11 Other likely JS tasks

**Calculator:**

```html
<input id="num1" type="number" placeholder="First">
<input id="num2" type="number" placeholder="Second">
<select id="op">
  <option value="+">+</option>
  <option value="-">-</option>
  <option value="*">×</option>
  <option value="/">÷</option>
</select>
<button onclick="calculate()">Calculate</button>
<p id="result"></p>

<script>
function calculate() {
  const a = parseFloat(document.getElementById("num1").value);
  const b = parseFloat(document.getElementById("num2").value);
  const op = document.getElementById("op").value;
  let result;

  switch (op) {
    case "+": result = a + b; break;
    case "-": result = a - b; break;
    case "*": result = a * b; break;
    case "/": result = b !== 0 ? a / b : "Cannot divide by zero"; break;
    default:  result = "Invalid operation";
  }
  document.getElementById("result").textContent = "Result: " + result;
}
</script>
```

**Show/hide password, live character count, live clock** — all are `addEventListener` + `.value`/`.textContent` + `setInterval` patterns.

---

## 5. React — High-Yield Revision (Experiment 4)

> Your React PPT is **Experiment No 4: "Design and develop a Single Page E-Commerce Application using React."**
> Official requirements: functional components, component-based architecture, state management, event handling, conditional rendering, list rendering with `map()` + keys, and navigation with **React Router** to make an SPA.
> The PPT teaches these through small demos, including a **login/logout conditional-rendering example** (slides 28–30). That's almost certainly where the rumored login/logout question comes from.
> Sections 5.1–5.10 cover the PPT; Section 6 is the login/logout build; Section 7 is the full e-commerce SPA.

### 5.1 Setup with Vite (fastest)

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

**PPT's folder flow (memorize this):**

```
index.html          ← contains <div id="root"></div>
   ↓
src/main.jsx        ← createRoot().render(<App />)
   ↓
src/App.jsx         ← root component
   ↓
src/components/     ← reusable components (Navbar, ProductCard...)
src/pages/          ← route pages (Home, Products, Cart...)
```

PPT folder structure:

```
my-app/
├── public/
├── src/
│   ├── assets/
│   ├── components/       ← Header.jsx, StudentList.jsx, ...
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

> If the lab uses Create React App instead: `npx create-react-app my-app`, and the entry is `src/index.js`. The component code is the same.


### 5.2 JSX rules

```jsx
function App() {
  const name = "Prath";
  return (
    <div className="app">            {/* class → className */}
      <h1>Hello, {name}</h1>          {/* {expression} */}
      <img src="pic.jpg" alt="pic" /> {/* self-closing tags */}
      {name && <p>Welcome back!</p>}  {/* conditional */}
    </div>
  );
}
export default App;
```

- One parent element per return (use `<>...</>` fragment if needed).
- `className`, not `class`; `htmlFor`, not `for`.
- Close all tags: `<input />`, `<br />`.
- JS expressions inside `{ }`; `{/* comments */}`.
- Styles are objects: `style={{ color: "red", fontSize: 16 }}`.

### 5.3 Components + props

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <div>{children}</div>
    </div>
  );
}

function App() {
  return (
    <>
      <Card title="HTML">Structure</Card>
      <Card title="CSS">Style</Card>
    </>
  );
}
```

Props are read-only. To change data, keep state in the parent and pass callbacks down.

### 5.4 `useState` (the core hook)

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

> `setCount(count + 1)` uses the current value. For updates based on previous state in a fast sequence, use `setCount(prev => prev + 1)`.

### 5.5 Controlled inputs + form submit

```jsx
function NameForm() {
  const [name, setName] = useState("");
  const [submitted, setSubmitted] = useState("");

  function handleSubmit(e) {
    e.preventDefault();        // stop page reload
    if (!name.trim()) return;
    setSubmitted(name);
    setName("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Your name"
      />
      <button type="submit">Submit</button>
      {submitted && <p>Hello, {submitted}!</p>}
    </form>
  );
}
```

**Why controlled?** React state is the single source of truth: `value={state}` + `onChange` updates state.

### 5.6 Conditional rendering

```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
{error && <p className="error">{error}</p>}
{items.length === 0 && <p>No items yet.</p>}
```

### 5.7 Lists + keys

```jsx
const users = [
  { id: 1, name: "Prath" },
  { id: 2, name: "Amit" },
];

<ul>
  {users.map(user => (
    <li key={user.id}>{user.name}</li>
  ))}
</ul>
```

`key` must be stable and unique (id, not array index if items reorder).

### 5.8 `useEffect` (brief)

```jsx
import { useEffect, useState } from "react";

function Clock() {
  const [time, setTime] = useState(new Date().toLocaleTimeString());

  useEffect(() => {
    const id = setInterval(() => setTime(new Date().toLocaleTimeString()), 1000);
    return () => clearInterval(id);   // cleanup on unmount
  }, []);                             // [] = run once on mount

  return <h2>{time}</h2>;
}
```

Dependency array: `[]` once, `[value]` when value changes, omitted = every render.

### 5.9 Class components (PPT includes them; functional is preferred)

```jsx
import { Component } from "react";

class Welcome extends Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

export default Welcome;
```

```jsx
import { Component } from "react";

class ClassEvent extends Component {
  handleClick() {
    console.log("Class-based event handling");
  }

  render() {
    return (
      <div>
        This is a class component
        <button onClick={this.handleClick}>Click</button>
      </div>
    );
  }
}
```

> In the exam, use **functional components + hooks** unless the question explicitly says class components.

### 5.10 React Router (PPT slides 33–34)

```bash
npm install react-router-dom
```

```jsx
// App.jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Home from "./pages/Home";
import About from "./pages/About";
import Students from "./pages/Students";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/students" element={<Students />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

```jsx
// pages/Home.jsx
function Home() {
  return <h1>Home Page</h1>;
}
export default Home;
```

**Navigation with links (no page reload):**

```jsx
import { Link, NavLink, useNavigate } from "react-router-dom";

<Link to="/products">Products</Link>

<NavLink
  to="/cart"
  className={({ isActive }) => (isActive ? "active" : "")}
>
  Cart
</NavLink>
```

```jsx
// Programmatic navigation after login
const navigate = useNavigate();
navigate("/");
```

| Piece | Role |
|---|---|
| `<BrowserRouter>` | Enables routing; wrap the app once |
| `<Routes>` | Container for route definitions |
| `<Route path="/x" element={<X />} />` | URL → component |
| `<Link to="/x">` | SPA navigation (no reload) |
| `useNavigate()` | Navigate from code (after submit) |
| `useParams()` | Read URL params (`/product/:id`) |
| `path="*"` | 404 fallback |


---

## 6. ⭐ React Login / Logout Page (PPT conditional-rendering demo)

> The React PPT uses exactly this example on slides 28–30: *"If the user is logged in → show Welcome; if not → show Please Login."*
> Your friend's rumor is likely this task. The complete solution below uses one `isLoggedIn` state + conditional rendering.
> If the exam asks for the full e-commerce experiment instead, use Section 7; the login logic there is the same.

### 6.1 Approach (say this if asked to explain)

1. `isLoggedIn` state — `false` initially.
2. `email` / `password` state for controlled inputs.
3. `error` state for validation messages.
4. On submit: validate non-empty, compare with demo credentials, set `isLoggedIn(true)`.
5. Conditional render: if logged in show dashboard + Logout; else show login form.
6. Logout resets state and inputs.

### 6.2 Complete single-file solution (`src/App.jsx`)

```jsx
import { useState } from "react";

const DEMO_EMAIL = "admin@example.com";
const DEMO_PASSWORD = "admin123";

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  function handleLogin(e) {
    e.preventDefault();
    setError("");

    if (!email.trim() || !password.trim()) {
      setError("Please enter both email and password.");
      return;
    }

    if (email === DEMO_EMAIL && password === DEMO_PASSWORD) {
      setIsLoggedIn(true);
      setEmail("");
      setPassword("");
    } else {
      setError("Invalid email or password.");
    }
  }

  function handleLogout() {
    setIsLoggedIn(false);
    setError("");
  }

  if (isLoggedIn) {
    return (
      <div className="page">
        <div className="card">
          <h2>Welcome back! 👋</h2>
          <p>You are logged in as <strong>{DEMO_EMAIL}</strong>.</p>
          <button className="btn danger" onClick={handleLogout}>
            Logout
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="page">
      <form className="card" onSubmit={handleLogin}>
        <h2>Login</h2>

        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="admin@example.com"
        />

        <label htmlFor="password">Password</label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="admin123"
        />

        {error && <p className="error">{error}</p>}

        <button className="btn" type="submit">Login</button>

        <p className="hint">Demo: admin@example.com / admin123</p>
      </form>
    </div>
  );
}

export default App;
```

**`src/App.css` (or `index.css`):**

```css
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #f1f5f9;
  font-family: Arial, sans-serif;
}
.card {
  width: 340px;
  background: white;
  padding: 28px;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
  display: flex;
  flex-direction: column;
}
.card h2 { margin: 0 0 18px; text-align: center; }
.card label { margin-top: 12px; font-weight: bold; font-size: 14px; }
.card input {
  padding: 10px;
  margin-top: 5px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 15px;
}
.btn {
  margin-top: 20px;
  padding: 11px;
  border: none;
  border-radius: 6px;
  background: #2563eb;
  color: white;
  font-size: 15px;
  cursor: pointer;
}
.btn:hover { background: #1d4ed8; }
.btn.danger { background: #dc2626; }
.btn.danger:hover { background: #b91c1c; }
.error { color: #dc2626; font-size: 14px; margin: 10px 0 0; }
.hint { color: #64748b; font-size: 12px; text-align: center; margin-top: 14px; }
```

Make sure `import "./App.css";` is at the top of `App.jsx`.

### 6.3 Tailwind variant (same logic, utility classes)

Replace the JSX class names:

```jsx
<div className="min-h-screen flex items-center justify-center bg-slate-100 font-sans">
  <form onSubmit={handleLogin}
        className="w-80 bg-white p-7 rounded-xl shadow-lg flex flex-col">
    <h2 className="text-2xl font-bold text-center mb-4">Login</h2>

    <label htmlFor="email" className="mt-3 text-sm font-semibold">Email</label>
    <input id="email" type="email" value={email}
           onChange={(e) => setEmail(e.target.value)}
           placeholder="admin@example.com"
           className="mt-1 p-2.5 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />

    <label htmlFor="password" className="mt-3 text-sm font-semibold">Password</label>
    <input id="password" type="password" value={password}
           onChange={(e) => setPassword(e.target.value)}
           placeholder="admin123"
           className="mt-1 p-2.5 border border-slate-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />

    {error && <p className="text-red-600 text-sm mt-2">{error}</p>}

    <button type="submit"
            className="mt-5 py-2.5 bg-blue-600 text-white rounded-md hover:bg-blue-700">
      Login
    </button>
  </form>
</div>
```

### 6.4 Version with localStorage (bonus — “stay logged in”)

```jsx
import { useEffect, useState } from "react";

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(
    () => localStorage.getItem("loggedIn") === "true"
  );
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  useEffect(() => {
    localStorage.setItem("loggedIn", isLoggedIn);
  }, [isLoggedIn]);

  function handleLogin(e) {
    e.preventDefault();
    if (email === "admin@example.com" && password === "admin123") {
      setIsLoggedIn(true);
      setError("");
    } else {
      setError("Invalid credentials");
    }
  }

  function handleLogout() {
    setIsLoggedIn(false);
    setEmail("");
    setPassword("");
  }

  // ...same JSX as 6.2
}
```

### 6.5 Version with "show password" and multiple users (if they ask more)

```jsx
const [showPassword, setShowPassword] = useState(false);
const [users] = useState([
  { email: "admin@example.com", password: "admin123", name: "Admin" },
  { email: "student@example.com", password: "student123", name: "Student" },
]);
const [currentUser, setCurrentUser] = useState(null);

function handleLogin(e) {
  e.preventDefault();
  const found = users.find(u => u.email === email && u.password === password);
  if (found) {
    setCurrentUser(found);
    setError("");
  } else {
    setError("Invalid email or password.");
  }
}

// password input
<input type={showPassword ? "text" : "password"} ... />
<button type="button" onClick={() => setShowPassword(!showPassword)}>
  {showPassword ? "Hide" : "Show"}
</button>
```

> Use `type="button"` on the show/hide button inside a form — otherwise it submits the form.

### 6.6 Version with React Router (only if the exam asks for pages)

```bash
npm install react-router-dom
```

```jsx
import { BrowserRouter, Routes, Route, Navigate, useNavigate } from "react-router-dom";

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={
          isLoggedIn ? <Dashboard onLogout={() => setIsLoggedIn(false)} />
                     : <Navigate to="/login" />
        } />
        <Route path="/login" element={
          isLoggedIn ? <Navigate to="/" />
                     : <Login onLogin={() => setIsLoggedIn(true)} />
        } />
      </Routes>
    </BrowserRouter>
  );
}
```

For most practical exams, **conditional rendering (6.2) is enough and safer** — fewer moving parts.

### 6.7 Common React mistakes that cost marks

| Mistake | Fix |
|---|---|
| Page reloads on submit | `e.preventDefault()` |
| Typing in input does nothing | add `value` + `onChange` |
| `class=` in JSX | use `className` |
| `for=` in JSX | use `htmlFor` |
| State update doesn’t show | never mutate state; call setter with a new value |
| `useState` inside `if`/loop | hooks only at top level of component |
| Missing `key` in `.map` | add `key={item.id}` |
| `onClick={handleClick()}` | pass function: `onClick={handleClick}` or `() => fn(arg)` |
| Import error | `export default App` + correct relative path |

---

## 7. ⭐ E-Commerce SPA — Official Experiment 4

> The PPT's experiment statement: *"Design and develop a Single Page E-Commerce Application using React"* using functional components, state, events, conditional rendering, `map()` + keys, and React Router.
> Below is a complete, runnable mini ShopKart. It includes **products, cart state, login/logout, and 5 routes** — enough to demonstrate every requirement.

### 7.1 File structure

```
src/
├── main.jsx
├── App.jsx
├── App.css
├── components/
│   ├── Navbar.jsx
│   └── ProductCard.jsx
├── pages/
│   ├── Home.jsx
│   ├── Products.jsx
│   ├── Cart.jsx
│   ├── About.jsx
│   └── Login.jsx
└── data/
    └── products.js
```

### 7.2 Product data — `src/data/products.js`

```js
export const products = [
  { id: 1, name: "Wireless Headphones", price: 1999, image: "https://picsum.photos/seed/headphones/400/300" },
  { id: 2, name: "Smart Watch",         price: 2499, image: "https://picsum.photos/seed/watch/400/300" },
  { id: 3, name: "Bluetooth Speaker",   price: 1499, image: "https://picsum.photos/seed/speaker/400/300" },
  { id: 4, name: "Gaming Mouse",        price: 899,  image: "https://picsum.photos/seed/mouse/400/300" },
  { id: 5, name: "Mechanical Keyboard", price: 2999, image: "https://picsum.photos/seed/keyboard/400/300" },
  { id: 6, name: "USB-C Hub",           price: 1199, image: "https://picsum.photos/seed/hub/400/300" },
];
```

> Offline lab? Replace the image URL with a local file (`/img/headphones.jpg`) or a colored `<div>` placeholder. The logic doesn't depend on images.

### 7.3 Root component — `src/App.jsx`

```jsx
import { useState } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

import Navbar from "./components/Navbar";
import Home from "./pages/Home";
import Products from "./pages/Products";
import Cart from "./pages/Cart";
import About from "./pages/About";
import Login from "./pages/Login";
import "./App.css";

function App() {
  const [user, setUser] = useState(null);   // null = logged out
  const [cart, setCart] = useState([]);     // [{...product, qty}]

  // Add product or increase its quantity
  function addToCart(product) {
    setCart((prev) => {
      const existing = prev.find((item) => item.id === product.id);
      if (existing) {
        return prev.map((item) =>
          item.id === product.id ? { ...item, qty: item.qty + 1 } : item
        );
      }
      return [...prev, { ...product, qty: 1 }];
    });
  }

  function removeFromCart(id) {
    setCart((prev) => prev.filter((item) => item.id !== id));
  }

  function logout() {
    setUser(null);
  }

  const cartCount = cart.reduce((sum, item) => sum + item.qty, 0);

  return (
    <BrowserRouter>
      <Navbar user={user} cartCount={cartCount} onLogout={logout} />

      <Routes>
        <Route path="/" element={<Home addToCart={addToCart} />} />
        <Route path="/products" element={<Products addToCart={addToCart} />} />
        <Route
          path="/cart"
          element={<Cart cart={cart} removeFromCart={removeFromCart} />}
        />
        <Route path="/about" element={<About />} />
        <Route
          path="/login"
          element={<Login user={user} onLogin={setUser} />}
        />
        <Route path="*" element={<h2 className="not-found">404 — Page Not Found</h2>} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**State design (say this in viva):** `user` and `cart` live in `App` because Navbar, Login, Products, and Cart all need them — this is **lifting state up**. Props pass data down; callbacks pass actions up.

### 7.4 Navbar — `src/components/Navbar.jsx`

```jsx
import { Link } from "react-router-dom";

function Navbar({ user, cartCount, onLogout }) {
  return (
    <nav className="navbar">
      <Link to="/" className="logo">🛒 ShopKart</Link>

      <div className="nav-links">
        <Link to="/">Home</Link>
        <Link to="/products">Products</Link>
        <Link to="/about">About</Link>
        <Link to="/cart">Cart ({cartCount})</Link>

        {/* Conditional rendering: login state */}
        {user ? (
          <>
            <span className="greeting">Hi, {user.name}</span>
            <button className="btn small danger" onClick={onLogout}>
              Logout
            </button>
          </>
        ) : (
          <Link to="/login" className="btn small">Login</Link>
        )}
      </div>
    </nav>
  );
}

export default Navbar;
```

### 7.5 Product card — `src/components/ProductCard.jsx`

```jsx
function ProductCard({ product, addToCart }) {
  return (
    <article className="product-card">
      <img src={product.image} alt={product.name} />
      <h3>{product.name}</h3>
      <p className="price">₹{product.price}</p>
      <button className="btn" onClick={() => addToCart(product)}>
        Add to Cart
      </button>
    </article>
  );
}

export default ProductCard;
```

### 7.6 Home — `src/pages/Home.jsx`

```jsx
import { Link } from "react-router-dom";
import ProductCard from "../components/ProductCard";
import { products } from "../data/products";

function Home({ addToCart }) {
  const featured = products.slice(0, 3);

  return (
    <main>
      <section className="hero">
        <h1>Mega Sale — Up to 50% Off</h1>
        <p>Gadgets that make your everyday better.</p>
        <Link to="/products" className="btn">Shop Now</Link>
      </section>

      <section className="section">
        <h2>Featured Products</h2>
        <div className="product-grid">
          {featured.map((product) => (
            <ProductCard
              key={product.id}
              product={product}
              addToCart={addToCart}
            />
          ))}
        </div>
      </section>
    </main>
  );
}

export default Home;
```

### 7.7 Products — `src/pages/Products.jsx`

```jsx
import ProductCard from "../components/ProductCard";
import { products } from "../data/products";

function Products({ addToCart }) {
  return (
    <main className="section">
      <h1>All Products</h1>
      <p>{products.length} products available</p>

      <div className="product-grid">
        {products.map((product) => (
          <ProductCard
            key={product.id}          // stable unique key — required
            product={product}
            addToCart={addToCart}
          />
        ))}
      </div>
    </main>
  );
}

export default Products;
```

### 7.8 Cart — `src/pages/Cart.jsx`

```jsx
function Cart({ cart, removeFromCart }) {
  const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

  // Conditional rendering: empty state
  if (cart.length === 0) {
    return (
      <main className="section">
        <h1>Your Cart</h1>
        <p>Your cart is empty. Add some products!</p>
      </main>
    );
  }

  return (
    <main className="section">
      <h1>Your Cart</h1>

      <table className="cart-table">
        <thead>
          <tr>
            <th>Product</th>
            <th>Price</th>
            <th>Qty</th>
            <th>Subtotal</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          {cart.map((item) => (
            <tr key={item.id}>
              <td>{item.name}</td>
              <td>₹{item.price}</td>
              <td>{item.qty}</td>
              <td>₹{item.price * item.qty}</td>
              <td>
                <button
                  className="btn small danger"
                  onClick={() => removeFromCart(item.id)}
                >
                  Remove
                </button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>

      <h2>Total: ₹{total}</h2>
      <button className="btn" onClick={() => alert("Order placed successfully!")}>
        Checkout
      </button>
    </main>
  );
}

export default Cart;
```

### 7.9 About — `src/pages/About.jsx`

```jsx
function About() {
  return (
    <main className="section">
      <h1>About ShopKart</h1>
      <p>
        ShopKart is a single-page e-commerce demo built with React functional
        components, React Router, and useState.
      </p>
    </main>
  );
}

export default About;
```

### 7.10 Login — `src/pages/Login.jsx` (with redirect)

```jsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";

function Login({ user, onLogin }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const navigate = useNavigate();

  // Conditional rendering: already logged in
  if (user) {
    return (
      <main className="section">
        <h2>You are already logged in as {user.name}.</h2>
      </main>
    );
  }

  function handleSubmit(e) {
    e.preventDefault();
    setError("");

    if (!email.trim() || !password.trim()) {
      setError("Please fill in both fields.");
      return;
    }

    if (email === "admin@example.com" && password === "admin123") {
      onLogin({ name: "Admin", email });
      navigate("/");                       // programmatic navigation
    } else {
      setError("Invalid credentials. Try admin@example.com / admin123");
    }
  }

  return (
    <main className="section">
      <form className="login-form" onSubmit={handleSubmit}>
        <h2>Login</h2>

        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="admin@example.com"
        />

        <label htmlFor="password">Password</label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="admin123"
        />

        {error && <p className="error">{error}</p>}

        <button className="btn" type="submit">Login</button>
        <p className="hint">Demo: admin@example.com / admin123</p>
      </form>
    </main>
  );
}

export default Login;
```

### 7.11 Styles — `src/App.css`

```css
* { box-sizing: border-box; }
body { margin: 0; font-family: Arial, sans-serif; background: #f8fafc; color: #0f172a; }
a { text-decoration: none; color: inherit; }

.navbar {
  display: flex; justify-content: space-between; align-items: center;
  gap: 16px; flex-wrap: wrap;
  background: #1e293b; color: white; padding: 14px 32px;
}
.logo { font-size: 22px; font-weight: bold; }
.nav-links { display: flex; align-items: center; gap: 18px; flex-wrap: wrap; }
.nav-links a:hover { color: #38bdf8; }
.greeting { color: #cbd5e1; font-size: 14px; }

.btn {
  display: inline-block; border: none; cursor: pointer;
  background: #2563eb; color: white; padding: 10px 18px;
  border-radius: 8px; font-size: 15px;
}
.btn:hover { background: #1d4ed8; }
.btn.small { padding: 6px 12px; font-size: 14px; }
.btn.danger { background: #dc2626; }
.btn.danger:hover { background: #b91c1c; }

.hero {
  text-align: center; padding: 70px 20px;
  background: linear-gradient(135deg, #dbeafe, #f8fafc);
}
.hero h1 { font-size: 40px; margin: 0 0 12px; }

.section { padding: 32px; max-width: 1100px; margin: 0 auto; }
.product-grid {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
.product-card {
  background: white; padding: 16px; border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08); text-align: center;
}
.product-card img {
  width: 100%; height: 160px; object-fit: cover; border-radius: 8px;
}
.price { color: #2563eb; font-weight: bold; font-size: 18px; }

.cart-table { width: 100%; border-collapse: collapse; background: white; }
.cart-table th, .cart-table td {
  border: 1px solid #e2e8f0; padding: 10px; text-align: left;
}
.cart-table th { background: #f1f5f9; }

.login-form {
  max-width: 360px; margin: 40px auto; background: white;
  padding: 24px; border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
  display: flex; flex-direction: column;
}
.login-form label { margin-top: 12px; font-weight: bold; font-size: 14px; }
.login-form input {
  margin-top: 5px; padding: 10px; font-size: 15px;
  border: 1px solid #cbd5e1; border-radius: 6px;
}
.error { color: #dc2626; font-size: 14px; margin: 10px 0 0; }
.hint { color: #64748b; font-size: 12px; text-align: center; }
.not-found { text-align: center; padding: 60px; }

@media (max-width: 600px) {
  .navbar { flex-direction: column; align-items: flex-start; }
  .hero h1 { font-size: 28px; }
  .section { padding: 20px; }
}
```

### 7.12 Exam-day shortcuts for this build

- **Time short?** Keep the same file structure but merge small pages into `App.jsx`. Examiners care about components + Router + state, not file count.
- **No internet for images?** Use colored placeholders or skip images.
- **Minimum demo of every requirement:**
  - functional components → Navbar/ProductCard/pages
  - state → `user`, `cart`
  - events → Add to Cart, Remove, Login, Logout
  - conditional rendering → `user ? ... : ...`, `cart.length === 0`
  - `map()` + keys → product grid, cart rows
  - Router → `/`, `/products`, `/cart`, `/about`, `/login`
  - SPA → `<Link>` / `useNavigate`, no full reloads
- **Say this in viva:** cart state is lifted to `App` so Navbar (badge), Products (add), and Cart (remove/total) stay in sync.

---

## 8. React Written/Viva Quick Answers

| Question | Answer |
|---|---|
| What is React? | JS library for building component-based UIs (by Meta). |
| Virtual DOM? | In-memory DOM copy; React diffs changes and updates only what changed (reconciliation). |
| JSX? | JavaScript XML — HTML-like syntax compiled to `React.createElement` calls. |
| Component? | Reusable function returning JSX; starts with a capital letter. |
| Props vs state? | Props are read-only inputs from parent; state is internal mutable data managed by `useState`. |
| Controlled vs uncontrolled input? | Controlled: value comes from state + onChange. Uncontrolled: DOM holds value, read via `useRef`. |
| Why `key`? | Helps React identify added/removed/reordered list items efficiently. |
| What are hooks? | Functions like `useState`, `useEffect` that let function components use state/lifecycle. Rules: top level only, only in React functions. |
| `useEffect`? | Runs side effects after render; dependency array controls when; return function is cleanup. |
| Lifting state up? | Move shared state to the closest common parent and pass values/callbacks down. |
| Conditional rendering? | `&&`, ternary, or early return. |
| Props drilling? | Passing props through many intermediate components; Context solves it. |
| What is an SPA? | Single Page Application — one HTML page; JS swaps views without full reloads. |
| Why React Router? | Maps URLs to components and keeps browser history/back button working in an SPA. |
| `<Link>` vs `<a>`? | `<Link>` prevents full page reload and lets the router handle navigation; `<a>` reloads the page. |
| `useNavigate()`? | Returns a function to navigate programmatically, e.g. after login. |
| `BrowserRouter` vs `HashRouter`? | BrowserRouter uses clean URLs (`/cart`) and needs server fallback; HashRouter uses `#/cart` and works without server config. |

---

## 9. One-Hour-Before Checklist

### HTML
- [ ] `<!DOCTYPE html>`, `<html lang>`, `<meta charset>`, viewport
- [ ] Semantic tags: header/nav/main/section/article/footer
- [ ] Form has `action`, `method`, labels with `for`, `name` on every input
- [ ] Radio group shares the same `name`
- [ ] Table uses `thead`/`tbody`/`th`, `colspan` if needed
- [ ] Images have `alt`

### CSS
- [ ] External stylesheet linked correctly (`href="style.css"`)
- [ ] `* { margin:0; padding:0; box-sizing:border-box; }`
- [ ] Flex center trick for centering
- [ ] `:hover` effects on nav/buttons
- [ ] One media query for mobile
- [ ] No horizontal scrollbar at 360px width

### Tailwind
- [ ] CDN script in `<head>`
- [ ] Responsive prefixes (`md:`, `lg:`) used at least once
- [ ] `hover:` states on buttons/links

### JavaScript
- [ ] Script at end of body or `defer`
- [ ] `const`/`let`, not `var` (unless asked)
- [ ] `===` not `==`
- [ ] `addEventListener`, not inline `onclick` (unless demo)
- [ ] `e.preventDefault()` on form submit
- [ ] Empty-input validation + error messages
- [ ] `console.log` clean / no errors
- [ ] Loop has correct start, condition, increment (no infinite loop)

### React
- [ ] Components start with capital letters
- [ ] `useState` at top level
- [ ] Controlled inputs: `value` + `onChange`
- [ ] `className`, `htmlFor`, self-closing tags
- [ ] Conditional rendering for login/logout / empty cart
- [ ] `key` in `.map`
- [ ] `e.preventDefault()` in `onSubmit`
- [ ] Imports correct; `export default`
- [ ] Logout clears state/error
- [ ] Router installed: `npm install react-router-dom`
- [ ] `<BrowserRouter>` wraps `<Routes>`; `<Route path element>`
- [ ] Navigation uses `<Link>` / `useNavigate`, not `<a href>`
- [ ] Shared state lifted to `App` and passed via props
- [ ] `path="*"` 404 route if time permits

---

## 10. Practice Tasks (do at least these tonight)

### Q1 practice (pick 2, 30 min each)
1. **Student registration form** — name, email, password, confirm password, gender radio, skills checkbox, course select, address textarea; validate with JS; show success message.
2. **Semantic landing page** — header + nav + hero + 3 cards (grid/flex) + footer; responsive at 768px; hover effects.
3. **Table + CSS** — student marks table with `thead`/`tbody`, zebra striping via `:nth-child`, hover row highlight.
4. **JS loop menu** — a page with buttons: factorial, prime check, reverse string, Fibonacci, multiplication table; each uses a loop/function and displays output in a `<p>`.

### Q2 practice (do this twice, 30 min each)
1. **Login/Logout** exactly as section 6.2 — no notes the second time.
2. **E-commerce SPA** exactly as section 7 — at minimum: Navbar + Products (`map` + `key`) + Cart + Login + Routes. This is the official experiment, so prioritize it.
3. **Counter + todo** — add item, delete item, mark complete; uses `useState`, `.map`, `key`, conditional rendering.
4. **Student list + Router** — Home/Students/About pages, student cards with props, pass/fail badge.
5. **Login form with show/hide password + validation** — bonus version 6.5.

---

## 11. Tiny Cheat Codes

**CSS centering:**
```css
display: flex;
justify-content: center;
align-items: center;
min-height: 100vh;
```

**Responsive grid:**
```css
display: grid;
grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
gap: 20px;
```

**JS validation skeleton:**
```js
form.addEventListener("submit", (e) => {
  e.preventDefault();
  const value = input.value.trim();
  if (!value) { showError(); return; }
  // success
});
```

**React state update:**
```jsx
const [x, setX] = useState(initial);
setX(newValue);
```

**React conditional UI:**
```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```

**Fetch (if asked):**
```js
fetch("https://api.example.com/data")
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

---

*Good luck. Build the simplest working version first, then improve styling. A working basic app beats a broken beautiful one.*
