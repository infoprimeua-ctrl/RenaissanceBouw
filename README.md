<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RenaissanceBouw – Construction & Renovation Utrecht</title>
  <meta name="description" content="Professional construction, renovation and employment services in Utrecht and surrounding area (30km radius)." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600&family=DM+Serif+Display:ital@0;1&display=swap" rel="stylesheet">
  <style>
    :root {
      --orange: #E85D04;
      --orange-light: #F48C06;
      --dark: #0D0D0D;
      --dark2: #141414;
      --dark3: #1A1A1A;
      --grey: #888;
      --light: #F5F2EE;
      --white: #FFFFFF;
      --border: rgba(255,255,255,0.07);
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Inter', sans-serif;
      background: var(--dark);
      color: var(--white);
      overflow-x: hidden;
    }

    /* ─── LANGUAGE SWITCHER ─── */
    #lang-toggle {
      position: fixed;
      top: 20px; right: 24px;
      z-index: 1000;
      display: flex;
      gap: 0;
      border: 1px solid var(--border);
      border-radius: 4px;
      overflow: hidden;
      backdrop-filter: blur(10px);
    }
    .lang-btn {
      padding: 6px 14px;
      background: rgba(255,255,255,0.06);
      color: var(--grey);
      font-size: 11px;
      font-weight: 600;
      letter-spacing: .08em;
      cursor: pointer;
      border: none;
      transition: all .2s;
    }
    .lang-btn.active {
      background: var(--orange);
      color: #fff;
    }
    .lang-btn:hover:not(.active) { background: rgba(255,255,255,0.12); color: #fff; }

    /* ─── NAVBAR ─── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 900;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 48px;
      height: 72px;
      background: rgba(13,13,13,0.85);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--border);
      transition: background .3s;
    }
    .nav-logo {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 28px;
      letter-spacing: .06em;
      color: var(--white);
      text-decoration: none;
    }
    .nav-logo span { color: var(--orange); }
    .nav-links {
      display: flex;
      gap: 36px;
      list-style: none;
    }
    .nav-links a {
      color: var(--grey);
      text-decoration: none;
      font-size: 13px;
      font-weight: 500;
      letter-spacing: .06em;
      text-transform: uppercase;
      transition: color .2s;
    }
    .nav-links a:hover { color: var(--white); }
    .nav-cta {
      background: var(--orange);
      color: #fff !important;
      padding: 9px 22px;
      border-radius: 3px;
      font-size: 12px !important;
      font-weight: 600 !important;
      letter-spacing: .1em !important;
      text-transform: uppercase !important;
      transition: background .2s, transform .15s !important;
    }
    .nav-cta:hover { background: var(--orange-light) !important; transform: translateY(-1px); }

    /* ─── HERO ─── */
    #hero {
      position: relative;
      height: 100vh;
      min-height: 680px;
      display: flex;
      align-items: center;
      overflow: hidden;
    }

    /* Animated construction blueprint background */
    .hero-bg {
      position: absolute;
      inset: 0;
      background: var(--dark2);
      overflow: hidden;
    }
    .hero-bg::before {
      content: '';
      position: absolute;
      inset: 0;
      background:
        radial-gradient(ellipse 60% 50% at 70% 50%, rgba(232,93,4,0.18) 0%, transparent 65%),
        radial-gradient(ellipse 40% 60% at 20% 80%, rgba(244,140,6,0.08) 0%, transparent 60%);
    }

    /* SVG blueprint grid */
    .blueprint-grid {
      position: absolute;
      inset: 0;
      opacity: 0.06;
      background-image:
        linear-gradient(rgba(255,255,255,.5) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,.5) 1px, transparent 1px);
      background-size: 60px 60px;
      animation: gridShift 20s linear infinite;
    }
    @keyframes gridShift {
      from { background-position: 0 0; }
      to { background-position: 60px 60px; }
    }

    /* Animated construction silhouette SVG lines */
    .construction-lines {
      position: absolute;
      right: 0;
      top: 0;
      width: 55%;
      height: 100%;
      opacity: 0.15;
    }

    .crane-arm {
      animation: swingCrane 6s ease-in-out infinite;
      transform-origin: 380px 80px;
    }
    @keyframes swingCrane {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(4deg); }
    }

    .rope-load {
      animation: swingLoad 6s ease-in-out infinite;
      transform-origin: 420px 200px;
    }
    @keyframes swingLoad {
      0%, 100% { transform: translateX(0); }
      50% { transform: translateX(12px); }
    }

    /* Floating particles */
    .particles {
      position: absolute;
      inset: 0;
      pointer-events: none;
    }
    .particle {
      position: absolute;
      width: 3px;
      height: 3px;
      background: var(--orange);
      border-radius: 50%;
      opacity: 0;
      animation: floatUp var(--dur) ease-in infinite;
      animation-delay: var(--delay);
      left: var(--x);
      bottom: -10px;
    }
    @keyframes floatUp {
      0% { opacity: 0; transform: translateY(0) scale(1); }
      20% { opacity: .6; }
      80% { opacity: .3; }
      100% { opacity: 0; transform: translateY(-80vh) scale(0.3); }
    }

    .hero-content {
      position: relative;
      z-index: 2;
      padding: 0 48px;
      max-width: 680px;
    }
    .hero-eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: .18em;
      text-transform: uppercase;
      color: var(--orange);
      margin-bottom: 24px;
      opacity: 0;
      animation: fadeUp .7s .3s forwards;
    }
    .hero-eyebrow::before {
      content: '';
      width: 32px;
      height: 2px;
      background: var(--orange);
    }
    .hero-h1 {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(64px, 10vw, 120px);
      line-height: .92;
      letter-spacing: .02em;
      color: var(--white);
      opacity: 0;
      animation: fadeUp .8s .5s forwards;
    }
    .hero-h1 em {
      font-style: normal;
      color: var(--orange);
      display: block;
    }
    .hero-sub {
      margin-top: 28px;
      font-size: 16px;
      font-weight: 300;
      line-height: 1.7;
      color: rgba(255,255,255,.6);
      max-width: 440px;
      opacity: 0;
      animation: fadeUp .8s .7s forwards;
    }
    .hero-actions {
      margin-top: 40px;
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
      opacity: 0;
      animation: fadeUp .8s .9s forwards;
    }
    .btn-primary {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 15px 32px;
      background: var(--orange);
      color: #fff;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: .1em;
      text-transform: uppercase;
      text-decoration: none;
      border-radius: 3px;
      transition: background .2s, transform .15s;
    }
    .btn-primary:hover { background: var(--orange-light); transform: translateY(-2px); }
    .btn-outline {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 15px 32px;
      border: 1px solid rgba(255,255,255,.2);
      color: rgba(255,255,255,.8);
      font-size: 13px;
      font-weight: 500;
      letter-spacing: .1em;
      text-transform: uppercase;
      text-decoration: none;
      border-radius: 3px;
      transition: border-color .2s, color .2s, transform .15s;
    }
    .btn-outline:hover { border-color: var(--orange); color: #fff; transform: translateY(-2px); }

    /* Hero scroll indicator */
    .scroll-indicator {
      position: absolute;
      bottom: 36px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      z-index: 2;
      opacity: 0;
      animation: fadeUp .6s 1.2s forwards;
    }
    .scroll-indicator span {
      font-size: 10px;
      letter-spacing: .18em;
      text-transform: uppercase;
      color: var(--grey);
    }
    .scroll-line {
      width: 1px;
      height: 40px;
      background: linear-gradient(var(--orange), transparent);
      animation: scrollPulse 1.8s ease-in-out infinite;
    }
    @keyframes scrollPulse {
      0% { transform: scaleY(0); transform-origin: top; opacity: 0; }
      50% { transform: scaleY(1); transform-origin: top; opacity: 1; }
      100% { transform: scaleY(1); transform-origin: bottom; opacity: 0; }
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(28px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Hero stats bar */
    .hero-stats {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 2;
      display: flex;
      border-top: 1px solid var(--border);
      background: rgba(13,13,13,0.7);
      backdrop-filter: blur(12px);
      opacity: 0;
      animation: fadeUp .6s 1.1s forwards;
    }
    .stat-item {
      flex: 1;
      padding: 22px 32px;
      border-right: 1px solid var(--border);
    }
    .stat-item:last-child { border-right: none; }
    .stat-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 36px;
      color: var(--orange);
      line-height: 1;
    }
    .stat-label {
      font-size: 11px;
      color: var(--grey);
      text-transform: uppercase;
      letter-spacing: .12em;
      margin-top: 4px;
    }

    /* ─── SECTION STYLES ─── */
    section {
      padding: 100px 48px;
    }
    .section-eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: .18em;
      text-transform: uppercase;
      color: var(--orange);
      margin-bottom: 20px;
    }
    .section-eyebrow::before {
      content: '';
      width: 28px;
      height: 2px;
      background: var(--orange);
    }
    .section-title {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(36px, 5vw, 58px);
      line-height: 1.1;
      color: var(--white);
      max-width: 600px;
    }
    .section-title em {
      color: var(--orange);
      font-style: italic;
    }
    .section-sub {
      margin-top: 16px;
      font-size: 15px;
      font-weight: 300;
      color: rgba(255,255,255,.5);
      line-height: 1.7;
      max-width: 500px;
    }

    /* Reveal animation */
    .reveal {
      opacity: 0;
      transform: translateY(36px);
      transition: opacity .7s ease, transform .7s ease;
    }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    .reveal-delay-1 { transition-delay: .1s; }
    .reveal-delay-2 { transition-delay: .2s; }
    .reveal-delay-3 { transition-delay: .3s; }
    .reveal-delay-4 { transition-delay: .4s; }

    /* ─── ABOUT ─── */
    #about {
      background: var(--dark2);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: center;
    }
    .about-visual {
      position: relative;
      height: 500px;
    }
    .about-img-frame {
      position: absolute;
      inset: 0;
      border-radius: 4px;
      overflow: hidden;
      background: var(--dark3);
    }
    /* Animated construction illustration */
    .about-illustration {
      width: 100%;
      height: 100%;
    }
    .build-block {
      animation: buildUp .8s ease-out forwards;
      opacity: 0;
    }
    .build-block:nth-child(1) { animation-delay: .2s; }
    .build-block:nth-child(2) { animation-delay: .4s; }
    .build-block:nth-child(3) { animation-delay: .6s; }
    .build-block:nth-child(4) { animation-delay: .8s; }
    .build-block:nth-child(5) { animation-delay: 1.0s; }
    @keyframes buildUp {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .about-accent {
      position: absolute;
      top: -16px; right: -16px;
      width: 120px; height: 120px;
      border: 2px solid var(--orange);
      border-radius: 4px;
      z-index: -1;
    }
    .about-badge {
      position: absolute;
      bottom: 28px;
      left: -24px;
      background: var(--orange);
      padding: 18px 24px;
      border-radius: 4px;
      display: flex;
      flex-direction: column;
      gap: 4px;
      animation: pulse 3s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.02); }
    }
    .badge-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 42px;
      line-height: 1;
      color: #fff;
    }
    .badge-text {
      font-size: 11px;
      font-weight: 500;
      letter-spacing: .1em;
      text-transform: uppercase;
      color: rgba(255,255,255,.85);
    }
    .about-features {
      display: flex;
      flex-direction: column;
      gap: 20px;
      margin-top: 40px;
    }
    .feature-row {
      display: flex;
      align-items: center;
      gap: 16px;
      padding: 16px 0;
      border-bottom: 1px solid var(--border);
    }
    .feature-icon {
      width: 40px;
      height: 40px;
      background: rgba(232,93,4,0.12);
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      font-size: 18px;
    }
    .feature-text { font-size: 14px; color: rgba(255,255,255,.7); line-height: 1.5; }
    .feature-text strong { color: var(--white); display: block; margin-bottom: 2px; }

    /* ─── SERVICES ─── */
    #services {
      background: var(--dark);
    }
    .services-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 64px;
    }
    .services-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 2px;
    }
    .service-card {
      background: var(--dark2);
      padding: 48px 36px;
      position: relative;
      overflow: hidden;
      cursor: default;
      transition: background .3s;
    }
    .service-card::before {
      content: '';
      position: absolute;
      bottom: 0; left: 0;
      height: 3px;
      width: 0;
      background: linear-gradient(90deg, var(--orange), var(--orange-light));
      transition: width .4s ease;
    }
    .service-card:hover::before { width: 100%; }
    .service-card:hover { background: var(--dark3); }
    .service-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 80px;
      color: rgba(255,255,255,.04);
      line-height: 1;
      position: absolute;
      top: 16px; right: 24px;
      transition: color .3s;
    }
    .service-card:hover .service-num { color: rgba(232,93,4,.08); }
    .service-icon {
      font-size: 32px;
      margin-bottom: 20px;
      display: block;
    }
    .service-name {
      font-family: 'DM Serif Display', serif;
      font-size: 26px;
      color: var(--white);
      margin-bottom: 14px;
      line-height: 1.2;
    }
    .service-desc {
      font-size: 14px;
      font-weight: 300;
      color: rgba(255,255,255,.5);
      line-height: 1.7;
      margin-bottom: 24px;
    }
    .service-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .service-list li {
      font-size: 13px;
      color: rgba(255,255,255,.45);
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .service-list li::before {
      content: '';
      width: 16px;
      height: 1px;
      background: var(--orange);
      flex-shrink: 0;
    }

    /* ─── COVERAGE ZONE ─── */
    #coverage {
      background: var(--dark2);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: center;
    }
    .map-visual {
      position: relative;
      height: 420px;
      background: var(--dark3);
      border-radius: 4px;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    /* Animated map */
    .map-pulse {
      position: relative;
      width: 200px;
      height: 200px;
    }
    .pulse-ring {
      position: absolute;
      inset: 0;
      border-radius: 50%;
      border: 1px solid var(--orange);
      opacity: 0;
      animation: pulsRing 2.4s ease-out infinite;
    }
    .pulse-ring:nth-child(2) { animation-delay: .8s; }
    .pulse-ring:nth-child(3) { animation-delay: 1.6s; }
    @keyframes pulsRing {
      0% { transform: scale(0.3); opacity: .7; }
      100% { transform: scale(1); opacity: 0; }
    }
    .pulse-dot {
      position: absolute;
      top: 50%; left: 50%;
      transform: translate(-50%,-50%);
      width: 20px; height: 20px;
      background: var(--orange);
      border-radius: 50%;
      box-shadow: 0 0 20px rgba(232,93,4,0.6);
    }
    .map-label {
      position: absolute;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      font-family: 'Bebas Neue', sans-serif;
      font-size: 20px;
      letter-spacing: .1em;
      color: var(--white);
      white-space: nowrap;
    }
    .coverage-cities {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: 32px;
    }
    .city-tag {
      padding: 10px 16px;
      border: 1px solid var(--border);
      border-radius: 3px;
      font-size: 13px;
      color: rgba(255,255,255,.6);
      display: flex;
      align-items: center;
      gap: 8px;
      transition: border-color .2s, color .2s;
    }
    .city-tag:hover { border-color: var(--orange); color: var(--white); }
    .city-tag .dot { width: 6px; height: 6px; border-radius: 50%; background: var(--orange); flex-shrink: 0; }

    /* ─── EMPLOYMENT ─── */
    #employment {
      background: var(--dark);
    }
    .emp-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 64px;
      margin-top: 64px;
      align-items: start;
    }
    .emp-card {
      padding: 40px;
      background: var(--dark2);
      border-radius: 4px;
      border-left: 3px solid var(--orange);
      transition: transform .2s;
    }
    .emp-card:hover { transform: translateY(-4px); }
    .emp-card-icon { font-size: 36px; margin-bottom: 20px; display: block; }
    .emp-card-title {
      font-family: 'DM Serif Display', serif;
      font-size: 24px;
      color: var(--white);
      margin-bottom: 14px;
    }
    .emp-card-text {
      font-size: 14px;
      font-weight: 300;
      color: rgba(255,255,255,.55);
      line-height: 1.7;
    }
    .emp-steps {
      display: flex;
      flex-direction: column;
      gap: 0;
    }
    .emp-step {
      display: flex;
      gap: 20px;
      padding: 28px 0;
      border-bottom: 1px solid var(--border);
    }
    .emp-step:last-child { border-bottom: none; }
    .step-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 48px;
      line-height: 1;
      color: rgba(232,93,4,.25);
      flex-shrink: 0;
      width: 50px;
    }
    .step-content h4 {
      font-size: 15px;
      font-weight: 600;
      color: var(--white);
      margin-bottom: 6px;
    }
    .step-content p {
      font-size: 13px;
      font-weight: 300;
      color: rgba(255,255,255,.5);
      line-height: 1.6;
    }

    /* ─── CONTACT ─── */
    #contact {
      background: var(--dark2);
    }
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      margin-top: 64px;
    }
    .contact-info {
      display: flex;
      flex-direction: column;
      gap: 24px;
    }
    .contact-item {
      display: flex;
      align-items: flex-start;
      gap: 18px;
      padding: 20px;
      background: var(--dark3);
      border-radius: 4px;
      transition: background .2s;
    }
    .contact-item:hover { background: var(--dark); }
    .contact-icon {
      width: 44px;
      height: 44px;
      background: rgba(232,93,4,0.15);
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      font-size: 20px;
    }
    .contact-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: .14em;
      color: var(--orange);
      font-weight: 600;
      margin-bottom: 4px;
    }
    .contact-value {
      font-size: 15px;
      color: var(--white);
      text-decoration: none;
    }
    .contact-value:hover { color: var(--orange); }

    /* Contact form */
    .contact-form {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .form-group { display: flex; flex-direction: column; gap: 6px; }
    .form-label {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: .12em;
      color: var(--grey);
      font-weight: 600;
    }
    .form-input, .form-textarea {
      background: var(--dark3);
      border: 1px solid var(--border);
      color: var(--white);
      padding: 13px 16px;
      font-size: 14px;
      font-family: 'Inter', sans-serif;
      border-radius: 3px;
      outline: none;
      transition: border-color .2s;
      resize: none;
    }
    .form-input:focus, .form-textarea:focus { border-color: var(--orange); }
    .form-textarea { min-height: 120px; }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .form-submit {
      padding: 15px 32px;
      background: var(--orange);
      color: #fff;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: .1em;
      text-transform: uppercase;
      border: none;
      border-radius: 3px;
      cursor: pointer;
      transition: background .2s, transform .15s;
    }
    .form-submit:hover { background: var(--orange-light); transform: translateY(-2px); }

    /* ─── FOOTER ─── */
    footer {
      background: var(--dark);
      border-top: 1px solid var(--border);
      padding: 48px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .footer-logo {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 22px;
      letter-spacing: .06em;
      color: var(--white);
      text-decoration: none;
    }
    .footer-logo span { color: var(--orange); }
    .footer-copy {
      font-size: 12px;
      color: var(--grey);
    }
    .footer-links {
      display: flex;
      gap: 28px;
      list-style: none;
    }
    .footer-links a {
      font-size: 12px;
      color: var(--grey);
      text-decoration: none;
      text-transform: uppercase;
      letter-spacing: .08em;
      transition: color .2s;
    }
    .footer-links a:hover { color: var(--white); }

    /* ─── RESPONSIVE ─── */
    @media (max-width: 900px) {
      nav { padding: 0 24px; }
      .nav-links { display: none; }
      section { padding: 72px 24px; }
      #about, #coverage, .contact-grid { grid-template-columns: 1fr; gap: 48px; }
      .services-grid { grid-template-columns: 1fr; }
      .services-header { flex-direction: column; align-items: flex-start; gap: 24px; }
      .hero-content { padding: 0 24px; }
      .hero-stats { display: none; }
      .emp-grid { grid-template-columns: 1fr; gap: 40px; }
      footer { flex-direction: column; gap: 24px; text-align: center; }
      .form-row { grid-template-columns: 1fr; }
      .coverage-cities { grid-template-columns: 1fr; }
    }

    /* Horizontal separator */
    .divider {
      height: 1px;
      background: var(--border);
      border: none;
    }

    /* Orange gradient text */
    .gradient-text {
      background: linear-gradient(90deg, var(--orange), var(--orange-light));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

  </style>
</head>
<body>

  <!-- Language Toggle -->
  <div id="lang-toggle">
    <button class="lang-btn active" onclick="setLang('en')" id="btn-en">EN</button>
    <button class="lang-btn" onclick="setLang('nl')" id="btn-nl">NL</button>
  </div>

  <!-- Navbar -->
  <nav>
    <a href="#" class="nav-logo">Renaissance<span>Bouw</span></a>
    <ul class="nav-links">
      <li><a href="#about" data-en="About" data-nl="Over ons">About</a></li>
      <li><a href="#services" data-en="Services" data-nl="Diensten">Services</a></li>
      <li><a href="#coverage" data-en="Coverage" data-nl="Werkgebied">Coverage</a></li>
      <li><a href="#employment" data-en="Employment" data-nl="Werk">Employment</a></li>
      <li><a href="#contact" class="nav-cta" data-en="Contact Us" data-nl="Neem Contact Op">Contact Us</a></li>
    </ul>
  </nav>

  <!-- Hero -->
  <section id="hero">
    <div class="hero-bg">
      <div class="blueprint-grid"></div>

      <!-- Construction SVG Silhouette -->
      <svg class="construction-lines" viewBox="0 0 700 600" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid meet">
        <!-- Building structure -->
        <rect x="100" y="200" width="200" height="350" stroke="white" stroke-width="1.5" fill="none"/>
        <rect x="120" y="220" width="60" height="80" stroke="white" stroke-width="1" fill="none" opacity="0.6"/>
        <rect x="220" y="220" width="60" height="80" stroke="white" stroke-width="1" fill="none" opacity="0.6"/>
        <rect x="120" y="340" width="60" height="80" stroke="white" stroke-width="1" fill="none" opacity="0.6"/>
        <rect x="220" y="340" width="60" height="80" stroke="white" stroke-width="1" fill="none" opacity="0.6"/>
        <rect x="160" y="460" width="80" height="90" stroke="white" stroke-width="1" fill="none" opacity="0.6"/>
        <!-- Building 2 -->
        <rect x="360" y="280" width="140" height="270" stroke="white" stroke-width="1.5" fill="none" opacity="0.7"/>
        <rect x="375" y="295" width="40" height="55" stroke="white" stroke-width="1" fill="none" opacity="0.5"/>
        <rect x="445" y="295" width="40" height="55" stroke="white" stroke-width="1" fill="none" opacity="0.5"/>
        <rect x="375" y="380" width="40" height="55" stroke="white" stroke-width="1" fill="none" opacity="0.5"/>
        <rect x="445" y="380" width="40" height="55" stroke="white" stroke-width="1" fill="none" opacity="0.5"/>
        <rect x="390" y="460" width="80" height="90" stroke="white" stroke-width="1" fill="none" opacity="0.5"/>
        <!-- Scaffolding -->
        <line x1="310" y1="200" x2="310" y2="550" stroke="white" stroke-width="1" opacity="0.3"/>
        <line x1="330" y1="200" x2="330" y2="550" stroke="white" stroke-width="1" opacity="0.3"/>
        <line x1="310" y1="250" x2="330" y2="250" stroke="white" stroke-width="1" opacity="0.3"/>
        <line x1="310" y1="300" x2="330" y2="300" stroke="white" stroke-width="1" opacity="0.3"/>
        <line x1="310" y1="350" x2="330" y2="350" stroke="white" stroke-width="1" opacity="0.3"/>
        <line x1="310" y1="400" x2="330" y2="400" stroke="white" stroke-width="1" opacity="0.3"/>
        <line x1="310" y1="450" x2="330" y2="450" stroke="white" stroke-width="1" opacity="0.3"/>
        <line x1="310" y1="500" x2="330" y2="500" stroke="white" stroke-width="1" opacity="0.3"/>
        <!-- Crane -->
        <line x1="550" y1="80" x2="550" y2="550" stroke="white" stroke-width="2" opacity="0.5"/>
        <g class="crane-arm">
          <line x1="380" y1="80" x2="620" y2="80" stroke="white" stroke-width="2" opacity="0.5"/>
          <line x1="550" y1="80" x2="550" y2="110" stroke="white" stroke-width="4" opacity="0.6"/>
          <line x1="380" y1="80" x2="550" y2="180" stroke="white" stroke-width="1" opacity="0.3" stroke-dasharray="4 4"/>
          <line x1="620" y1="80" x2="550" y2="180" stroke="white" stroke-width="1" opacity="0.3" stroke-dasharray="4 4"/>
        </g>
        <g class="rope-load">
          <line x1="420" y1="80" x2="420" y2="200" stroke="white" stroke-width="1" opacity="0.4" stroke-dasharray="3 3"/>
          <rect x="405" y="200" width="30" height="24" stroke="white" stroke-width="1.5" fill="none" opacity="0.6"/>
        </g>
        <!-- Ground line -->
        <line x1="50" y1="550" x2="650" y2="550" stroke="white" stroke-width="1.5" opacity="0.4"/>
        <!-- Measurement lines -->
        <line x1="60" y1="200" x2="60" y2="550" stroke="white" stroke-width="0.5" opacity="0.2" stroke-dasharray="4 4"/>
        <line x1="50" y1="200" x2="70" y2="200" stroke="white" stroke-width="0.5" opacity="0.2"/>
        <line x1="50" y1="550" x2="70" y2="550" stroke="white" stroke-width="0.5" opacity="0.2"/>
      </svg>

      <!-- Particles -->
      <div class="particles">
        <div class="particle" style="--x:10%;--dur:8s;--delay:0s"></div>
        <div class="particle" style="--x:20%;--dur:11s;--delay:2s"></div>
        <div class="particle" style="--x:35%;--dur:9s;--delay:1s"></div>
        <div class="particle" style="--x:50%;--dur:12s;--delay:3s"></div>
        <div class="particle" style="--x:65%;--dur:10s;--delay:.5s"></div>
        <div class="particle" style="--x:80%;--dur:7s;--delay:2.5s"></div>
        <div class="particle" style="--x:90%;--dur:9s;--delay:1.5s"></div>
        <div class="particle" style="--x:45%;--dur:13s;--delay:4s"></div>
        <div class="particle" style="--x:72%;--dur:8s;--delay:3.5s"></div>
        <div class="particle" style="--x:28%;--dur:10s;--delay:.8s"></div>
        <div class="particle" style="--x:58%;--dur:11s;--delay:5s"></div>
        <div class="particle" style="--x:15%;--dur:9s;--delay:6s"></div>
      </div>
    </div>

    <div class="hero-content">
      <div class="hero-eyebrow">
        <span data-en="Utrecht & 30km Region" data-nl="Utrecht & 30km Regio">Utrecht & 30km Region</span>
      </div>
      <h1 class="hero-h1">
        <span data-en="Building" data-nl="Bouwen">Building</span>
        <em data-en="Tomorrow" data-nl="Morgen">Tomorrow</em>
        <span data-en="Today" data-nl="Vandaag">Today</span>
      </h1>
      <p class="hero-sub" data-en="Professional construction, renovation, and employment services in Utrecht and surrounding area. Quality craftsmanship — reliable results." data-nl="Professionele bouw-, renovatie- en arbeidsbemiddelingsdiensten in Utrecht en omgeving. Kwaliteitsambacht — betrouwbare resultaten.">Professional construction, renovation, and employment services in Utrecht and surrounding area. Quality craftsmanship — reliable results.</p>
      <div class="hero-actions">
        <a href="#contact" class="btn-primary" data-en="Get a Free Quote" data-nl="Gratis Offerte">Get a Free Quote</a>
        <a href="#services" class="btn-outline" data-en="Our Services" data-nl="Onze Diensten">Our Services</a>
      </div>
    </div>

    <!-- Stats bar -->
    <div class="hero-stats">
      <div class="stat-item">
        <div class="stat-num">10+</div>
        <div class="stat-label" data-en="Years Experience" data-nl="Jaar Ervaring">Years Experience</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">300+</div>
        <div class="stat-label" data-en="Projects Completed" data-nl="Projecten Afgerond">Projects Completed</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">30km</div>
        <div class="stat-label" data-en="Service Radius" data-nl="Werkgebied Radius">Service Radius</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">100%</div>
        <div class="stat-label" data-en="Client Satisfaction" data-nl="Klanttevredenheid">Client Satisfaction</div>
      </div>
    </div>

    <div class="scroll-indicator">
      <span data-en="Scroll" data-nl="Scroll">Scroll</span>
      <div class="scroll-line"></div>
    </div>
  </section>

  <!-- About -->
  <section id="about">
    <div class="about-visual reveal">
      <div class="about-img-frame">
        <!-- Animated construction SVG illustration -->
        <svg class="about-illustration" viewBox="0 0 500 500" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="bgGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#1A1A1A"/>
              <stop offset="100%" stop-color="#0D0D0D"/>
            </linearGradient>
            <linearGradient id="wallGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#2A2A2A"/>
              <stop offset="100%" stop-color="#1E1E1E"/>
            </linearGradient>
          </defs>
          <rect width="500" height="500" fill="url(#bgGrad)"/>
          <!-- Grid floor -->
          <line x1="0" y1="380" x2="500" y2="380" stroke="#333" stroke-width="1"/>
          <line x1="0" y1="390" x2="500" y2="390" stroke="#2A2A2A" stroke-width="1"/>
          <!-- Building being constructed -->
          <g class="build-block">
            <rect x="80" y="200" width="160" height="180" fill="url(#wallGrad)" stroke="#333" stroke-width="1"/>
            <rect x="100" y="220" width="50" height="65" fill="none" stroke="#E85D04" stroke-width="1.5" opacity="0.7"/>
            <rect x="170" y="220" width="50" height="65" fill="none" stroke="#E85D04" stroke-width="1.5" opacity="0.7"/>
            <rect x="130" y="310" width="60" height="70" fill="none" stroke="#555" stroke-width="1"/>
          </g>
          <g class="build-block">
            <rect x="80" y="120" width="160" height="85" fill="#222" stroke="#333" stroke-width="1"/>
            <rect x="100" y="135" width="50" height="55" fill="none" stroke="#E85D04" stroke-width="1.5" opacity="0.5"/>
            <rect x="170" y="135" width="50" height="55" fill="none" stroke="#E85D04" stroke-width="1.5" opacity="0.5"/>
          </g>
          <g class="build-block">
            <rect x="80" y="60" width="160" height="65" fill="#252525" stroke="#333" stroke-width="1"/>
          </g>
          <!-- Scaffolding right side -->
          <g class="build-block">
            <line x1="250" y1="60" x2="250" y2="380" stroke="#555" stroke-width="2"/>
            <line x1="270" y1="60" x2="270" y2="380" stroke="#555" stroke-width="2"/>
            <line x1="250" y1="120" x2="270" y2="120" stroke="#555" stroke-width="2"/>
            <line x1="250" y1="180" x2="270" y2="180" stroke="#555" stroke-width="2"/>
            <line x1="250" y1="240" x2="270" y2="240" stroke="#555" stroke-width="2"/>
            <line x1="250" y1="300" x2="270" y2="300" stroke="#555" stroke-width="2"/>
            <line x1="250" y1="340" x2="270" y2="340" stroke="#555" stroke-width="2"/>
          </g>
          <!-- Second building partial -->
          <g class="build-block">
            <rect x="310" y="250" width="120" height="130" fill="#1E1E1E" stroke="#333" stroke-width="1"/>
            <rect x="325" y="265" width="35" height="45" fill="none" stroke="#E85D04" stroke-width="1" opacity="0.5"/>
            <rect x="375" y="265" width="35" height="45" fill="none" stroke="#E85D04" stroke-width="1" opacity="0.5"/>
            <rect x="345" y="330" width="50" height="50" fill="none" stroke="#555" stroke-width="1"/>
          </g>
          <!-- Crane -->
          <g class="build-block">
            <line x1="410" y1="60" x2="410" y2="380" stroke="#666" stroke-width="3"/>
            <line x1="310" y1="65" x2="490" y2="65" stroke="#666" stroke-width="3"/>
            <line x1="410" y1="65" x2="410" y2="100" stroke="#E85D04" stroke-width="4" opacity="0.8"/>
            <line x1="350" y1="65" x2="200" y2="160" stroke="#555" stroke-width="1" stroke-dasharray="4 4"/>
          </g>
          <!-- Rope and load with animation -->
          <g class="rope-load">
            <line x1="350" y1="65" x2="350" y2="180" stroke="#888" stroke-width="1.5" stroke-dasharray="4 4"/>
            <rect x="335" y="180" width="30" height="22" fill="#333" stroke="#E85D04" stroke-width="1.5"/>
          </g>
          <!-- Workers silhouettes -->
          <g class="build-block">
            <circle cx="140" cy="370" r="8" fill="#444"/>
            <rect x="134" y="378" width="12" height="20" fill="#444"/>
            <circle cx="200" cy="370" r="8" fill="#444"/>
            <rect x="194" y="378" width="12" height="20" fill="#444"/>
          </g>
          <!-- Orange accent details -->
          <rect x="80" y="57" width="160" height="5" fill="#E85D04" opacity="0.8"/>
          <rect x="310" y="247" width="120" height="4" fill="#E85D04" opacity="0.6"/>
          <!-- Ground -->
          <rect x="0" y="380" width="500" height="120" fill="#0D0D0D"/>
          <line x1="0" y1="380" x2="500" y2="380" stroke="#E85D04" stroke-width="2" opacity="0.4"/>
          <!-- Animated sparks / welding effect -->
          <circle cx="260" cy="120" r="3" fill="#E85D04" opacity="0.9">
            <animate attributeName="opacity" values="0.9;0;0.9" dur="0.8s" repeatCount="indefinite"/>
            <animate attributeName="r" values="3;6;3" dur="0.8s" repeatCount="indefinite"/>
          </circle>
          <circle cx="260" cy="180" r="2" fill="#F48C06" opacity="0.7">
            <animate attributeName="opacity" values="0.7;0;0.7" dur="1.2s" repeatCount="indefinite"/>
          </circle>
        </svg>
      </div>
      <div class="about-accent"></div>
      <div class="about-badge">
        <span class="badge-num">10+</span>
        <span class="badge-text" data-en="Years in Utrecht" data-nl="Jaar in Utrecht">Years in Utrecht</span>
      </div>
    </div>

    <div>
      <div class="section-eyebrow reveal">
        <span data-en="Who We Are" data-nl="Wie Wij Zijn">Who We Are</span>
      </div>
      <h2 class="section-title reveal reveal-delay-1" data-en="Built on <em>trust</em>, delivered with precision" data-nl="Gebouwd op <em>vertrouwen</em>, geleverd met precisie">Built on <em>trust</em>, delivered with precision</h2>
      <p class="section-sub reveal reveal-delay-2" data-en="RenaissanceBouw is your trusted partner for construction, renovation, and staffing in Utrecht and the surrounding region — up to 30km. We combine European craftsmanship with a personal, professional approach." data-nl="RenaissanceBouw is uw betrouwbare partner voor bouw, renovatie en personeelsbemiddeling in Utrecht en omgeving — tot 30km. Wij combineren Europees vakmanschap met een persoonlijke, professionele aanpak.">RenaissanceBouw is your trusted partner for construction, renovation, and staffing in Utrecht and the surrounding region — up to 30km. We combine European craftsmanship with a personal, professional approach.</p>

      <div class="about-features reveal reveal-delay-3">
        <div class="feature-row">
          <div class="feature-icon">🏗️</div>
          <div class="feature-text">
            <strong data-en="Full-cycle construction" data-nl="Volledige bouwcyclus">Full-cycle construction</strong>
            <span data-en="From foundation to finishing — we handle every phase." data-nl="Van fundering tot afwerking — wij regelen elke fase.">From foundation to finishing — we handle every phase.</span>
          </div>
        </div>
        <div class="feature-row">
          <div class="feature-icon">🔑</div>
          <div class="feature-text">
            <strong data-en="Licensed & insured" data-nl="Gecertificeerd & verzekerd">Licensed & insured</strong>
            <span data-en="All work meets Dutch building regulations and standards." data-nl="Al het werk voldoet aan de Nederlandse bouwregelgeving.">All work meets Dutch building regulations and standards.</span>
          </div>
        </div>
        <div class="feature-row">
          <div class="feature-icon">📍</div>
          <div class="feature-text">
            <strong data-en="Utrecht-based, locally focused" data-nl="Gevestigd in Arnhem, regionaal actief">Utrecht-based, locally focused</strong>
            <span data-en="We know the Utrecht region inside out. Fast response, local know-how." data-nl="Wij kennen de regio Utrecht door en door. Snelle reactie, lokale kennis.">We know the Utrecht region inside out. Fast response, local know-how.</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Services -->
  <section id="services">
    <div class="services-header">
      <div>
        <div class="section-eyebrow reveal">
          <span data-en="What We Do" data-nl="Wat Wij Doen">What We Do</span>
        </div>
        <h2 class="section-title reveal reveal-delay-1" data-en="Our <em>services</em>" data-nl="Onze <em>diensten</em>">Our <em>services</em></h2>
      </div>
      <p class="section-sub reveal reveal-delay-2" style="margin-top:0" data-en="Three pillars. One trusted partner." data-nl="Drie pijlers. Één betrouwbare partner.">Three pillars. One trusted partner.</p>
    </div>

    <div class="services-grid">
      <!-- Card 1 -->
      <div class="service-card reveal">
        <div class="service-num">01</div>
        <span class="service-icon">🏚️</span>
        <h3 class="service-name" data-en="Renovation" data-nl="Renovatie">Renovation</h3>
        <p class="service-desc" data-en="Complete renovation of residential and commercial properties. From bathroom to full building transformation." data-nl="Complete renovatie van woon- en bedrijfspanden. Van badkamer tot volledige gebouwtransformatie.">Complete renovation of residential and commercial properties. From bathroom to full building transformation.</p>
        <ul class="service-list">
          <li data-en="Interior renovation" data-nl="Binnenrenovatie">Interior renovation</li>
          <li data-en="Bathroom & kitchen remodelling" data-nl="Badkamer- en keukenrenovatie">Bathroom & kitchen remodelling</li>
          <li data-en="Plastering & tiling" data-nl="Stucwerk & tegelzetten">Plastering & tiling</li>
          <li data-en="Flooring & painting" data-nl="Vloeren & schilderwerk">Flooring & painting</li>
          <li data-en="Windows & doors" data-nl="Ramen & deuren">Windows & doors</li>
        </ul>
      </div>

      <!-- Card 2 -->
      <div class="service-card reveal reveal-delay-1">
        <div class="service-num">02</div>
        <span class="service-icon">🏗️</span>
        <h3 class="service-name" data-en="Construction" data-nl="Bouw">Construction</h3>
        <p class="service-desc" data-en="New-build construction for homes, offices and commercial spaces. Turnkey solutions tailored to your vision." data-nl="Nieuwbouw van woningen, kantoren en bedrijfsruimten. Sleutelklare oplossingen op maat van uw wensen.">New-build construction for homes, offices and commercial spaces. Turnkey solutions tailored to your vision.</p>
        <ul class="service-list">
          <li data-en="Residential new-build" data-nl="Nieuwbouwwoningen">Residential new-build</li>
          <li data-en="Commercial construction" data-nl="Commerciële bouw">Commercial construction</li>
          <li data-en="Extensions & conversions" data-nl="Aanbouwen & verbouwingen">Extensions & conversions</li>
          <li data-en="Structural work" data-nl="Constructiewerk">Structural work</li>
          <li data-en="Roofing & facades" data-nl="Dakwerk & gevels">Roofing & facades</li>
        </ul>
      </div>

      <!-- Card 3 -->
      <div class="service-card reveal reveal-delay-2">
        <div class="service-num">03</div>
        <span class="service-icon">👷</span>
        <h3 class="service-name" data-en="Employment" data-nl="Personeelsbemiddeling">Employment</h3>
        <p class="service-desc" data-en="We connect skilled construction professionals with employers in Utrecht. Fast placement, reliable workers." data-nl="Wij verbinden gekwalificeerde bouwprofessionals met werkgevers in Utrecht. Snelle plaatsing, betrouwbare krachten.">We connect skilled construction professionals with employers in Utrecht. Fast placement, reliable workers.</p>
        <ul class="service-list">
          <li data-en="Skilled trade workers" data-nl="Vakbekwame handwerkers">Skilled trade workers</li>
          <li data-en="Site supervisors" data-nl="Uitvoerders / voormannen">Site supervisors</li>
          <li data-en="Project teams" data-nl="Projectteams">Project teams</li>
          <li data-en="Short & long-term contracts" data-nl="Kort- en langetermijncontracten">Short & long-term contracts</li>
          <li data-en="EU-certified workers" data-nl="EU-gecertificeerde arbeidskrachten">EU-certified workers</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Coverage Zone -->
  <section id="coverage">
    <div class="map-visual reveal">
      <div class="map-pulse">
        <div class="pulse-ring"></div>
        <div class="pulse-ring"></div>
        <div class="pulse-ring"></div>
        <div class="pulse-dot"></div>
      </div>
      <div class="map-label" data-en="UTRECHT REGION" data-nl="REGIO UTRECHT">UTRECHT REGION</div>
    </div>

    <div>
      <div class="section-eyebrow reveal">
        <span data-en="Service Area" data-nl="Werkgebied">Service Area</span>
      </div>
      <h2 class="section-title reveal reveal-delay-1" data-en="Utrecht and <em>30km around</em>" data-nl="Utrecht en <em>30km rondom</em>">Utrecht and <em>30km around</em></h2>
      <p class="section-sub reveal reveal-delay-2" data-en="We're based in Arnhem and operate throughout Utrecht and all towns and municipalities within a 30km radius — ready to come to you quickly." data-nl="Wij zijn gevestigd in Arnhem en werken door heel Utrecht en alle gemeenten binnen een straal van 30km — wij komen snel naar u toe.">We're based in Arnhem and operate throughout Utrecht and all towns and municipalities within a 30km radius — ready to come to you quickly.</p>

      <div class="coverage-cities reveal reveal-delay-3">
        <div class="city-tag"><span class="dot"></span>Utrecht</div>
        <div class="city-tag"><span class="dot"></span>Nieuwegein</div>
        <div class="city-tag"><span class="dot"></span>Houten</div>
        <div class="city-tag"><span class="dot"></span>IJsselstein</div>
        <div class="city-tag"><span class="dot"></span>Zeist</div>
        <div class="city-tag"><span class="dot"></span>De Bilt</div>
        <div class="city-tag"><span class="dot"></span>Maarssen</div>
        <div class="city-tag"><span class="dot"></span>Vianen</div>
        <div class="city-tag"><span class="dot"></span>Bunnik</div>
        <div class="city-tag"><span class="dot"></span data-en="+ surrounding area" data-nl="+ omgeving">+ surrounding area</div>
      </div>
    </div>
  </section>

  <!-- Employment Process -->
  <section id="employment">
    <div class="section-eyebrow reveal">
      <span data-en="For Workers & Employers" data-nl="Voor Werknemers & Werkgevers">For Workers & Employers</span>
    </div>
    <h2 class="section-title reveal reveal-delay-1" data-en="<em>Work</em> with us" data-nl="<em>Werk</em> met ons"><em>Work</em> with us</h2>
    <p class="section-sub reveal reveal-delay-2" data-en="Whether you're looking for skilled workers or seeking a job in construction, we connect the right people with the right projects." data-nl="Of u nu bekwame arbeidskrachten zoekt of een baan in de bouw — wij verbinden de juiste mensen met de juiste projecten.">Whether you're looking for skilled workers or seeking a job in construction, we connect the right people with the right projects.</p>

    <div class="emp-grid">
      <div class="emp-card reveal reveal-delay-1">
        <span class="emp-card-icon">🏢</span>
        <h3 class="emp-card-title" data-en="For Employers" data-nl="Voor Werkgevers">For Employers</h3>
        <p class="emp-card-text" data-en="Need reliable construction workers for your project? We supply vetted, experienced professionals for short-term or long-term contracts in Utrecht and the 30km region. Fast, flexible, and quality-guaranteed." data-nl="Betrouwbare bouwvakkers nodig voor uw project? Wij leveren gescreende, ervaren professionals voor korte of lange contracten in Utrecht en omgeving. Snel, flexibel en kwaliteitsgegarandeerd.">Need reliable construction workers for your project? We supply vetted, experienced professionals for short-term or long-term contracts in Utrecht and the 30km region. Fast, flexible, and quality-guaranteed.</p>
      </div>

      <div class="emp-card reveal reveal-delay-2">
        <span class="emp-card-icon">👷</span>
        <h3 class="emp-card-title" data-en="For Workers" data-nl="Voor Werknemers">For Workers</h3>
        <p class="emp-card-text" data-en="Looking for construction work in the Netherlands? We help skilled workers find opportunities in Utrecht and surrounding cities. We handle contracts, paperwork, and fair pay." data-nl="Op zoek naar bouwwerk in Nederland? Wij helpen vakkundige arbeidskrachten kansen te vinden in Utrecht en omgeving. Wij regelen contracten, papierwerk en eerlijk loon.">Looking for construction work in the Netherlands? We help skilled workers find opportunities in Utrecht and surrounding cities. We handle contracts, paperwork, and fair pay.</p>
      </div>

      <div class="emp-steps reveal reveal-delay-3" style="grid-column: 1 / -1;">
        <h3 style="font-family:'DM Serif Display',serif;font-size:28px;color:var(--white);margin-bottom:8px" data-en="How it works" data-nl="Hoe het werkt">How it works</h3>
        <div class="emp-step">
          <div class="step-num">01</div>
          <div class="step-content">
            <h4 data-en="Contact us" data-nl="Neem contact op">Contact us</h4>
            <p data-en="Reach out via email, phone or the form below. Tell us about your needs — project type, timeline, or your skills and availability." data-nl="Neem contact op via e-mail, telefoon of het onderstaande formulier. Vertel ons wat u nodig heeft — projecttype, planning, of uw vaardigheden en beschikbaarheid.">Reach out via email, phone or the form below. Tell us about your needs — project type, timeline, or your skills and availability.</p>
          </div>
        </div>
        <div class="emp-step">
          <div class="step-num">02</div>
          <div class="step-content">
            <h4 data-en="We match the right people" data-nl="Wij koppelen de juiste mensen">We match the right people</h4>
            <p data-en="We assess requirements and connect employers with the most suitable skilled professionals from our network." data-nl="Wij beoordelen de vereisten en koppelen werkgevers aan de meest geschikte vakmensen uit ons netwerk.">We assess requirements and connect employers with the most suitable skilled professionals from our network.</p>
          </div>
        </div>
        <div class="emp-step">
          <div class="step-num">03</div>
          <div class="step-content">
            <h4 data-en="Contract & start" data-nl="Contract & aan de slag">Contract & start</h4>
            <p data-en="Clear contracts, full Dutch legal compliance, and prompt project start. We support both sides throughout." data-nl="Duidelijke contracten, volledig conform Nederlands recht, en een vlotte projectstart. Wij begeleiden beide partijen.">Clear contracts, full Dutch legal compliance, and prompt project start. We support both sides throughout.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <div class="section-eyebrow reveal">
      <span data-en="Reach Us" data-nl="Bereik Ons">Reach Us</span>
    </div>
    <h2 class="section-title reveal reveal-delay-1" data-en="Let's start your <em>project</em>" data-nl="Laten we uw <em>project</em> starten">Let's start your <em>project</em></h2>
    <p class="section-sub reveal reveal-delay-2" data-en="Contact us for a free consultation and quote. We respond within 24 hours." data-nl="Neem contact op voor een gratis adviesgesprek en offerte. Wij reageren binnen 24 uur.">Contact us for a free consultation and quote. We respond within 24 hours.</p>

    <div class="contact-grid">
      <div class="contact-info">
        <div class="contact-item reveal reveal-delay-1">
          <div class="contact-icon">📧</div>
          <div>
            <div class="contact-label" data-en="Email" data-nl="E-mail">Email</div>
            <a href="mailto:orest.knush17@gmail.com" class="contact-value">orest.knush17@gmail.com</a>
          </div>
        </div>
        <div class="contact-item reveal reveal-delay-2">
          <div class="contact-icon">📞</div>
          <div>
            <div class="contact-label" data-en="Phone" data-nl="Telefoon">Phone</div>
            <a href="tel:+31629092443" class="contact-value">+31 6 290 92443</a>
          </div>
        </div>
        <div class="contact-item reveal reveal-delay-3">
          <div class="contact-icon">📍</div>
          <div>
            <div class="contact-label" data-en="Address" data-nl="Adres">Address</div>
            <span class="contact-value">Nieuwe Kade 33, 6827 AB Arnhem</span>
          </div>
        </div>
        <div class="contact-item reveal reveal-delay-4">
          <div class="contact-icon">🌍</div>
          <div>
            <div class="contact-label" data-en="Service Area" data-nl="Werkgebied">Service Area</div>
            <span class="contact-value" data-en="Utrecht + 30km radius" data-nl="Utrecht + 30km straal">Utrecht + 30km radius</span>
          </div>
        </div>
      </div>

      <div class="contact-form reveal reveal-delay-2">
        <div class="form-row">
          <div class="form-group">
            <label class="form-label" data-en="First Name" data-nl="Voornaam">First Name</label>
            <input type="text" class="form-input" data-en-placeholder="Jan" data-nl-placeholder="Jan" placeholder="Jan">
          </div>
          <div class="form-group">
            <label class="form-label" data-en="Last Name" data-nl="Achternaam">Last Name</label>
            <input type="text" class="form-input" data-en-placeholder="de Vries" data-nl-placeholder="de Vries" placeholder="de Vries">
          </div>
        </div>
        <div class="form-group">
          <label class="form-label" data-en="Email Address" data-nl="E-mailadres">Email Address</label>
          <input type="email" class="form-input" data-en-placeholder="jan@example.com" data-nl-placeholder="jan@voorbeeld.nl" placeholder="jan@example.com">
        </div>
        <div class="form-group">
          <label class="form-label" data-en="Service Needed" data-nl="Gewenste Dienst">Service Needed</label>
          <select class="form-input" style="cursor:pointer">
            <option value="" data-en="Select a service..." data-nl="Kies een dienst...">Select a service...</option>
            <option value="renovation" data-en="Renovation" data-nl="Renovatie">Renovation</option>
            <option value="construction" data-en="Construction" data-nl="Bouw">Construction</option>
            <option value="employment" data-en="Employment / Staffing" data-nl="Personeelsbemiddeling">Employment / Staffing</option>
          </select>
        </div>
        <div class="form-group">
          <label class="form-label" data-en="Your Message" data-nl="Uw Bericht">Your Message</label>
          <textarea class="form-textarea" data-en-placeholder="Describe your project or request..." data-nl-placeholder="Beschrijf uw project of aanvraag..." placeholder="Describe your project or request..."></textarea>
        </div>
        <button type="button" class="form-submit" data-en="Send Message" data-nl="Bericht Verzenden">Send Message</button>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <a href="#" class="footer-logo">Renaissance<span>Bouw</span></a>
    <ul class="footer-links">
      <li><a href="#about" data-en="About" data-nl="Over ons">About</a></li>
      <li><a href="#services" data-en="Services" data-nl="Diensten">Services</a></li>
      <li><a href="#contact" data-en="Contact" data-nl="Contact">Contact</a></li>
    </ul>
    <p class="footer-copy" data-en="© 2025 RenaissanceBouw. Utrecht & region." data-nl="© 2025 RenaissanceBouw. Utrecht & regio.">© 2025 RenaissanceBouw. Utrecht & region.</p>
  </footer>

  <script>
    /* ── Language System ── */
    let currentLang = 'en';

    function setLang(lang) {
      currentLang = lang;
      document.getElementById('btn-en').classList.toggle('active', lang === 'en');
      document.getElementById('btn-nl').classList.toggle('active', lang === 'nl');

      // Text content
      document.querySelectorAll('[data-en]').forEach(el => {
        const val = el.getAttribute('data-' + lang);
        if (val) el.innerHTML = val;
      });

      // Placeholders
      document.querySelectorAll('[data-en-placeholder]').forEach(el => {
        const val = el.getAttribute('data-' + lang + '-placeholder');
        if (val) el.placeholder = val;
      });

      // Select options
      document.querySelectorAll('select option[data-en]').forEach(el => {
        const val = el.getAttribute('data-' + lang);
        if (val) el.textContent = val;
      });

      // Document lang attr
      document.documentElement.lang = lang;
    }

    /* ── Scroll Reveal ── */
    const revealObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          revealObserver.unobserve(entry.target);
        }
      });
    }, { threshold: 0.1, rootMargin: '0px 0px -60px 0px' });

    document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

    /* ── Active nav link ── */
    const sections = document.querySelectorAll('section[id]');
    const navLinks = document.querySelectorAll('.nav-links a');
    const sectionObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const id = entry.target.id;
          navLinks.forEach(link => {
            link.style.color = link.getAttribute('href') === '#' + id ? 'var(--white)' : '';
          });
        }
      });
    }, { threshold: 0.4 });
    sections.forEach(s => sectionObserver.observe(s));

    /* ── Navbar scroll effect ── */
    window.addEventListener('scroll', () => {
      const nav = document.querySelector('nav');
      if (window.scrollY > 60) {
        nav.style.background = 'rgba(13,13,13,0.97)';
      } else {
        nav.style.background = 'rgba(13,13,13,0.85)';
      }
    });

    /* ── Form submit feedback ── */
    document.querySelector('.form-submit').addEventListener('click', function() {
      const isNl = currentLang === 'nl';
      this.textContent = isNl ? 'Verzonden! ✓' : 'Sent! ✓';
      this.style.background = '#22c55e';
      setTimeout(() => {
        this.textContent = isNl ? 'Bericht Verzenden' : 'Send Message';
        this.style.background = '';
      }, 3000);
    });
  </script>
</body>
</html>
