<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ECLIPSE AI — Intelligence Reimagined</title>
<style>
:root {
    --bg: #030808;
    --cyan: #00e6cf;
    --cyan2: #65fff0;
    --text: #f2fffd;
    --muted: #91aaa6;
}
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "Segoe UI", sans-serif;
}
html { scroll-behavior: smooth; }
body {
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
}
a { text-decoration: none; }

.background-glow {
    position: fixed;
    width: 500px;
    height: 500px;
    background: rgba(0,230,207,.09);
    filter: blur(130px);
    border-radius: 50%;
    top: 5%;
    left: 30%;
    pointer-events: none;
    z-index: -1;
}

nav {
    position: fixed;
    top: 0;
    width: 100%;
    height: 85px;
    padding: 0 8%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: rgba(3,8,8,.78);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(0,230,207,.12);
    z-index: 1000;
}
.brand {
    display: flex;
    align-items: center;
    gap: 12px;
}
.brand svg {
    width: 38px;
    height: 38px;
    filter: drop-shadow(0 0 9px rgba(0,230,207,.6));
}
.brand-name {
    font-size: 22px;
    font-weight: 800;
    letter-spacing: 4px;
    color: white;
}
.brand-name span,
footer span { color: var(--cyan); }
.nav-links {
    display: flex;
    align-items: center;
    gap: 35px;
    list-style: none;
}
.nav-links a {
    color: #b4c9c5;
    font-size: 14px;
    transition: .3s;
}
.nav-links a:hover { color: var(--cyan); }
.nav-button {
    padding: 12px 22px;
    border: 1px solid var(--cyan);
    border-radius: 8px;
    color: var(--cyan);
    font-size: 14px;
    transition: .3s;
}
.nav-button:hover {
    background: var(--cyan);
    color: black;
    box-shadow: 0 0 25px rgba(0,230,207,.3);
}
.menu {
    display: none;
    font-size: 27px;
    color: var(--cyan);
    cursor: pointer;
}

.hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 130px 20px 80px;
    position: relative;
}
.status {
    display: inline-flex;
    align-items: center;
    gap: 9px;
    padding: 9px 17px;
    border: 1px solid rgba(0,230,207,.25);
    background: rgba(0,230,207,.06);
    border-radius: 50px;
    color: #b9d9d4;
    font-size: 12px;
    letter-spacing: 1.5px;
    margin-bottom: 35px;
}
.dot {
    height: 7px;
    width: 7px;
    background: var(--cyan);
    border-radius: 50%;
    box-shadow: 0 0 12px var(--cyan);
}
.eclipse-logo {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 30%, #8ffff2, #00a99b 35%, #003b39 75%, #001413);
    position: relative;
    box-shadow: 0 0 40px rgba(0,230,207,.4), 0 0 110px rgba(0,230,207,.16);
    margin-bottom: 38px;
    animation: floating 5s ease-in-out infinite;
}
.eclipse-logo::after {
    content: "";
    position: absolute;
    width: 130px;
    height: 130px;
    background: var(--bg);
    border-radius: 50%;
    top: -14px;
    right: -24px;
    box-shadow: -12px 5px 20px rgba(0,230,207,.2);
}
@keyframes floating {
    0%,100% { transform: translateY(0); }
    50% { transform: translateY(-13px); }
}
.hero h1 {
    font-size: clamp(42px, 8vw, 82px);
    font-weight: 800;
    letter-spacing: 5px;
    line-height: 1.15;
}
.hero h1 span {
    background: linear-gradient(90deg,#00e6cf,#9bfff4);
    -webkit-background-clip: text;
    color: transparent;
}
.hero-description {
    max-width: 620px;
    color: var(--muted);
    font-size: 17px;
    line-height: 1.9;
    margin: 23px 0 35px;
}
.hero-actions {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
    justify-content: center;
}
.primary-button {
    display: inline-block;
    padding: 16px 32px;
    border-radius: 9px;
    background: linear-gradient(110deg,#00bfae,#62fff0);
    color: #00110f;
    font-weight: 800;
    transition: .3s;
}
.primary-button:hover {
    transform: translateY(-4px);
    box-shadow: 0 0 30px rgba(0,230,207,.35);
}
.secondary-button {
    display: inline-block;
    padding: 16px 32px;
    border: 1px solid #28504b;
    border-radius: 9px;
    color: white;
    transition: .3s;
}
.secondary-button:hover {
    border-color: var(--cyan);
    color: var(--cyan);
}

section { padding: 110px 9%; }
.section-label {
    text-align: center;
    color: var(--cyan);
    letter-spacing: 4px;
    font-size: 11px;
    font-weight: 700;
    margin-bottom: 16px;
}
.section-title {
    text-align: center;
    font-size: clamp(30px,5vw,45px);
    margin-bottom: 16px;
}
.section-description {
    text-align: center;
    color: var(--muted);
    margin-bottom: 55px;
    line-height: 1.8;
}

.features {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 22px;
}
.card {
    background: linear-gradient(145deg, rgba(14,34,31,.9), rgba(5,16,15,.9));
    border: 1px solid rgba(0,230,207,.13);
    padding: 32px;
    border-radius: 16px;
    transition: .35s;
}
.card:hover {
    transform: translateY(-8px);
    border-color: rgba(0,230,207,.6);
    box-shadow: 0 15px 40px rgba(0,230,207,.07);
}
.card-icon {
    width: 52px;
    height: 52px;
    display: grid;
    place-items: center;
    background: rgba(0,230,207,.09);
    border: 1px solid rgba(0,230,207,.2);
    border-radius: 12px;
    font-size: 25px;
    margin-bottom: 24px;
}
.card h3 {
    color: var(--cyan2);
    font-size: 19px;
    margin-bottom: 13px;
}
.card p {
    color: var(--muted);
    line-height: 1.8;
    font-size: 14px;
}

.models-section {
    position: relative;
    background:
        radial-gradient(ellipse at 50% 0%, rgba(0,230,207,.07), transparent 58%),
        linear-gradient(180deg, rgba(2,10,10,.5), transparent);
}
.model-preview {
    max-width: 760px;
    margin: -20px auto 28px;
    padding: 18px 22px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    border: 1px solid rgba(0,230,207,.18);
    border-radius: 14px;
    background: rgba(8,22,21,.78);
}
.model-preview-label {
    display: block;
    color: var(--muted);
    font-size: 11px;
    letter-spacing: 1.5px;
    margin-bottom: 5px;
}
.model-preview-name {
    font-size: 16px;
    font-weight: 700;
}
.model-preview-description {
    color: var(--muted);
    font-size: 13px;
    line-height: 1.6;
    text-align: right;
}
.model-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 16px;
}
.model-card {
    position: relative;
    padding: 23px;
    overflow: hidden;
    border: 1px solid rgba(0,230,207,.14);
    border-radius: 16px;
    background: linear-gradient(145deg, rgba(13,30,29,.94), rgba(5,13,13,.96));
    transition: transform .3s, border-color .3s, box-shadow .3s;
}
.model-card:hover {
    transform: translateY(-4px);
    border-color: rgba(0,230,207,.42);
}
.model-card.is-selected {
    border-color: rgba(0,230,207,.72);
    box-shadow: inset 0 0 0 1px rgba(0,230,207,.12), 0 10px 35px rgba(0,230,207,.09);
}
.model-card.is-selected::before {
    content: "";
    position: absolute;
    top: 0;
    left: 22px;
    right: 22px;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--cyan), transparent);
}
.model-card-top,
.model-card-actions {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
}
.model-mark {
    width: 38px;
    height: 38px;
    display: grid;
    place-items: center;
    border: 1px solid rgba(0,230,207,.24);
    border-radius: 11px;
    background: rgba(0,230,207,.08);
    color: var(--cyan2);
    font-size: 12px;
    font-weight: 800;
    letter-spacing: .5px;
}
.model-badge,
.model-category {
    color: var(--cyan2);
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1.2px;
}
.model-badge {
    padding: 6px 9px;
    border: 1px solid rgba(0,230,207,.18);
    border-radius: 50px;
    background: rgba(0,230,207,.06);
}
.model-card h3 {
    margin: 20px 0 7px;
    color: var(--text);
    font-size: 20px;
}
.model-category {
    display: block;
    margin-bottom: 12px;
    color: #8da9a4;
    letter-spacing: .8px;
}
.model-card p {
    min-height: 66px;
    color: var(--muted);
    font-size: 13px;
    line-height: 1.7;
}
.model-card-actions { margin-top: 20px; }
.model-select-button {
    padding: 9px 13px;
    border: 1px solid rgba(0,230,207,.3);
    border-radius: 8px;
    background: rgba(0,230,207,.08);
    color: var(--cyan2);
    font: inherit;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    transition: .25s;
}
.model-select-button:hover,
.model-card.is-selected .model-select-button {
    background: var(--cyan);
    color: #00110f;
}
.model-info-button {
    width: 34px;
    height: 34px;
    display: grid;
    place-items: center;
    border: 1px solid rgba(145,170,166,.26);
    border-radius: 50%;
    background: transparent;
    color: #bad0cc;
    font: inherit;
    font-size: 16px;
    cursor: pointer;
    transition: .25s;
}
.model-info-button:hover,
.model-info-button:focus-visible {
    border-color: var(--cyan);
    color: var(--cyan2);
    box-shadow: 0 0 16px rgba(0,230,207,.14);
}
.model-note {
    margin: 20px auto 0;
    max-width: 650px;
    color: #718b86;
    text-align: center;
    font-size: 12px;
    line-height: 1.7;
}
.model-dialog {
    width: min(520px, calc(100% - 32px));
    max-height: min(700px, calc(100dvh - 32px));
    margin: auto;
    padding: 0;
    overflow: auto;
    border: 1px solid rgba(0,230,207,.3);
    border-radius: 20px;
    background:
        radial-gradient(ellipse at 100% 0%, rgba(0,230,207,.12), transparent 50%),
        #071211;
    color: var(--text);
    box-shadow: 0 24px 100px rgba(0,0,0,.7), 0 0 40px rgba(0,230,207,.08);
}
.model-dialog::backdrop {
    background: rgba(0,5,5,.78);
    backdrop-filter: blur(7px);
}
.model-dialog-content { padding: 28px; }
.model-dialog-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 18px;
}
.model-dialog-header h2 {
    margin: 13px 0 5px;
    font-size: 27px;
}
.model-dialog-category {
    color: var(--cyan2);
    font-size: 11px;
    letter-spacing: 1.1px;
}
.model-dialog-description {
    margin: 20px 0 22px;
    color: var(--muted);
    line-height: 1.8;
    font-size: 14px;
}
.model-dialog-details {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
}
.model-detail {
    padding: 16px;
    border: 1px solid rgba(0,230,207,.12);
    border-radius: 12px;
    background: rgba(0,230,207,.035);
}
.model-detail h3 {
    margin-bottom: 9px;
    color: var(--cyan2);
    font-size: 12px;
    letter-spacing: .4px;
}
.model-detail p {
    color: var(--muted);
    font-size: 13px;
    line-height: 1.7;
}
.model-dialog .model-info-button { flex: 0 0 auto; }

.about {
    background: linear-gradient(180deg, transparent,rgba(0,230,207,.035),transparent);
}
.about-content {
    max-width: 800px;
    margin: auto;
    text-align: center;
}
.about-content p {
    color: var(--muted);
    line-height: 2;
    font-size: 16px;
}
.cta {
    text-align: center;
    padding: 100px 20px;
}
.cta-box {
    max-width: 850px;
    margin: auto;
    padding: 75px 25px;
    background: linear-gradient(135deg, rgba(0,230,207,.10), rgba(7,22,20,.8));
    border: 1px solid rgba(0,230,207,.2);
    border-radius: 24px;
}
.cta h2 {
    font-size: clamp(30px,5vw,45px);
    margin-bottom: 20px;
}
.cta p {
    color: var(--muted);
    margin-bottom: 35px;
}
footer {
    border-top: 1px solid rgba(0,230,207,.12);
    padding: 30px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
    flex-wrap: wrap;
    color: #77918c;
    font-size: 13px;
}

@media(max-width: 800px) {
    .menu { display: block; }
    .nav-links {
        display: none;
        position: absolute;
        top: 85px;
        left: 0;
        width: 100%;
        padding: 30px;
        flex-direction: column;
        background: #06110f;
        border-bottom: 1px solid #16443e;
    }
    .nav-links.active { display: flex; }
    .nav-button { display: none; }
    nav { padding: 0 6%; }
    section { padding: 80px 6%; }
    .model-preview {
        align-items: flex-start;
        flex-direction: column;
    }
    .model-preview-description { text-align: left; }
    .model-dialog-content { padding: 23px; }
    .model-dialog-details { grid-template-columns: 1fr; }
    footer {
        justify-content: center;
        text-align: center;
    }
}
@media(prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        scroll-behavior: auto !important;
        animation: none !important;
        transition: none !important;
    }
}
</style>
</head>
<body>

<div class="background-glow"></div>

<nav>
    <a href="#home" class="brand">
        <svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <defs>
                <linearGradient id="moon" x1="15" y1="10" x2="85" y2="90">
                    <stop stop-color="#8FFFF2"/>
                    <stop offset="1" stop-color="#00BFAE"/>
                </linearGradient>
            </defs>
            <path d="M65 9 C35 8 12 32 12 61 C12 82 28 94 48 94 C68 94 85 78 89 59 C76 73 54 73 41 59 C27 45 37 19 65 9Z" fill="url(#moon)"/>
            <circle cx="76" cy="24" r="4" fill="#65FFF0"/>
        </svg>
        <div class="brand-name">ECLIPSE<span>.</span></div>
    </a>

    <ul class="nav-links" id="navLinks">
        <li><a href="#home">Home</a></li>
        <li><a href="#features">Features</a></li>
        <li><a href="#models">ELIX Models</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>

    <a class="nav-button" href="https://eclipse-ai.ai.studio">Launch AI ↗</a>
    <div class="menu" onclick="toggleMenu()" aria-label="Toggle navigation">☰</div>
</nav>

<div class="hero" id="home">
    <div class="status"><span class="dot"></span>INTELLIGENCE REIMAGINED</div>
    <div class="eclipse-logo" aria-hidden="true"></div>
    <h1>THINK BEYOND.<br><span>GO BEYOND.</span></h1>
    <p class="hero-description">
        Meet Eclipse — your intelligent AI companion.
        Explore ideas, discover possibilities and
        experience the future of artificial intelligence.
    </p>
    <div class="hero-actions">
        <a href="https://eclipse-ai.ai.studio" class="primary-button">Explore Eclipse ↗</a>
        <a href="#features" class="secondary-button">Discover More ↓</a>
    </div>
</div>

<section id="features">
    <div class="section-label">WHAT WE OFFER</div>
    <h2 class="section-title">Intelligence Without <span style="color:#00e6cf">Limits.</span></h2>
    <p class="section-description">A smarter digital experience, designed around you.</p>

    <div class="features">
        <div class="card">
            <div class="card-icon">⚡</div>
            <h3>Fast Responses</h3>
            <p>Experience smooth AI interactions designed for everyday productivity.</p>
        </div>
        <div class="card">
            <div class="card-icon">◈</div>
            <h3>Smart Intelligence</h3>
            <p>Explore complex ideas, solve problems and discover new perspectives.</p>
        </div>
        <div class="card">
            <div class="card-icon">◎</div>
            <h3>Multiple Models</h3>
            <p>Access different AI models through one unified platform.</p>
        </div>
        <div class="card">
            <div class="card-icon">✧</div>
            <h3>Modern Experience</h3>
            <p>Enjoy a clean, intuitive and elegant interface built for simplicity.</p>
        </div>
    </div>
</section>

<section class="models-section" id="models">
    <div class="section-label">ECLIPSE INTELLIGENCE</div>
    <h2 class="section-title">Meet the <span style="color:#00e6cf">ELIX</span> family.</h2>
    <p class="section-description">
        Choose a model profile for this preview, or open its details to explore what it is designed for.
    </p>

    <div class="model-preview" aria-live="polite">
        <div>
            <span class="model-preview-label">SELECTED FOR THIS PREVIEW</span>
            <div class="model-preview-name" id="selectedModelName">ELIX 4.0</div>
        </div>
        <p class="model-preview-description" id="selectedModelDescription">
            Designed for complex reasoning, advanced problem-solving, detailed analysis and challenging tasks.
        </p>
    </div>

    <div class="model-grid" id="modelGrid">
        <article class="model-card is-selected" data-model="elix-4">
            <div class="model-card-top">
                <span class="model-mark" aria-hidden="true">E4</span>
                <span class="model-badge">ADVANCED</span>
            </div>
            <h3>ELIX 4.0</h3>
            <span class="model-category">ADVANCED REASONING</span>
            <p>Designed for complex reasoning, advanced problem-solving, detailed analysis and challenging tasks.</p>
            <div class="model-card-actions">
                <button class="model-select-button" type="button" aria-pressed="true">Selected</button>
                <button class="model-info-button" type="button" data-info="elix-4" aria-label="More information about ELIX 4.0" title="More information">ⓘ</button>
            </div>
        </article>

        <article class="model-card" data-model="elix-3-7">
            <div class="model-card-top">
                <span class="model-mark" aria-hidden="true">E3</span>
                <span class="model-badge">REASONING</span>
            </div>
            <h3>ELIX 3.7</h3>
            <span class="model-category">ADVANCED REASONING</span>
            <p>Designed for analytical tasks, logical reasoning, structured problem-solving and detailed responses.</p>
            <div class="model-card-actions">
                <button class="model-select-button" type="button" aria-pressed="false">Select model</button>
                <button class="model-info-button" type="button" data-info="elix-3-7" aria-label="More information about ELIX 3.7" title="More information">ⓘ</button>
            </div>
        </article>

        <article class="model-card" data-model="elix-3-1">
            <div class="model-card-top">
                <span class="model-mark" aria-hidden="true">E3</span>
                <span class="model-badge">FAST</span>
            </div>
            <h3>ELIX 3.1</h3>
            <span class="model-category">FAST &amp; GENERAL PURPOSE</span>
            <p>Optimized for quick responses, everyday questions, general assistance and routine tasks.</p>
            <div class="model-card-actions">
                <button class="model-select-button" type="button" aria-pressed="false">Select model</button>
                <button class="model-info-button" type="button" data-info="elix-3-1" aria-label="More information about ELIX 3.1" title="More information">ⓘ</button>
            </div>
        </article>

        <article class="model-card" data-model="elix-2-5">
            <div class="model-card-top">
                <span class="model-mark" aria-hidden="true">E2</span>
                <span class="model-badge">LIGHTWEIGHT</span>
            </div>
            <h3>ELIX 2.5</h3>
            <span class="model-category">LIGHTWEIGHT &amp; QUICK</span>
            <p>Designed for lightweight tasks, simple questions and fast everyday interactions.</p>
            <div class="model-card-actions">
                <button class="model-select-button" type="button" aria-pressed="false">Select model</button>
                <button class="model-info-button" type="button" data-info="elix-2-5" aria-label="More information about ELIX 2.5" title="More information">ⓘ</button>
            </div>
        </article>
    </div>

    <p class="model-note">
        Model selection on this page is a visual preview only. Launch Eclipse AI to use models in the application.
    </p>
</section>

<section class="about" id="about">
    <div class="section-label">OUR VISION</div>
    <h2 class="section-title">Beyond The <span style="color:#00e6cf">Ordinary.</span></h2>
    <div class="about-content">
        <p>
            Eclipse is an AI-powered platform built to make artificial intelligence accessible,
            intuitive and powerful. Our vision is simple: bring technology, creativity and
            intelligence together through one seamless experience.
        </p>
    </div>
</section>

<section class="cta" id="contact">
    <div class="cta-box">
        <div class="section-label">YOUR NEXT STEP</div>
        <h2>Ready to Explore <span style="color:#00e6cf">Eclipse?</span></h2>
        <p>The next generation of AI starts here.</p>
        <a href="https://eclipse-ai.ai.studio" class="primary-button">Launch Eclipse AI ↗</a>
    </div>
</section>

<footer>
    <div>© 2026 <span>ECLIPSE AI</span>. All Rights Reserved.</div>
    <div>Intelligence. Beyond Boundaries.</div>
</footer>

<dialog class="model-dialog" id="modelDialog" aria-labelledby="modelDialogTitle">
    <div class="model-dialog-content">
        <div class="model-dialog-header">
            <div>
                <span class="model-badge" id="modelDialogBadge"></span>
                <h2 id="modelDialogTitle"></h2>
                <span class="model-dialog-category" id="modelDialogCategory"></span>
            </div>
            <button class="model-info-button" type="button" id="closeModelDialog" aria-label="Close model information">×</button>
        </div>
        <p class="model-dialog-description" id="modelDialogDescription"></p>
        <div class="model-dialog-details">
            <div class="model-detail">
                <h3>Primary capabilities</h3>
                <p id="modelDialogCapabilities"></p>
            </div>
            <div class="model-detail">
                <h3>Best use cases</h3>
                <p id="modelDialogUseCases"></p>
            </div>
            <div class="model-detail">
                <h3>Performance classification</h3>
                <p id="modelDialogPerformance"></p>
            </div>
        </div>
    </div>
</dialog>

<script>
function toggleMenu() {
    document.getElementById("navLinks").classList.toggle("active");
}

document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
        document.getElementById("navLinks").classList.remove("active");
    });
});

const elixModels = {
    "elix-4": {
        name: "ELIX 4.0",
        category: "Advanced Reasoning",
        badge: "ADVANCED",
        description: "Designed for complex reasoning, advanced problem-solving, detailed analysis and challenging tasks.",
        capabilities: "Complex reasoning, advanced problem-solving and detailed analysis.",
        useCases: "Challenging tasks that benefit from careful reasoning, deeper analysis and structured problem-solving.",
        performance: "Advanced reasoning"
    },
    "elix-3-7": {
        name: "ELIX 3.7",
        category: "Advanced Reasoning",
        badge: "REASONING",
        description: "Designed for analytical tasks, logical reasoning, structured problem-solving and detailed responses.",
        capabilities: "Analytical tasks, logical reasoning, structured problem-solving and detailed responses.",
        useCases: "Analysis, logic-focused questions and tasks that benefit from organized, detailed answers.",
        performance: "Advanced reasoning"
    },
    "elix-3-1": {
        name: "ELIX 3.1",
        category: "Fast & General Purpose",
        badge: "FAST",
        description: "Optimized for quick responses, everyday questions, general assistance and routine tasks.",
        capabilities: "Quick responses, general assistance and everyday question answering.",
        useCases: "Routine tasks, everyday questions and general-purpose assistance.",
        performance: "Fast & general purpose"
    },
    "elix-2-5": {
        name: "ELIX 2.5",
        category: "Lightweight & Quick",
        badge: "LIGHTWEIGHT",
        description: "Designed for lightweight tasks, simple questions and fast everyday interactions.",
        capabilities: "Lightweight task handling, simple question answering and quick interactions.",
        useCases: "Simple questions and fast, everyday interactions.",
        performance: "Lightweight & quick"
    }
};

const modelGrid = document.getElementById("modelGrid");
const modelDialog = document.getElementById("modelDialog");

modelGrid.addEventListener("click", event => {
    const infoButton = event.target.closest("[data-info]");
    if (infoButton) {
        const model = elixModels[infoButton.dataset.info];
        document.getElementById("modelDialogTitle").textContent = model.name;
        document.getElementById("modelDialogBadge").textContent = model.badge;
        document.getElementById("modelDialogCategory").textContent = model.category;
        document.getElementById("modelDialogDescription").textContent = model.description;
        document.getElementById("modelDialogCapabilities").textContent = model.capabilities;
        document.getElementById("modelDialogUseCases").textContent = model.useCases;
        document.getElementById("modelDialogPerformance").textContent = model.performance;
        modelDialog.showModal();
        return;
    }

    const selectButton = event.target.closest(".model-select-button");
    if (!selectButton) return;

    const card = selectButton.closest(".model-card");
    const model = elixModels[card.dataset.model];

    modelGrid.querySelectorAll(".model-card").forEach(modelCard => {
        const selected = modelCard === card;
        modelCard.classList.toggle("is-selected", selected);
        const button = modelCard.querySelector(".model-select-button");
        button.textContent = selected ? "Selected" : "Select model";
        button.setAttribute("aria-pressed", String(selected));
    });

    document.getElementById("selectedModelName").textContent = model.name;
    document.getElementById("selectedModelDescription").textContent = model.description;
});

document.getElementById("closeModelDialog").addEventListener("click", () => {
    modelDialog.close();
});

modelDialog.addEventListener("click", event => {
    if (event.target === modelDialog) modelDialog.close();
});
</script>

</body>
</html>
