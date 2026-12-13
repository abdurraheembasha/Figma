# Ex09 Event Registration Web Application
## Date: 13-12-2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:
Validate the HTML and CSS code.

### Step 6:
Publish the website in the given URL.

## DESIGN TOOL:
Figma — [Event Registration Web Application](https://www.figma.com/design/pqSCSamT7opPOqeu1HmxJI)

## CODE:

### `index.html` (Event Landing Page)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DevSummit 2026 — Event Registration</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="navbar">
    <a class="brand" href="index.html">
      <svg width="32" height="32" viewBox="0 0 32 32" fill="none" aria-hidden="true">
        <rect width="32" height="32" rx="8" fill="#4F46E5"></rect>
        <path d="M10 16L14.5 20.5L22 11.5" stroke="#FFFFFF" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"></path>
      </svg>
      <span class="brand-title">DevSummit 2026</span>
    </a>
    <nav class="nav-links" aria-label="Primary Navigation">
      <a class="active" href="index.html">Overview</a>
      <a href="#highlights">Speakers</a>
      <a href="#tiers">Schedule</a>
      <a class="btn btn-primary" href="register.html">Register</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-content">
        <span class="badge">OCT 15–17, 2026 · SAN FRANCISCO</span>
        <h1>Build the Future of Intelligent Web Apps</h1>
        <p>Join 1,200+ engineers, designers, and AI builders for three days of hands-on workshops, live architecture sessions, and product launches.</p>
        <div class="cta-row">
          <a class="btn btn-primary" href="register.html">Register Now →</a>
          <a class="btn btn-neutral" href="#tiers">View Schedule</a>
        </div>
      </div>
      <img class="hero-banner" src="assets/hero-banner.png" alt="DevSummit 2026 conference auditorium stage">
    </section>

    <section id="highlights" class="stats-strip" aria-label="Event Highlights">
      <div class="stat-card">
        <h3>40+ Speakers</h3>
        <p>Industry leaders &amp; creators</p>
      </div>
      <div class="stat-card">
        <h3>1,200+ Attendees</h3>
        <p>Global engineering community</p>
      </div>
      <div class="stat-card">
        <h3>18 Workshops</h3>
        <p>Hands-on AI &amp; UI tracks</p>
      </div>
    </section>

    <section id="tiers" class="tiers-section">
      <h2>Choose Your Pass</h2>
      <div class="tiers-grid">
        <article class="ticket-card">
          <span class="tier-label">COMMUNITY PASS</span>
          <div class="tier-price">Free</div>
          <p class="tier-desc">Access to keynote livestream, community Discord, and expo hall.</p>
          <a class="btn btn-primary btn-full" href="register.html">Get Free Pass</a>
        </article>
        <article class="ticket-card">
          <span class="tier-label">PRO PASS</span>
          <div class="tier-price">$149</div>
          <p class="tier-desc">Full 3-day in-person access, hands-on workshops, and networking dinner.</p>
          <a class="btn btn-primary btn-full" href="register.html">Register Pro Pass</a>
        </article>
        <article class="ticket-card">
          <span class="tier-label">TEAM PASS (4x)</span>
          <div class="tier-price">$399</div>
          <p class="tier-desc">Four full-access passes with reserved workshop seating and VIP lounge.</p>
          <a class="btn btn-primary btn-full" href="register.html">Register Team</a>
        </article>
      </div>
    </section>
  </main>
</body>
</html>
```

### `register.html` (Event Registration Form)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Register — DevSummit 2026</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="navbar">
    <a class="brand" href="index.html">
      <svg width="32" height="32" viewBox="0 0 32 32" fill="none" aria-hidden="true">
        <rect width="32" height="32" rx="8" fill="#4F46E5"></rect>
        <path d="M10 16L14.5 20.5L22 11.5" stroke="#FFFFFF" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"></path>
      </svg>
      <span class="brand-title">DevSummit 2026</span>
    </a>
    <nav class="nav-links" aria-label="Primary Navigation">
      <a class="active" href="index.html">Overview</a>
      <a href="index.html#highlights">Speakers</a>
      <a href="index.html#tiers">Schedule</a>
      <a class="btn btn-primary" href="register.html">Register</a>
    </nav>
  </header>

  <main class="reg-container">
    <form class="form-card" action="confirmation.html" method="get">
      <h1>Event Registration</h1>
      <p class="form-subtitle">Complete your attendee details to reserve your seat at DevSummit 2026.</p>

      <div class="field-group">
        <label for="full-name">Full Name</label>
        <input id="full-name" name="name" type="text" value="Abdur Raheem" required>
      </div>

      <div class="field-group">
        <label for="email">Email Address</label>
        <input id="email" name="email" type="email" value="abdurraheem@example.com" required>
      </div>

      <div class="field-group">
        <label for="org">Organization / University</label>
        <input id="org" name="organization" type="text" placeholder="Enter your company or college">
      </div>

      <div class="field-group">
        <label for="phone">Phone Number</label>
        <input id="phone" name="phone" type="tel" placeholder="+1 (555) 234-5678">
      </div>

      <div class="field-group">
        <label for="tier">Ticket Tier</label>
        <select id="tier" name="tier">
          <option value="pro" selected>Pro Pass — $149.00</option>
          <option value="community">Community Pass — Free</option>
          <option value="team">Team Pass (4x) — $399.00</option>
        </select>
      </div>

      <div class="field-group">
        <label for="track">Primary Workshop Track</label>
        <select id="track" name="track">
          <option value="ai-web" selected>AI &amp; Full-Stack Web Engineering</option>
          <option value="design-systems">Design Systems &amp; Figma</option>
          <option value="cloud">Cloud &amp; Edge Infrastructure</option>
        </select>
      </div>

      <label class="checkbox-row">
        <input type="checkbox" checked required>
        <span>I agree to the DevSummit Code of Conduct and Privacy Policy</span>
      </label>

      <div class="form-actions">
        <button class="btn btn-primary" type="submit">Complete Registration</button>
        <a class="btn btn-subtle" href="index.html">← Back to Event</a>
      </div>
    </form>

    <aside class="summary-card" aria-label="Order Summary">
      <h2>Order Summary</h2>
      <p class="summary-meta">DevSummit 2026 · Oct 15–17, 2026<br>Moscone West, San Francisco</p>
      <div class="divider"></div>
      <div class="summary-row">
        <span>1 × Pro Pass</span>
        <strong>$149.00</strong>
      </div>
      <div class="summary-row">
        <span>Platform Fee</span>
        <span>$0.00</span>
      </div>
      <div class="summary-total">
        <span>Total Due</span>
        <span class="amount">$149.00</span>
      </div>
    </aside>
  </main>
</body>
</html>
```

### `confirmation.html` (Registration Confirmation)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Registration Confirmed — DevSummit 2026</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="navbar">
    <a class="brand" href="index.html">
      <svg width="32" height="32" viewBox="0 0 32 32" fill="none" aria-hidden="true">
        <rect width="32" height="32" rx="8" fill="#4F46E5"></rect>
        <path d="M10 16L14.5 20.5L22 11.5" stroke="#FFFFFF" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"></path>
      </svg>
      <span class="brand-title">DevSummit 2026</span>
    </a>
    <nav class="nav-links" aria-label="Primary Navigation">
      <a class="active" href="index.html">Overview</a>
      <a href="index.html#highlights">Speakers</a>
      <a href="index.html#tiers">Schedule</a>
      <a class="btn btn-primary" href="register.html">Register</a>
    </nav>
  </header>

  <main class="conf-wrapper">
    <section class="conf-card">
      <svg width="64" height="64" viewBox="0 0 64 64" fill="none" aria-hidden="true">
        <circle cx="32" cy="32" r="32" fill="#DCFCE7"></circle>
        <path d="M21 32.5L28.5 40L43 24" stroke="#16A34A" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"></path>
      </svg>
      <h1>You're Registered!</h1>
      <p class="conf-sub">Confirmation #DS26-8492 · Sent to abdurraheem@example.com</p>

      <div class="ticket-details-box">
        <p><strong>Event: DevSummit 2026 (Oct 15–17, 2026)</strong></p>
        <p>Pass: Pro Pass ($149.00) · AI &amp; Full-Stack Web Track</p>
        <p>Venue: Moscone West, San Francisco, CA</p>
      </div>

      <div class="form-actions">
        <a class="btn btn-primary" href="confirmation.html">Download E-Ticket</a>
        <a class="btn btn-neutral" href="index.html">Back to Home</a>
      </div>
    </section>
  </main>
</body>
</html>
```

### `styles.css`
```css
:root {
  --bg-default: #ffffff;
  --bg-page: #fafbfd;
  --bg-neutral-tertiary: #f4f4f8;
  --bg-brand: #1e1e1e;
  --bg-brand-accent: #4f46e5;
  --bg-brand-tertiary: #eef0ff;
  --text-default: #1e1e1e;
  --text-secondary: #525866;
  --border-default: #e0e5f0;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 20px;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background-color: var(--bg-default);
  color: var(--text-default);
  line-height: 1.5;
}

h1, h2, h3, .brand-title {
  font-family: "Plus Jakarta Sans", "Inter", sans-serif;
}

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 64px;
  background: var(--bg-default);
  border-bottom: 1px solid #e5e8f0;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: var(--text-default);
}

.brand-title {
  font-size: 18px;
  font-weight: 700;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 32px;
}

.nav-links a {
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
}

.nav-links a.active {
  color: var(--text-default);
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 18px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  cursor: pointer;
  border: 1px solid transparent;
}

.btn-primary {
  background: var(--bg-brand);
  color: #ffffff;
}

.btn-neutral {
  background: #e3e3e3;
  color: var(--text-default);
  border-color: #c7c7c7;
}

.btn-subtle {
  background: transparent;
  color: var(--text-default);
}

.btn-full {
  width: 100%;
}

.hero {
  display: flex;
  align-items: center;
  gap: 48px;
  padding: 64px;
  max-width: 1440px;
  margin: 0 auto;
}

.hero-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 20px;
}

.badge {
  display: inline-block;
  padding: 6px 12px;
  border-radius: 999px;
  background: var(--bg-brand-tertiary);
  color: var(--bg-brand-accent);
  font-size: 12px;
  font-weight: 600;
}

.hero h1 {
  font-size: 44px;
  line-height: 1.2;
  font-weight: 700;
}

.hero p {
  font-size: 16px;
  color: var(--text-secondary);
  max-width: 560px;
}

.cta-row {
  display: flex;
  gap: 16px;
}

.hero-banner {
  width: 620px;
  height: 360px;
  object-fit: cover;
  border-radius: var(--radius-xl);
}

.stats-strip {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  padding: 24px 64px;
  max-width: 1440px;
  margin: 0 auto;
}

.stat-card {
  background: var(--bg-neutral-tertiary);
  padding: 20px 24px;
  border-radius: var(--radius-md);
}

.stat-card h3 {
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 4px;
}

.stat-card p {
  font-size: 14px;
  color: var(--text-secondary);
}

.tiers-section {
  padding: 40px 64px 56px;
  max-width: 1440px;
  margin: 0 auto;
}

.tiers-section h2 {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 24px;
}

.tiers-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.ticket-card {
  background: var(--bg-default);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-lg);
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.tier-label {
  font-size: 12px;
  font-weight: 700;
  color: var(--bg-brand-accent);
}

.tier-price {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 32px;
  font-weight: 700;
}

.tier-desc {
  font-size: 14px;
  color: var(--text-secondary);
  flex: 1;
}

.reg-container {
  display: flex;
  align-items: flex-start;
  gap: 40px;
  padding: 48px 120px 64px;
  max-width: 1440px;
  margin: 0 auto;
}

.form-card {
  flex: 1;
  background: var(--bg-default);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-lg);
  padding: 36px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-card h1 {
  font-size: 28px;
  font-weight: 700;
}

.form-subtitle {
  font-size: 14px;
  color: var(--text-secondary);
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.field-group label {
  font-size: 14px;
  font-weight: 500;
}

.field-group input,
.field-group select {
  padding: 12px 14px;
  border: 1px solid #d9d9d9;
  border-radius: 8px;
  font-size: 14px;
  font-family: inherit;
  background: #ffffff;
}

.checkbox-row {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
}

.form-actions {
  display: flex;
  gap: 16px;
  margin-top: 4px;
}

.summary-card {
  width: 400px;
  background: var(--bg-neutral-tertiary);
  border-radius: var(--radius-lg);
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.summary-card h2 {
  font-size: 20px;
  font-weight: 700;
}

.summary-meta {
  font-size: 14px;
  color: var(--text-secondary);
}

.divider {
  height: 1px;
  background: #d9dce6;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
}

.summary-total {
  display: flex;
  justify-content: space-between;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 16px;
  font-weight: 700;
}

.summary-total .amount {
  font-size: 18px;
  color: var(--bg-brand-accent);
}

.conf-wrapper {
  display: flex;
  justify-content: center;
  padding: 80px 64px 100px;
}

.conf-card {
  width: 620px;
  background: var(--bg-default);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-xl);
  padding: 48px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  text-align: center;
}

.conf-card h1 {
  font-size: 32px;
  font-weight: 700;
}

.conf-sub {
  font-size: 14px;
  color: var(--text-secondary);
}

.ticket-details-box {
  width: 100%;
  background: var(--bg-neutral-tertiary);
  border-radius: var(--radius-md);
  padding: 20px 24px;
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 14px;
  color: var(--text-secondary);
}

.ticket-details-box strong {
  color: var(--text-default);
}
```

## OUTPUT:

### 1. Event Landing Page (`01 - Event Landing Page`)
![Event Landing Page](screenshots/screen1-landing.png)

### 2. Event Registration Form (`02 - Event Registration Form`)
![Event Registration Form](screenshots/screen2-registration.png)

### 3. Registration Confirmation (`03 - Registration Confirmation`)
![Registration Confirmation](screenshots/screen3-confirmation.png)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
