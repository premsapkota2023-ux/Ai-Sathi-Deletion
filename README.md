<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>AI Sathi — Account Deletion Request</title>
  <link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;600;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #0a0f1a;
      --surface: #111827;
      --border: #1e2d45;
      --accent: #3b82f6;
      --accent-soft: rgba(59,130,246,0.12);
      --warn: #f59e0b;
      --warn-soft: rgba(245,158,11,0.10);
      --text: #e2e8f0;
      --muted: #64748b;
      --green: #10b981;
      --green-soft: rgba(16,185,129,0.10);
    }

    body {
      font-family: 'Sora', sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 0;
      overflow-x: hidden;
    }

    /* Background grid */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(59,130,246,0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(59,130,246,0.04) 1px, transparent 1px);
      background-size: 40px 40px;
      pointer-events: none;
      z-index: 0;
    }

    .glow {
      position: fixed;
      width: 500px; height: 500px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(59,130,246,0.12) 0%, transparent 70%);
      top: -100px; left: -100px;
      pointer-events: none;
      z-index: 0;
    }

    .container {
      position: relative;
      z-index: 1;
      max-width: 720px;
      margin: 0 auto;
      padding: 60px 24px 80px;
    }

    /* Header */
    .header {
      display: flex;
      align-items: center;
      gap: 16px;
      margin-bottom: 48px;
      animation: fadeUp 0.6s ease both;
    }

    .logo {
      width: 52px; height: 52px;
      border-radius: 14px;
      background: linear-gradient(135deg, #1d4ed8, #3b82f6);
      display: flex; align-items: center; justify-content: center;
      font-size: 24px;
      box-shadow: 0 0 24px rgba(59,130,246,0.3);
      flex-shrink: 0;
    }

    .header-text h1 {
      font-size: 1.5rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: #fff;
    }

    .header-text p {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 2px;
      font-family: 'DM Mono', monospace;
    }

    /* Section card */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 28px 32px;
      margin-bottom: 20px;
      animation: fadeUp 0.6s ease both;
    }

    .card:nth-child(2) { animation-delay: 0.1s; }
    .card:nth-child(3) { animation-delay: 0.2s; }
    .card:nth-child(4) { animation-delay: 0.3s; }
    .card:nth-child(5) { animation-delay: 0.4s; }

    .card-header {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
    }

    .step-badge {
      width: 28px; height: 28px;
      border-radius: 8px;
      background: var(--accent-soft);
      border: 1px solid rgba(59,130,246,0.3);
      display: flex; align-items: center; justify-content: center;
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--accent);
      font-family: 'DM Mono', monospace;
      flex-shrink: 0;
    }

    .card-header h2 {
      font-size: 1rem;
      font-weight: 600;
      color: #fff;
    }

    .card p, .card li {
      font-size: 0.9rem;
      color: #94a3b8;
      line-height: 1.7;
    }

    .card ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 4px;
    }

    .card ul li {
      display: flex;
      align-items: flex-start;
      gap: 10px;
    }

    .card ul li::before {
      content: '→';
      color: var(--accent);
      font-family: 'DM Mono', monospace;
      font-size: 0.8rem;
      margin-top: 2px;
      flex-shrink: 0;
    }

    /* Email button */
    .email-block {
      margin-top: 16px;
      background: var(--accent-soft);
      border: 1px solid rgba(59,130,246,0.25);
      border-radius: 10px;
      padding: 14px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .email-block span {
      font-family: 'DM Mono', monospace;
      font-size: 0.85rem;
      color: var(--accent);
    }

    .email-block a {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--accent);
      color: #fff;
      text-decoration: none;
      font-size: 0.8rem;
      font-weight: 600;
      padding: 8px 16px;
      border-radius: 8px;
      transition: opacity 0.2s;
      white-space: nowrap;
    }

    .email-block a:hover { opacity: 0.85; }

    /* Data table */
    .data-table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 4px;
      font-size: 0.875rem;
    }

    .data-table th {
      text-align: left;
      padding: 8px 12px;
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--muted);
      font-family: 'DM Mono', monospace;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      border-bottom: 1px solid var(--border);
    }

    .data-table td {
      padding: 12px 12px;
      color: #94a3b8;
      border-bottom: 1px solid rgba(30,45,69,0.5);
      vertical-align: top;
    }

    .data-table tr:last-child td { border-bottom: none; }

    .tag {
      display: inline-block;
      padding: 3px 8px;
      border-radius: 6px;
      font-size: 0.75rem;
      font-family: 'DM Mono', monospace;
      font-weight: 500;
    }

    .tag-delete {
      background: rgba(239,68,68,0.1);
      color: #f87171;
      border: 1px solid rgba(239,68,68,0.2);
    }

    .tag-retain {
      background: var(--warn-soft);
      color: var(--warn);
      border: 1px solid rgba(245,158,11,0.2);
    }

    /* Warning notice */
    .notice {
      background: var(--warn-soft);
      border: 1px solid rgba(245,158,11,0.2);
      border-radius: 10px;
      padding: 14px 18px;
      display: flex;
      gap: 12px;
      align-items: flex-start;
      margin-top: 16px;
    }

    .notice-icon { font-size: 1rem; flex-shrink: 0; margin-top: 1px; }
    .notice p { color: #fbbf24; font-size: 0.85rem; line-height: 1.6; margin: 0; }

    /* Footer */
    .footer {
      margin-top: 48px;
      text-align: center;
      animation: fadeUp 0.6s ease 0.5s both;
    }

    .footer p {
      font-size: 0.8rem;
      color: var(--muted);
      font-family: 'DM Mono', monospace;
    }

    .footer .divider {
      width: 40px; height: 1px;
      background: var(--border);
      margin: 16px auto;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(16px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 540px) {
      .container { padding: 40px 16px 60px; }
      .card { padding: 22px 20px; }
      .header { flex-direction: column; align-items: flex-start; gap: 12px; }
    }
  </style>
</head>
<body>
  <div class="glow"></div>
  <div class="container">

    <!-- Header -->
    <div class="header">
      <div class="logo">🤖</div>
      <div class="header-text">
        <h1>AI Sathi</h1>
        <p>Account &amp; Data Deletion Request</p>
      </div>
    </div>

    <!-- Step 1: Overview -->
    <div class="card">
      <div class="card-header">
        <div class="step-badge">01</div>
        <h2>Your Right to Delete</h2>
      </div>
      <p>
        You may request the permanent deletion of your AI Sathi account and all associated personal data at any time. Once processed, your account will be removed and you will no longer be able to access AI Sathi using those credentials.
      </p>
    </div>

    <!-- Step 2: How to request -->
    <div class="card">
      <div class="card-header">
        <div class="step-badge">02</div>
        <h2>How to Request Deletion</h2>
      </div>
      <ul>
        <li>Send an email to our support address below with the subject line <strong style="color:#e2e8f0;">Account Deletion Request</strong></li>
        <li>Include the email address or username associated with your AI Sathi account</li>
        <li>You will receive a confirmation reply within <strong style="color:#e2e8f0;">5 business days</strong></li>
        <li>Your account and data will be permanently deleted within <strong style="color:#e2e8f0;">30 days</strong> of the confirmed request</li>
      </ul>

      <div class="email-block">
        <span>premsapkota2023@gmail.com</span>
        <a href="mailto:premsapkota2023@gmail.com?subject=Account%20Deletion%20Request%20-%20AI%20Sathi">
          ✉ Send Request
        </a>
      </div>
    </div>

    <!-- Step 3: What data is deleted -->
    <div class="card">
      <div class="card-header">
        <div class="step-badge">03</div>
        <h2>Data Deleted &amp; Retained</h2>
      </div>
      <table class="data-table">
        <thead>
          <tr>
            <th>Data Type</th>
            <th>Action</th>
            <th>Retention Period</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Email address</td>
            <td><span class="tag tag-delete">Permanently Deleted</span></td>
            <td>Within 30 days</td>
          </tr>
          <tr>
            <td>Username / User ID</td>
            <td><span class="tag tag-delete">Permanently Deleted</span></td>
            <td>Within 30 days</td>
          </tr>
          <tr>
            <td>Password (hashed)</td>
            <td><span class="tag tag-delete">Permanently Deleted</span></td>
            <td>Within 30 days</td>
          </tr>
          <tr>
            <td>Authentication tokens</td>
            <td><span class="tag tag-delete">Permanently Deleted</span></td>
            <td>Immediately on request</td>
          </tr>
        </tbody>
      </table>

      <div class="notice">
        <span class="notice-icon">⚠️</span>
        <p>AI Sathi only stores login information. No chat history, voice recordings, images, or calendar data are stored on our servers.</p>
      </div>
    </div>

    <!-- Step 4: Timeline -->
    <div class="card">
      <div class="card-header">
        <div class="step-badge">04</div>
        <h2>Deletion Timeline</h2>
      </div>
      <ul>
        <li>Acknowledgement email sent within <strong style="color:#e2e8f0;">5 business days</strong></li>
        <li>All account data permanently deleted within <strong style="color:#e2e8f0;">30 days</strong> of request confirmation</li>
        <li>Deletion is <strong style="color:#e2e8f0;">irreversible</strong> — your account cannot be recovered after this process</li>
      </ul>
    </div>

    <!-- Footer -->
    <div class="footer">
      <div class="divider"></div>
      <p>Developed by Prem Sapkota &nbsp;·&nbsp; AI Sathi &nbsp;·&nbsp; premsapkota2023@gmail.com</p>
      <p style="margin-top:6px;">This page is provided in compliance with Google Play data deletion requirements.</p>
    </div>

  </div>
</body>
</html>
