# ⚡ 10-Minute Exam Sheet

**Read only this.** Two questions: Q1 = HTML/CSS/JS, Q2 = React.
Most likely Q1: *"Make a form/page and validate it with JS."*
Most likely Q2: *"Login/logout"* or *"mini e-commerce SPA with React Router."*

---

## Q1 — Copy this pattern (form + CSS + JS validation)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Registration</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: Arial, sans-serif; background: #f1f5f9;
      min-height: 100vh; display: flex;
      justify-content: center; align-items: center;
    }
    form {
      background: white; padding: 28px; border-radius: 12px;
      width: 340px; box-shadow: 0 4px 16px #0002;
    }
    h2 { text-align: center; margin-bottom: 16px; }
    label { display: block; margin-top: 12px; font-weight: bold; font-size: 14px; }
    input, select {
      width: 100%; padding: 10px; margin-top: 4px;
      border: 1px solid #cbd5e1; border-radius: 6px;
    }
    button {
      width: 100%; margin-top: 18px; padding: 11px; border: none;
      background: #2563eb; color: white; border-radius: 6px;
      font-size: 15px; cursor: pointer;
    }
    button:hover { background: #1d4ed8; }
    #msg { margin-top: 12px; font-size: 14px; text-align: center; }
    @media (max-width: 400px) { form { width: 90%; } }
  </style>
</head>
<body>
  <form id="form">
    <h2>Register</h2>

    <label for="name">Name</label>
    <input type="text" id="name" placeholder="Your name">

    <label for="email">Email</label>
    <input type="email" id="email" placeholder="a@b.com">

    <label for="pass">Password</label>
    <input type="password" id="pass" placeholder="Min 6 characters">

    <label for="course">Course</label>
    <select id="course">
      <option value="">-- Select --</option>
      <option>Web Tech</option>
      <option>React</option>
    </select>

    <p id="msg"></p>
    <button type="submit">Submit</button>
  </form>

  <script>
    const form = document.getElementById("form");
    const msg = document.getElementById("msg");

    form.addEventListener("submit", function (e) {
      e.preventDefault();

      const name = document.getElementById("name").value.trim();
      const email = document.getElementById("email").value.trim();
      const pass = document.getElementById("pass").value;
      const course = document.getElementById("course").value;

      if (name.length < 3) {
        msg.textContent = "Name must be 3+ characters";
        msg.style.color = "red";
      } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        msg.textContent = "Enter a valid email";
        msg.style.color = "red";
      } else if (pass.length < 6) {
        msg.textContent = "Password must be 6+ characters";
        msg.style.color = "red";
      } else if (!course) {
        msg.textContent = "Please select a course";
        msg.style.color = "red";
      } else {
        msg.textContent = "Registration successful!";
        msg.style.color = "green";
        form.reset();
      }
    });
  </script>
</body>
</html>
```

**If they ask for a table/lists/semantic page:** use `<header> <nav> <main> <section> <article> <footer>`, `<table>` with `thead/tbody/th/td`, `<ul>/<ol>`, and CSS flex/grid + `:hover`.

**JS loop programs (one-liners if asked):**

```js
// factorial of 5
let f = 1; for (let i = 2; i <= 5; i++) f *= i;

// reverse a string
let r = ""; for (let i = s.length - 1; i >= 0; i--) r += s[i];

// prime check
let prime = n > 1; for (let i = 2; i <= Math.sqrt(n); i++) if (n % i === 0) prime = false;

// sum of digits
let sum = 0; while (n > 0) { sum += n % 10; n = Math.floor(n / 10); }

// Fibonacci first 8
let a = 0, b = 1; for (let i = 0; i < 8; i++) { console.log(a); [a, b] = [b, a + b]; }
```

---

## Q2 — Login / Logout (most likely)

`src/App.jsx`:

```jsx
import { useState } from "react";

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  function handleLogin(e) {
    e.preventDefault();                        // stop page reload
    if (email === "admin@example.com" && password === "admin123") {
      setIsLoggedIn(true);
      setError("");
      setEmail("");
      setPassword("");
    } else {
      setError("Invalid email or password");
    }
  }

  if (isLoggedIn) {                            // conditional rendering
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

---

## Q2 — If they ask for the e-commerce SPA

Run once: `npm install react-router-dom`

`src/App.jsx` (compact, covers everything):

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
            Hi, {user.name} <button onClick={onLogout}>Logout</button>
          </>
        ) : (
          <Link to="/login" style={{ color: "#fff" }}>Login</Link>
        )}
      </span>
    </nav>
  );
}

function Products({ addToCart }) {
  return (
    <div style={{ padding: 20 }}>
      <h2>Products</h2>
      {products.map((p) => (
        <div key={p.id} style={{ border: "1px solid #ddd", padding: 12, margin: 8 }}>
          <h3>{p.name}</h3>
          <p>₹{p.price}</p>
          <button onClick={() => addToCart(p)}>Add to Cart</button>
        </div>
      ))}
    </div>
  );
}

function Cart({ cart }) {
  const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
  if (cart.length === 0) return <h2 style={{ padding: 20 }}>Cart is empty</h2>;

  return (
    <div style={{ padding: 20 }}>
      <h2>Cart</h2>
      {cart.map((i) => (
        <p key={i.id}>{i.name} × {i.qty} = ₹{i.price * i.qty}</p>
      ))}
      <h3>Total: ₹{total}</h3>
    </div>
  );
}

function Login({ onLogin }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const navigate = useNavigate();

  function handleSubmit(e) {
    e.preventDefault();
    if (email === "admin@example.com" && password === "admin123") {
      onLogin({ name: "Admin" });
      navigate("/");
    }
  }

  return (
    <form onSubmit={handleSubmit} style={{ maxWidth: 300, margin: "40px auto" }}>
      <h2>Login</h2>
      <input value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" />
      <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} placeholder="Password" />
      <button type="submit">Login</button>
    </form>
  );
}

export default function App() {
  const [user, setUser] = useState(null);
  const [cart, setCart] = useState([]);

  function addToCart(product) {
    setCart((prev) => {
      const found = prev.find((i) => i.id === product.id);
      return found
        ? prev.map((i) => i.id === product.id ? { ...i, qty: i.qty + 1 } : i)
        : [...prev, { ...product, qty: 1 }];
    });
  }

  const cartCount = cart.reduce((s, i) => s + i.qty, 0);

  return (
    <BrowserRouter>
      <Navbar user={user} cartCount={cartCount} onLogout={() => setUser(null)} />
      <Routes>
        <Route path="/" element={<h2 style={{ padding: 20 }}>Home</h2>} />
        <Route path="/products" element={<Products addToCart={addToCart} />} />
        <Route path="/cart" element={<Cart cart={cart} />} />
        <Route path="/login" element={<Login onLogin={setUser} />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## React rules in 8 lines

- Components: **Capital letter**, return JSX, `export default`.
- `useState` only at top level of component.
- Inputs: `value={state}` + `onChange={(e) => setState(e.target.value)}`.
- Form: `onSubmit={handleSubmit}` + `e.preventDefault()`.
- JSX: `className`, `htmlFor`, close all tags, `{expression}`.
- Lists: `items.map(item => <p key={item.id}>{item.name}</p>)`.
- Conditional: `{isLoggedIn ? <Dashboard /> : <Login />}` or `{error && <p>{error}</p>}`.
- Router: `<BrowserRouter><Routes><Route path="/" element={<Home />} /></Routes></BrowserRouter>`; use `<Link to="/x">`, not `<a href>`.

## Before you submit

- [ ] Both pages run; console has no red errors.
- [ ] Form submits without reload and shows validation message.
- [ ] React login → welcome screen; logout → login form.
- [ ] `map()` has `key`; Router links change pages without reload.
- [ ] Code has a few comments.

*Working basic app > broken beautiful app. Good luck.*
