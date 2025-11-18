# SPA
Develop a Single Page Application(SPA) Using React Router
Reg No: 2122232220022

## program:
## index.jsx
```
import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './index.css'

const root = createRoot(document.getElementById('root'))
root.render(<App />)

```
## App.jsx
```
import React from 'react'
import {
  BrowserRouter as Router,
  Routes,
  Route,
  Link,
  Navigate,
  useLocation,
  useNavigate,
  Outlet
} from 'react-router-dom'

// Simple demo auth using localStorage
const AUTH_KEY = 'demo_auth_true'
const Auth = {
  signin(cb) {
    localStorage.setItem(AUTH_KEY, '1')
    setTimeout(cb, 100) // simulate async
  },
  signout(cb) {
    localStorage.removeItem(AUTH_KEY)
    setTimeout(cb, 100)
  },
  isAuthenticated() {
    return localStorage.getItem(AUTH_KEY) === '1'
  }
}

// Protects nested dashboard routes
function ProtectedRoute({ children }) {
  const location = useLocation()
  if (!Auth.isAuthenticated()) {
    // Redirect to login and keep the attempted location
    return <Navigate to="/login" replace state={{ from: location }} />
  }
  return children
}

export default function App() {
  return (
    <Router>
      <div className="app-shell">
        <header className="nav">
          <Link to="/">Home</Link>
          <Link to="/dashboard">Dashboard</Link>
          <Link to="/login">Login</Link>
        </header>

        <main className="card">
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/login" element={<Login />} />

            <Route path="/dashboard" element={
              <ProtectedRoute>
                <DashboardLayout />
              </ProtectedRoute>
            }>
              <Route index element={<Navigate to="profile" replace />} />
              <Route path="profile" element={<Profile />} />
              <Route path="settings" element={<Settings />} />
              <Route path="notifications" element={<Notifications />} />
            </Route>

            <Route path="*" element={<NoMatch />} />
          </Routes>
        </main>
      </div>
    </Router>
  )
}

/* --- Pages & components --- */

function Home() {
  return (
    <section>
      <h1 className="title">Home Page</h1>
      <p><Link to="/login" className="link">Go to Login</Link></p>
    </section>
  )
}

function Login() {
  const navigate = useNavigate()
  const location = useLocation()
  const from = location.state?.from?.pathname || '/dashboard'

  function handleLogin() {
    Auth.signin(() => {
      navigate(from, { replace: true })
    })
  }

  return (
    <section>
      <h1 className="title">Login Page</h1>
      <button onClick={handleLogin} className="btn">Login</button>
    </section>
  )
}

function DashboardLayout() {
  const navigate = useNavigate()

  function handleSignout() {
    Auth.signout(() => navigate('/', { replace: true }))
  }

  return (
    <section>
      <h1 className="title">Dashboard</h1>

      <nav className="subnav">
        <Link to="profile" className="link">Profile</Link>
        <span className="sep">|</span>
        <Link to="settings" className="link">Settings</Link>
        <span className="sep">|</span>
        <Link to="notifications" className="link">Notifications</Link>
      </nav>

      <div style={{ marginTop: 12 }}>
        <button onClick={handleSignout} className="btn btn-ghost">Sign out</button>
      </div>

      <div className="outlet">
        <Outlet />
      </div>
    </section>
  )
}

function Profile() {
  return (
    <div style={{ marginTop: 18 }}>
      <h2 className="section-title">Profile</h2>
      <p>This is your profile page.</p>
    </div>
  )
}

function Settings() {
  return (
    <div style={{ marginTop: 18 }}>
      <h2 className="section-title">Settings</h2>
      <p>Adjust your preferences here.</p>
    </div>
  )
}

function Notifications() {
  return (
    <div style={{ marginTop: 18 }}>
      <h2 className="section-title">Notifications</h2>
      <p>Recent notifications appear here.</p>
    </div>
  )
}

function NoMatch() {
  return (
    <div>
      <h1 className="title">404 — Not Found</h1>
      <p>The page you're looking for doesn't exist.</p>
    </div>
  )
}

```
## index.css
```
/* page background matches the pale yellow from your last image */
:root {
  --bg: #fbf7c6; /* pale yellow */
  --card: #ffffff;
  --link: #1e60d8;
  --muted: #6b7280;
}

html,body,#root { height: 100%; }
body {
  margin: 0;
  font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
  background: var(--bg);
  color: #111827;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app-shell { padding: 24px; min-height: 100vh; box-sizing: border-box; }

/* top nav */
.nav {
  display: flex;
  gap: 16px;
  margin-bottom: 18px;
}
.nav a { color: var(--link); text-decoration: none; font-weight: 600; }

/* main white card where pages render */
.card {
  max-width: 780px;
  background: var(--card);
  border-radius: 12px;
  padding: 28px;
  box-shadow: 0 8px 28px rgba(16,24,40,0.06);
}

/* headings and small utilities */
.title { font-size: 40px; margin: 6px 0 12px; }
.section-title { font-size: 28px; margin: 6px 0 8px; }
.link { color: var(--link); text-decoration: none; font-size: 18px; }
.subnav { margin-top: 6px; font-size: 18px; }
.sep { margin: 0 8px; color: var(--muted); }

/* buttons */
.btn {
  background: #fff;
  border: 1px solid #e5e7eb;
  padding: 8px 14px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}
.btn-ghost {
  background: transparent;
  border: 1px solid transparent;
  color: var(--muted);
}

/* small layout for nested route area */
.outlet { margin-top: 20px; }

```

 ## Output:
![WhatsApp Image 2025-11-18 at 11 26 58 AM](https://github.com/user-attachments/assets/66bdb24b-e7ec-4ce4-8eda-29891f045af8)


