<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>4B50-jpg README Card</title>
  <style>
    body {
      margin: 0;
      padding: 20px;
      background-color: #010409;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }
  </style>
</head>
<body>

<svg fill="none" viewBox="0 0 900 480" width="900" height="480" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <!-- Gradients & Glows -->
    <radialGradient id="bgGlow" cx="50%" cy="45%" r="55%">
      <stop offset="0%" stop-color="#1f6feb" stop-opacity="0.28" />
      <stop offset="65%" stop-color="#0d1117" stop-opacity="0.08" />
      <stop offset="100%" stop-color="#090d16" stop-opacity="0" />
    </radialGradient>
    <linearGradient id="hoodGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#161b22" />
      <stop offset="50%" stop-color="#0d1117" />
      <stop offset="100%" stop-color="#06090f" />
    </linearGradient>
    <linearGradient id="visorGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#00f0ff" />
      <stop offset="50%" stop-color="#58a6ff" />
      <stop offset="100%" stop-color="#3fb950" />
    </linearGradient>
    <linearGradient id="jacketGrad" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" stop-color="#1f6feb" stop-opacity="0.35" />
      <stop offset="100%" stop-color="#090d16" stop-opacity="0.95" />
    </linearGradient>
    <filter id="cyanGlow" x="-30%" y="-30%" width="160%" height="160%">
      <feGaussianBlur stdDeviation="4" result="blur" />
      <feMerge>
        <feMergeNode in="blur" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>
    <clipPath id="mapClip">
      <rect x="21" y="93" width="378" height="325" rx="4" />
    </clipPath>
  </defs>

  <style>
    .bg { fill: #0d1117; stroke: #30363d; stroke-width: 2; }
    .panel { fill: #090d16; stroke: #1f6feb; stroke-width: 1.5; }
    .header-text { font-family: 'Courier New', monospace; font-size: 13px; fill: #8b949e; }
    .prompt { font-family: 'Courier New', monospace; font-size: 14px; fill: #3fb950; font-weight: bold; }
    .key { font-family: 'Courier New', monospace; font-size: 12.5px; fill: #58a6ff; }
    .val { font-family: 'Courier New', monospace; font-size: 12.5px; fill: #c9d1d9; }
    .sub { font-family: 'Courier New', monospace; font-size: 11px; fill: #8b949e; }
    .hud { font-family: 'Courier New', monospace; font-size: 9px; fill: #58a6ff; opacity: 0.65; }
    .cursor { fill: #3fb950; animation: blink 1s step-end infinite; }
    .pulse { animation: pulseGlow 2.5s ease-in-out infinite; }

    /* Sequential / Ascending Terminal Reveal Animations */
    .reveal {
      opacity: 0;
      animation: fadeSlideIn 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    .d1  { animation-delay: 0.15s; }
    .d2  { animation-delay: 0.40s; }
    .d3  { animation-delay: 0.60s; }
    .d4  { animation-delay: 0.80s; }
    .d5  { animation-delay: 1.00s; }
    .d6  { animation-delay: 1.20s; }
    .d7  { animation-delay: 1.45s; }
    .d8  { animation-delay: 1.65s; }
    .d9  { animation-delay: 1.85s; }
    .d10 { animation-delay: 2.05s; }
    .d11 { animation-delay: 2.25s; }
    .d12 { animation-delay: 2.50s; }
    .d13 { animation-delay: 2.70s; }
    .d14 { animation-delay: 2.90s; }
    .d15 { animation-delay: 3.15s; }

    /* Avatar Fade-In & Scanner Sweep */
    .avatar-in {
      opacity: 0;
      animation: avatarFade 0.9s ease-out 0.3s forwards;
    }
    .scan-line {
      animation: scanSweep 3.5s linear infinite;
    }

    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    @keyframes avatarFade {
      from { opacity: 0; transform: scale(0.96); }
      to   { opacity: 1; transform: scale(1); }
    }
    @keyframes scanSweep {
      0%   { transform: translateY(95px); opacity: 0; }
      15%  { opacity: 0.55; }
      85%  { opacity: 0.55; }
      100% { transform: translateY(415px); opacity: 0; }
    }
    @keyframes blink { 50% { opacity: 0; } }
    @keyframes pulseGlow {
      0%, 100% { opacity: 0.85; }
      50% { opacity: 1; }
    }
  </style>

  <!-- Main Window -->
  <rect x="2" y="2" width="896" height="476" rx="12" class="bg" />
  
  <!-- Window Controls (Traffic Lights) -->
  <circle cx="24" cy="22" r="6" fill="#ff5f56" />
  <circle cx="44" cy="22" r="6" fill="#ffbd2e" />
  <circle cx="64" cy="22" r="6" fill="#27c93f" />
  <text x="85" y="26" class="header-text">4B50-jpg/README.md</text>
  <line x1="2" y1="42" x2="898" y2="42" stroke="#30363d" stroke-width="1" />

  <!-- Left Panel: Vector Cyber-Dev Portrait -->
  <rect x="20" y="60" width="380" height="395" rx="8" class="panel" />
  <text x="35" y="82" class="header-text">VISUAL.MAP // ID: 241FA04B50</text>
  <line x1="20" y1="92" x2="400" y2="92" stroke="#1f6feb" stroke-width="1" />

  <g clip-path="url(#mapClip)" class="avatar-in">
    <!-- Ambient Radial Glow & Tech Rings -->
    <rect x="20" y="92" width="380" height="330" fill="url(#bgGlow)" />
    <circle cx="210" cy="245" r="125" stroke="#1f6feb" stroke-width="0.8" stroke-dasharray="4 6" opacity="0.5" />
    <circle cx="210" cy="245" r="95" stroke="#3fb950" stroke-width="0.6" stroke-dasharray="2 8" opacity="0.4" />
    
    <!-- HUD Corner Brackets -->
    <path d="M 38 118 L 38 106 L 52 106" stroke="#58a6ff" stroke-width="1.2" opacity="0.7" />
    <path d="M 382 118 L 382 106 L 368 106" stroke="#58a6ff" stroke-width="1.2" opacity="0.7" />
    <text x="44" y="122" class="hud">SYS.AVATAR // ACTIVE</text>
    <text x="315" y="122" class="hud">4B50.JPG</text>

    <!-- Shoulders & High Collar Tech Jacket -->
    <path d="M 85 425 C 95 360, 130 335, 165 325 L 255 325 C 290 335, 325 360, 335 425 Z" fill="url(#jacketGrad)" stroke="#1f6feb" stroke-width="1.5" />
    <!-- Collar Left & Right Flaps -->
    <path d="M 148 310 L 178 365 L 210 350 L 185 298 Z" fill="#0d1117" stroke="#58a6ff" stroke-width="1.2" />
    <path d="M 272 310 L 242 365 L 210 350 L 235 298 Z" fill="#0d1117" stroke="#58a6ff" stroke-width="1.2" />
    <!-- Center Chest Circuit Accent -->
    <line x1="210" y1="350" x2="210" y2="420" stroke="#3fb950" stroke-width="1.2" opacity="0.7" />
    <circle cx="210" cy="378" r="3" fill="#3fb950" />

    <!-- Neck Shadow -->
    <path d="M 188 285 L 185 332 L 235 332 L 232 285 Z" fill="#090d16" />

    <!-- Outer Hood Silhouette -->
    <path d="M 125 275 C 115 200, 145 130, 210 125 C 275 130, 305 200, 295 275 C 285 305, 260 322, 210 322 C 160 322, 135 305, 125 275 Z" fill="url(#hoodGrad)" stroke="#30363d" stroke-width="2" />
    <!-- Inner Hood Rim -->
    <path d="M 142 268 C 136 205, 160 148, 210 144 C 260 148, 284 205, 278 268" stroke="#1f6feb" stroke-width="1.2" opacity="0.8" />

    <!-- Face Contour -->
    <path d="M 162 205 L 166 258 C 170 282, 192 298, 210 300 C 228 298, 250 282, 254 258 L 258 205 Z" fill="#131923" stroke="#58a6ff" stroke-width="1" />

    <!-- Stylized Anime Hair Bangs -->
    <path d="M 156 208 L 168 168 L 182 198 L 196 160 L 210 196 L 225 162 L 238 198 L 252 170 L 264 208 Z" fill="#1f2937" stroke="#58a6ff" stroke-width="0.8" />

    <!-- Cyber Visor / Blindfold Band -->
    <path d="M 158 212 L 262 212 L 256 236 L 164 236 Z" fill="#06090f" stroke="#1f6feb" stroke-width="1.3" />
    <!-- Glowing Visor Slit & Digital Eyes -->
    <g filter="url(#cyanGlow)" class="pulse">
      <path d="M 172 222 L 202 225 L 198 229 L 174 227 Z" fill="url(#visorGrad)" />
      <path d="M 248 222 L 218 225 L 222 229 L 246 227 Z" fill="url(#visorGrad)" />
    </g>

    <!-- Subtle Nose & Confident Half-Smile -->
    <path d="M 210 242 L 207 258 L 213 260" stroke="#58a6ff" stroke-width="1" stroke-linecap="round" opacity="0.7" />
    <path d="M 196 274 Q 210 280 225 272" stroke="#c9d1d9" stroke-width="1.4" stroke-linecap="round" />

    <!-- Floating Code Particles -->
    <text x="58" y="210" class="hud">&lt;/&gt;</text>
    <text x="332" y="265" class="hud">{ }</text>
    <text x="64" y="315" class="hud">01</text>
    <text x="336" y="185" class="hud">AI</text>

    <!-- Subtle Laser Scan Line -->
    <line x1="25" y1="0" x2="395" y2="0" stroke="#00f0ff" stroke-width="1" class="scan-line" />
  </g>

  <line x1="20" y1="418" x2="400" y2="418" stroke="#1f6feb" stroke-width="0.8" opacity="0.5" />
  <text x="45" y="438" class="sub reveal d15">LOC: Guntur, India | B.Tech CSE</text>

  <!-- Right Panel: Terminal Info (Sequential Ascending Reveal) -->
  <rect x="420" y="60" width="460" height="395" rx="8" class="panel" />
  <text x="435" y="82" class="header-text">SYSTEM.INFO</text>
  <line x1="420" y1="92" x2="880" y2="92" stroke="#1f6feb" stroke-width="1" />

  <!-- Step 1: Command Execution -->
  <g class="reveal d1">
    <text x="435" y="116" class="prompt">hemanth@github:~$ ./profile.sh</text>
  </g>

  <!-- Step 2-6: About Section (Line by Line) -->
  <g class="reveal d2">
    <text x="435" y="142" class="key">&gt; Name .......</text>
    <text x="555" y="142" class="val">B. Hemanth Sai Kumar</text>
  </g>

  <g class="reveal d3">
    <text x="435" y="162" class="key">&gt; Role .......</text>
    <text x="555" y="162" class="val">Software &amp; Design Engineer</text>
  </g>

  <g class="reveal d4">
    <text x="435" y="182" class="key">&gt; Stack ......</text>
    <text x="555" y="182" class="val">Python, Java, C, JS, SQL, HTML/CSS</text>
  </g>

  <g class="reveal d5">
    <text x="435" y="202" class="key">&gt; Focus ......</text>
    <text x="555" y="202" class="val">AI Parsing, Full-Stack &amp; CV</text>
  </g>

  <g class="reveal d6">
    <text x="435" y="222" class="key">&gt; Status .....</text>
    <text x="555" y="222" class="val">Open for SWE / Web roles</text>
  </g>

  <!-- Step 7-11: Projects Section (Line by Line) -->
  <g class="reveal d7">
    <text x="435" y="254" class="key">&gt; Featured Projects</text>
  </g>
  <g class="reveal d8">
    <text x="448" y="274" class="val">• PlacePro AI ATS  - AI Resume &amp; ATS Scanner</text>
  </g>
  <g class="reveal d9">
    <text x="448" y="294" class="val">• Blood Donor Net  - Emergency Donor Matching</text>
  </g>
  <g class="reveal d10">
    <text x="448" y="314" class="val">• Orbital          - Interactive Physics Sim</text>
  </g>
  <g class="reveal d11">
    <text x="448" y="334" class="val">• HSK-B50          - DSA Archive &amp; GH Pages</text>
  </g>

  <!-- Step 12-14: Links & Contact Section -->
  <g class="reveal d12">
    <text x="435" y="366" class="key">&gt; Links &amp; Contact</text>
  </g>
  <g class="reveal d13">
    <text x="448" y="386" class="val">• GitHub    : github.com/4B50-jpg</text>
  </g>
  <g class="reveal d14">
    <text x="448" y="406" class="val">• Portfolio : 4b50-jpg.github.io</text>
  </g>

  <!-- Step 15: Bottom Prompt + Blinking Cursor -->
  <g class="reveal d15">
    <text x="435" y="438" class="prompt">hemanth@github:~$ </text>
    <rect x="582" y="426" width="8" height="15" class="cursor" />
  </g>
</svg>

</body>
</html>
