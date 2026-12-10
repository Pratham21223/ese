# Web Tech Exam — Compact Revision

**Q1:** HTML + CSS + JS · **Q2:** React
React PPT = **Experiment 4: Single Page E-Commerce Application** (components, state, events, conditional rendering, `map()` + keys, React Router). The **login/logout** page is its conditional-rendering demo.

> Strategy: get a working page first, then style. Working beats beautiful.
> Test with DevTools console open. Comment tricky logic.

---

## 1. HTML — Boilerplate + Form

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Exam Page</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header><h1>My Page</h1></header>
  <main>
    <!-- content -->
  </main>
  <footer><p>&copy; 2026</p></footer>
  <script src="script.js"></script>
</body>
</html>
```

**Semantic layout:** `<header> <nav> <main> <section> <article> <aside> <footer>`.
`<div>`/`<span>` are non-semantic. `<section>` = thematic group; `<article>` = independent content.

**Form (most likely Q1 task):**

```html
<form id="regForm" action="#" method="post">
  <label for="name">Name</label>
  <input type="text" id="name" name="name" placeholder="Your name" required>

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <label for="pass">Password</label>
  <input type="password" id="pass" name="pass" minlength="6" required>

  <label for="dob">Date of Birth</label>
  <input type="date" id="dob" name="dob">

  <p>Gender:</p>
  <input type="radio" id="male" name="gender" value="male" checked>
  <label for="male">Male</label>
  <input type="radio" id="female" name="gender" value="female">
  <label for="female">Female</label>

  <p>Skills:</p>
  <input type="checkbox" id="html" name="skills" value="html" checked>
  <label for="html">HTML</label>
  <input type="checkbox" id="css" name="skills" value="css">
  <label for="css">CSS</label>

  <label for="course">Course</label>
  <select id="course" name="course">
    <option value="">-- Select --</option>
    <option value="web">Web Tech</option>
    <option value="react">React</option>
  </select>

  <label for="address">Address</label>
  <textarea id="address" name="address" rows="3"></textarea>

  <input type="file" name="photo" accept="image/*">
  <input type="hidden" name="version" value="1">

  <button type="submit">Submit</button>
  <button type="reset">Reset</button>
</form>
```

**Other HTML5 inputs:** `number` (`min`/`max`), `range`, `color`, `search`, `tel`, `url`, `time`, `month`, `week`, `datetime-local`, `datalist` (suggestions, free typing).

**`GET` vs `POST`:** GET → data in URL, visible, for search; POST → data in request body, for passwords/files. Default is GET.

**Table:**

```html
<table border="1">
  <thead>
    <tr><th>Roll</th><th>Name</th><th>Marks</th></tr>
  </thead>
  <tbody>
    <tr><td>101</td><td>Prath</td><td>95</td></tr>
    <tr><td colspan="2">Total</td><td>95</td></tr>
  </tbody>
</table>
```

**Links/images/media:**

```html
<a href="page.html" target="_blank">Open</a>
<img src="pic.jpg" alt="Photo" width="300">
<video src="v.mp4" controls width="400"></video>
<audio src="a.mp3" controls></audio>
<iframe src="https://www.youtube.com/embed/ID" allowfullscreen></iframe>
```

---

## 2. CSS — Only What You Need

**Three ways to add CSS:** inline `style="..."`, internal `<style>`, external `<link rel="stylesheet" href="style.css">`.

```css
selector { property: value; }

* { margin: 0; padding: 0; box-sizing: border-box; }

h1 { color: #2563eb; font-size: 32px; }
.box { background: #f1f5f9; padding: 16px; border-radius: 8px; }
#main { width: 80%; margin: 0 auto; }
a:hover { color: red; }
input[type="text"] { border: 1px solid #ccc; }
```

| Selector | Example |
|---|---|
| Type | `p { }` |
| Class | `.card { }` |
| ID | `#header { }` |
| Group | `h1, h2 { }` |
| Descendant | `div p { }` |
| Child | `div > p { }` |
| Attribute | `input[type="email"] { }` |
| Pseudo-class | `a:hover { }`, `li:first-child { }` |

**Flexbox + centering:**

```css
.row { display: flex; align-items: center; justify-content: space-between; gap: 16px; }
.center {
  display: flex; justify-content: center; align-items: center;
  min-height: 100vh;
}
```

**Grid cards:**

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
```

**Responsive:**

```css
/* base = mobile */
.cards { display: grid; grid-template-columns: 1fr; gap: 16px; }

@media (min-width: 768px) {
  .cards { grid-template-columns: repeat(3, 1fr); }
}
```

**Must-know:** box model (content → padding → border → margin), `position: relative/absolute/fixed/sticky`, `display: none` vs `visibility: hidden`, `:hover`, `:focus`, `:nth-child`.

---

## 3. JavaScript — Control Flow, Loops, DOM

**Variables:** `const` (no reassign), `let` (block scope), avoid `var`.
**Equality:** always `===` / `!==` (strict). `==` coerces types.

```js
let x = 5;
x == "5"   // true
x === "5"  // false
```

**if / else + switch:**

```js
let marks = 78;
if (marks >= 90) console.log("A+");
else if (marks >= 75) console.log("A");
else if (marks >= 60) console.log("B");
else console.log("Fail");

switch (new Date().getDay()) {
  case 0: console.log("Sunday"); break;
  case 6: console.log("Saturday"); break;
  default: console.log("Weekday");
}
```

**Loops:**

```js
for (let i = 1; i <= 5; i++) console.log(i);

let i = 1;
while (i <= 5) { console.log(i); i++; }

do { console.log(i); i++; } while (i < 3);

const arr = [10, 20, 30];
for (const val of arr) console.log(val);      // values
for (const key in { a: 1, b: 2 }) console.log(key); // keys
arr.forEach((val, idx) => console.log(idx, val));
```

**DOM + events:**

```js
const btn = document.getElementById("btn");
const input = document.querySelector("#name");
const items = document.querySelectorAll(".item");

btn.addEventListener("click", (e) => {
  e.preventDefault();
  document.getElementById("out").textContent = input.value;
  input.value = "";
});
```

Useful: `.value`, `.textContent` (safe), `.innerHTML`, `.classList.add/remove/toggle`, `document.createElement()`, `.appendChild()`.

**Form validation (likely Q1 JS):**

```html
<form id="form">
  <input id="name" placeholder="Name">
  <input id="email" placeholder="Email">
  <input id="pass" type="password" placeholder="Password">
  <p id="msg"></p>
  <button type="submit">Submit</button>
</form>

<script>
const form = document.getElementById("form");

form.addEventListener("submit", (e) => {
  e.preventDefault();

  const name = document.getElementById("name").value.trim();
  const email = document.getElementById("email").value.trim();
  const pass = document.getElementById("pass").value;
  const msg = document.getElementById("msg");

  if (name.length < 3) {
    msg.textContent = "Name must be 3+ characters";
    msg.style.color = "red";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    msg.textContent = "Enter a valid email";
    msg.style.color = "red";
  } else if (pass.length < 6) {
    msg.textContent = "Password must be 6+ characters";
    msg.style.color = "red";
  } else {
    msg.textContent = "Form submitted successfully!";
    msg.style.color = "green";
    form.reset();
  }
});
</script>
```

**Programs to memorize:**

```js
// factorial
let f = 1;
for (let i = 2; i <= 5; i++) f *= i;        // 120

// prime
function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i <= Math.sqrt(n); i++)
    if (n % i === 0) return false;
  return true;
}

// reverse string
let rev = "";
for (let i = "hello".length - 1; i >= 0; i--) rev += "hello"[i];

// palindrome
const s = "madam";
const isPal = s === s.split("").reverse().join("");

// Fibonacci
let a = 0, b = 1;
for (let i = 0; i < 8; i++) {
  console.log(a);
  [a, b] = [b, a + b];
}

// sum of digits
let n = 1234, sum = 0;
while (n > 0) { sum += n % 10; n = Math.floor(n / 10); }

// multiplication table
for (let i = 1; i <= 10; i++) console.log(`7 x ${i} = ${7 * i}`);
```

**Array methods:** `map` (transform), `filter` (select), `reduce` (total), `find`, `includes`, `push/pop`, `join`, `slice/splice`.

---

## 4. React — Components, State, Router

**Setup (Vite):**

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
npm install react-router-dom
```

Flow: `index.html` → `src/main.jsx` → `src/App.jsx` → components/pages.
JSX rules: `className` (not class), `htmlFor` (not for), close every tag, one parent (or `<>...</>`), `{expression}`, `{/* comment */}`.

**Basics — props, state, events, conditional, list:**

```jsx
import { useState } from "react";

function Counter({ label }) {
  const [count, setCount] = useState(0);
  const [show, setShow] = useState(true);

  return (
    <div>
      <h2>{label}: {count}</h2>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setShow(!show)}>Toggle</button>

      {show && <p>Visible!</p>}                     {/* conditional */}
      {count > 5 ? <p>High</p> : <p>Low</p>}        {/* ternary */}

      {[1, 2, 3].map((n) => (
        <p key={n}>Item {n}</p>                     {/* key required */}
      ))}
    </div>
  );
}

export default Counter;
```

**Controlled input + submit:**

```jsx
function Login() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    if (!email.trim()) setError("Email required");
    else setError("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      {error && <p style={{ color: "red" }}>{error}</p>}
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Login / logout (rumored question):**

```jsx
import { useState } from "react";

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  function handleLogin(e) {
    e.preventDefault();
    if (email === "admin@example.com" && password === "admin123") {
      setIsLoggedIn(true);
      setError("");
      setEmail("");
      setPassword("");
    } else {
      setError("Invalid email or password");
    }
  }

  if (isLoggedIn) {
    return (
      <div style={{ textAlign: "center", marginTop: 80 }}>
        <h2>Welcome, Admin! 👋</h2>
        <button onClick={() => setIsLoggedIn(false)}>Logout</button>
      </div>
    );
  }

  return (
    <form onSubmit={handleLogin} style={{ maxWidth: 320, margin: "80px auto" }}>
      <h2>Login</h2>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="admin@example.com"
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="admin123"
      />
      {error && <p style={{ color: "red" }}>{error}</p>}
      <button type="submit">Login</button>
      <p style={{ fontSize: 12 }}>Demo: admin@example.com / admin123</p>
    </form>
  );
}

export default App;
```

**Mini e-commerce SPA (official experiment, all-in-one for revision):**

```jsx
import { useState } from "react";
import { BrowserRouter, Routes, Route, Link, useNavigate } from "react-router-dom";

const products = [
  { id: 1, name: "Headphones", price: 1999 },
  { id: 2, name: "Smart Watch", price: 2499 },
  { id: 3, name: "Speaker", price: 1499 },
];

function Navbar({ user, cartCount, onLogout }) {
  return (
    <nav style={{ display: "flex", gap: 16, padding: 16, background: "#1e293b", color: "#fff" }}>
      <Link to="/" style={{ color: "#fff" }}>Shop</Link>
      <Link to="/products" style={{ color: "#fff" }}>Products</Link>
      <Link to="/cart" style={{ color: "#fff" }}>Cart ({cartCount})</Link>
      <span style={{ marginLeft: "auto" }}>
        {user ? (
          <>
            Hi, {user.name}
            <button onClick={onLogout}>Logout</button>
          </>
        ) : (
          <Link to="/login" style={{ color: "#fff" }}>Login</Link>
        )}
      </span>
    </nav>
  );
}

function ProductCard({ product, addToCart }) {
  return (
    <div style={{ border: "1px solid #ddd", padding: 12 }}>
      <h3>{product.name}</h3>
      <p>₹{product.price}</p>
      <button onClick={() => addToCart(product)}>Add to Cart</button>
    </div>
  );
}

function Products({ addToCart }) {
  return (
    <div style={{ padding: 20 }}>
      <h2>Products</h2>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 12 }}>
        {products.map((p) => (
          <ProductCard key={p.id} product={p} addToCart={addToCart} />
        ))}
      </div>
    </div>
  );
}

function Cart({ cart }) {
  const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

  if (cart.length === 0) return <h2 style={{ padding: 20 }}>Cart is empty</h2>;

  return (
    <div style={{ padding: 20 }}>
      <h2>Cart</h2>
      {cart.map((item) => (
        <p key={item.id}>
          {item.name} × {item.qty} = ₹{item.price * item.qty}
        </p>
      ))}
      <h3>Total: ₹{total}</h3>
    </div>
  );
}

function Login({ onLogin }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const navigate = useNavigate();

  function handleSubmit(e) {
    e.preventDefault();
    if (email === "admin@example.com" && password === "admin123") {
      onLogin({ name: "Admin" });
      navigate("/");
    } else {
      setError("Invalid email or password");
    }
  }

  return (
    <form onSubmit={handleSubmit} style={{ maxWidth: 300, margin: "40px auto" }}>
      <h2>Login</h2>
      <input value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" />
      <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} placeholder="Password" />
      {error && <p style={{ color: "red" }}>{error}</p>}
      <button type="submit">Login</button>
    </form>
  );
}

export default function App() {
  const [user, setUser] = useState(null);
  const [cart, setCart] = useState([]);

  function addToCart(product) {
    setCart((prev) => {
      const found = prev.find((item) => item.id === product.id);
      return found
        ? prev.map((item) => item.id === product.id ? { ...item, qty: item.qty + 1 } : item)
        : [...prev, { ...product, qty: 1 }];
    });
  }

  const cartCount = cart.reduce((sum, item) => sum + item.qty, 0);

  return (
    <BrowserRouter>
      <Navbar user={user} cartCount={cartCount} onLogout={() => setUser(null)} />
      <Routes>
        <Route path="/" element={<h2 style={{ padding: 20 }}>Home — Welcome!</h2>} />
        <Route path="/products" element={<Products addToCart={addToCart} />} />
        <Route path="/cart" element={<Cart cart={cart} />} />
        <Route path="/login" element={<Login onLogin={setUser} />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**React Router pieces:**

| Piece | Use |
|---|---|
| `<BrowserRouter>` | Wrap app once |
| `<Routes>` / `<Route path="/x" element={<X />} />` | Define views |
| `<Link to="/x">` | SPA link (no reload) |
| `useNavigate()` | Navigate after login |
| `<Route path="*" ...>` | 404 fallback |

**Quick viva:** React = UI library; component = function returning JSX; props = read-only inputs; state = internal mutable data; `useState` = state hook; key = stable identity for list items; controlled input = `value` + `onChange`; SPA = one page, JS swaps views; virtual DOM = in-memory diff before real DOM updates.

**Common marks lost:** missing `e.preventDefault()`; no `value`/`onChange`; `class` instead of `className`; missing `key`; mutating state directly; hooks inside `if`; forgetting `export default`; using `<a href>` instead of `<Link>`.

---

## 5. Last-Minute Checklist

- [ ] HTML has `<!DOCTYPE html>`, charset, viewport, linked CSS/JS
- [ ] Form labels use `for`, every input has `name`, radio group shares `name`
- [ ] CSS: reset, flex/grid, `:hover`, one media query
- [ ] JS: `const`/`let`, `===`, `addEventListener`, `preventDefault`, empty-input check
- [ ] Loop has proper start/condition/increment
- [ ] React: components capitalized, `useState` top-level, controlled inputs
- [ ] `map()` has `key`; conditional rendering used
- [ ] Router installed and `<BrowserRouter>` wraps routes
- [ ] `npm run dev` works; console has no red errors
- [ ] Login demo credentials work; logout resets state

*Build the simplest working version first. Style only after it runs.*
