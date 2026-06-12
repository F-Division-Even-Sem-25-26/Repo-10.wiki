<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Web Portal Controlled Comb Cleaning Machine</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;600&family=Inter:wght@300;400;500;600&display=swap');

    :root {
      --bg: #0f1117;
      --surface: #171c27;
      --border: #252c3d;
      --accent: #3b82f6;
      --accent-soft: rgba(59,130,246,0.12);
      --green: #22c55e;
      --red: #ef4444;
      --text-primary: #e8ecf4;
      --text-secondary: #8892a4;
      --text-muted: #4a5568;
      --mono: 'IBM Plex Mono', monospace;
      --sans: 'Inter', sans-serif;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--bg);
      color: var(--text-primary);
      font-family: var(--sans);
      font-size: 15px;
      line-height: 1.7;
    }

    /* ── HERO ── */
    .hero {
      border-bottom: 1px solid var(--border);
      padding: 64px 40px 48px;
      max-width: 900px;
      margin: 0 auto;
    }

    .hero-eyebrow {
      font-family: var(--mono);
      font-size: 11px;
      letter-spacing: 0.12em;
      color: var(--accent);
      text-transform: uppercase;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-size: clamp(26px, 4vw, 42px);
      font-weight: 600;
      line-height: 1.2;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      max-width: 680px;
    }

    .hero h1 span {
      color: var(--accent);
    }

    .hero-desc {
      margin-top: 20px;
      color: var(--text-secondary);
      max-width: 580px;
      font-weight: 300;
    }

    /* LED status bar */
    .led-bar {
      display: flex;
      gap: 24px;
      margin-top: 36px;
      flex-wrap: wrap;
    }

    .led-item {
      display: flex;
      align-items: center;
      gap: 10px;
      font-family: var(--mono);
      font-size: 12px;
      color: var(--text-secondary);
    }

    .led {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .led-red   { background: #ef4444; box-shadow: 0 0 8px #ef4444; }
    .led-blue  { background: #60a5fa; box-shadow: 0 0 8px #60a5fa; animation: blink 1.2s ease-in-out infinite; }
    .led-green { background: #22c55e; box-shadow: 0 0 8px #22c55e; }

    @keyframes blink {
      0%, 100% { opacity: 1; }
      50%       { opacity: 0.2; }
    }

    /* ── LAYOUT ── */
    .page {
      max-width: 900px;
      margin: 0 auto;
      padding: 0 40px 80px;
    }

    /* ── SECTION ── */
    .section {
      padding: 48px 0 0;
      border-top: 1px solid var(--border);
      margin-top: 48px;
    }

    .section:first-child { margin-top: 40px; }

    .section-label {
      font-family: var(--mono);
      font-size: 10px;
      letter-spacing: 0.14em;
      color: var(--text-muted);
      text-transform: uppercase;
      margin-bottom: 10px;
    }

    .section h2 {
      font-size: 20px;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: 20px;
      letter-spacing: -0.01em;
    }

    p { color: var(--text-secondary); margin-bottom: 14px; }
    p:last-child { margin-bottom: 0; }

    /* ── PROBLEM VERSIONS ── */
    .version-stack {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .version-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 18px 22px;
    }

    .version-card .v-label {
      font-family: var(--mono);
      font-size: 10px;
      color: var(--text-muted);
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 8px;
    }

    .version-card p {
      font-size: 14px;
      color: var(--text-secondary);
      margin: 0;
    }

    .version-card.final {
      border-color: var(--accent);
      background: var(--accent-soft);
    }

    .version-card.final .v-label { color: var(--accent); }
    .version-card.final p { color: var(--text-primary); font-weight: 500; }

    /* ── NEED + CUSTOMER REQ ── */
    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    @media (max-width: 620px) { .two-col { grid-template-columns: 1fr; } }

    .info-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 20px;
    }

    .info-card h3 {
      font-size: 13px;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: 14px;
      letter-spacing: 0.01em;
    }

    .info-card ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .info-card ul li {
      font-size: 13px;
      color: var(--text-secondary);
      padding-left: 16px;
      position: relative;
    }

    .info-card ul li::before {
      content: '—';
      position: absolute;
      left: 0;
      color: var(--text-muted);
      font-size: 11px;
    }

    /* ── ENGINEERING CHARACTERISTICS TABLE ── */
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    thead tr {
      border-bottom: 1px solid var(--border);
    }

    th {
      font-family: var(--mono);
      font-size: 10px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-muted);
      padding: 10px 14px;
      text-align: left;
    }

    td {
      padding: 11px 14px;
      color: var(--text-secondary);
      border-bottom: 1px solid var(--border);
    }

    tr:last-child td { border-bottom: none; }

    tbody tr:hover td { color: var(--text-primary); background: var(--surface); }

    /* ── CONCEPTS ── */
    .concept-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    @media (max-width: 620px) { .concept-grid { grid-template-columns: 1fr; } }

    .concept-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 20px;
    }

    .concept-card.selected {
      border-color: var(--accent);
      grid-column: 1 / -1;
      background: var(--accent-soft);
    }

    .concept-card .c-num {
      font-family: var(--mono);
      font-size: 10px;
      color: var(--text-muted);
      letter-spacing: 0.1em;
      margin-bottom: 6px;
    }

    .concept-card.selected .c-num { color: var(--accent); }

    .concept-card h3 {
      font-size: 14px;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: 8px;
    }

    .concept-card p {
      font-size: 13px;
      margin: 0;
      color: var(--text-secondary);
    }

    .selected-badge {
      display: inline-block;
      font-family: var(--mono);
      font-size: 10px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--accent);
      border: 1px solid var(--accent);
      border-radius: 3px;
      padding: 2px 8px;
      margin-bottom: 10px;
    }

    /* ── FUNCTIONS ── */
    .function-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .fn-row {
      display: flex;
      gap: 16px;
      align-items: flex-start;
      padding: 14px 16px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 6px;
    }

    .fn-index {
      font-family: var(--mono);
      font-size: 11px;
      color: var(--accent);
      flex-shrink: 0;
      padding-top: 2px;
    }

    .fn-text {
      font-size: 14px;
      color: var(--text-secondary);
    }

    /* ── CONSTRAINTS ── */
    .constraint-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 12px;
    }

    .constraint-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 16px;
    }

    .constraint-card .c-title {
      font-family: var(--mono);
      font-size: 10px;
      color: var(--accent);
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 6px;
    }

    .constraint-card .c-val {
      font-size: 14px;
      color: var(--text-primary);
      font-weight: 500;
    }

    .constraint-card .c-desc {
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 4px;
    }

    /* ── EXPECTED OUTCOME ── */
    .outcome-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 3px solid var(--green);
      border-radius: 6px;
      padding: 22px 24px;
    }

    .outcome-box p { font-size: 14px; }
  </style>
</head>
<body>

  <!-- HERO -->
  <div class="hero">
    <div class="hero-eyebrow">Engineering Design Project</div>
    <h1>Web Portal Controlled<br/><span>Comb Cleaning Machine</span></h1>
    <p class="hero-desc">
      A semi-automatic machine that removes hair, dust, and oil from combs using dual counter-rotating brushes driven by a lead screw mechanism — operated remotely through a web portal.
    </p>
    <div class="led-bar">
      <div class="led-item"><div class="led led-red"></div> Power ON</div>
      <div class="led-item"><div class="led led-blue"></div> Cleaning in Progress</div>
      <div class="led-item"><div class="led led-green"></div> Cleaning Finished</div>
    </div>
  </div>

  <div class="page">

    <!-- PROBLEM DEFINITION -->
    <div class="section">
      <div class="section-label">Section 01</div>
      <h2>Problem Definition</h2>
      <div class="version-stack">
        <div class="version-card">
          <div class="v-label">Version 1 — Core Function</div>
          <p>Design and develop a semi-automatic comb cleaning machine that removes hair, dust, and oil from combs. The machine should be user-friendly and suitable for household or small-scale use.</p>
        </div>
        <div class="version-card">
          <div class="v-label">Version 2 — Functions</div>
          <p>The machine shall clean combs by removing hair, dust, oil, and other dirt. It shall include a dry-cleaning process to remove loose particles after cleaning. An indicator system shall show when the cleaning process starts and ends. The machine shall be easy to use and require less manual effort from the user.</p>
        </div>
        <div class="version-card">
          <div class="v-label">Version 3 — Constraints</div>
          <p>The machine should be able to clean combs with lengths ranging from 9 cm to 20 cm and widths ranging from 2.5 cm to 5 cm. The overall dimensions of the machine should not exceed 1.5 ft × 1.5 ft × 1.5 ft. The total fabrication cost should be limited to ₹2500.</p>
        </div>
        <div class="version-card final">
          <div class="v-label">Final Statement</div>
          <p>Design and develop a semi-automatic comb cleaning machine that removes hair, dust, and oil from combs. The machine shall include a dry-cleaning process and an indicator system for the start and end of the cleaning cycle. It should clean combs of 9–20 cm length and 2.5–5 cm width, fit within 1.5 ft × 1.5 ft × 1.5 ft, and have a fabrication cost of less than ₹2500.</p>
        </div>
      </div>
    </div>

    <!-- NEED + CUSTOMER REQUIREMENTS -->
    <div class="section">
      <div class="section-label">Section 02</div>
      <h2>Need Statement &amp; Customer Requirements</h2>
      <div class="two-col">
        <div class="info-card">
          <h3>Need Statement</h3>
          <p style="font-size:13px;">There is a need for a comb cleaning system that removes hair, dust, and oil with minimal user effort. The system should be compact, low-cost, operable via a web portal, and provide clear status feedback through an LED indicator system.</p>
        </div>
        <div class="info-card">
          <h3>Customer Requirements</h3>
          <ul>
            <li>Easy operation</li>
            <li>Remote control via web portal</li>
            <li>Effective hair, dust, and oil removal</li>
            <li>LED-based status indicators</li>
            <li>Compact design (within 1.5 ft cube)</li>
            <li>Low maintenance</li>
            <li>Fabrication cost under ₹2500</li>
            <li>Handles combs 9–20 cm length</li>
            <li>Low power consumption</li>
          </ul>
        </div>
      </div>
    </div>

    <!-- ENGINEERING CHARACTERISTICS -->
    <div class="section">
      <div class="section-label">Section 03</div>
      <h2>Engineering Characteristics</h2>
      <table>
        <thead>
          <tr>
            <th>Customer Requirement</th>
            <th>Engineering Characteristic</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Remote operation</td><td>ESP32 Wi-Fi web portal control</td></tr>
          <tr><td>Effective cleaning</td><td>Dual counter-rotating brush mechanism</td></tr>
          <tr><td>Comb traversal</td><td>Lead screw driven clamp mechanism</td></tr>
          <tr><td>Status feedback</td><td>RGB LED indicator system (Red / Blue / Green)</td></tr>
          <tr><td>Size constraint</td><td>Compact frame ≤ 1.5 ft × 1.5 ft × 1.5 ft</td></tr>
          <tr><td>Comb compatibility</td><td>Adjustable clamp for 9–20 cm × 2.5–5 cm combs</td></tr>
          <tr><td>Low power consumption</td><td>Efficient DC motor and stepper motor selection</td></tr>
          <tr><td>Cost constraint</td><td>Component selection within ₹2500 budget</td></tr>
        </tbody>
      </table>
    </div>

    <!-- FUNCTIONS -->
    <div class="section">
      <div class="section-label">Section 04</div>
      <h2>Functions of the Product</h2>
      <div class="function-list">
        <div class="fn-row"><div class="fn-index">F01</div><div class="fn-text">Hold the comb securely using an adjustable clamp compatible with combs of 9–20 cm length and 2.5–5 cm width.</div></div>
        <div class="fn-row"><div class="fn-index">F02</div><div class="fn-text">Move the clamp (with comb) linearly forward and backward through the brush zone using a lead screw mechanism.</div></div>
        <div class="fn-row"><div class="fn-index">F03</div><div class="fn-text">Rotate two counter-rotating cleaning brushes using DC motors to remove hair, dust, and oil from comb teeth.</div></div>
        <div class="fn-row"><div class="fn-index">F04</div><div class="fn-text">Perform a dry-cleaning pass to remove loose particles remaining on the comb after the wet/brush cleaning stage.</div></div>
        <div class="fn-row"><div class="fn-index">F05</div><div class="fn-text">Indicate machine status via LEDs: Red for power ON, blinking Blue for cleaning in progress, Green for cleaning complete.</div></div>
        <div class="fn-row"><div class="fn-index">F06</div><div class="fn-text">Allow remote start, stop, and monitoring of the cleaning cycle through a web portal interface.</div></div>
      </div>
    </div>

    <!-- CONCEPTS -->
    <div class="section">
      <div class="section-label">Section 05</div>
      <h2>Concept Generation &amp; Selection</h2>
      <div class="concept-grid">
        <div class="concept-card">
          <div class="c-num">CONCEPT 1</div>
          <h3>ManualScrub Basic System</h3>
          <p>A fully manual comb cleaning device using fixed bristle brushes. The user drags the comb through the brush channel by hand. Simple and low-cost but requires full manual effort and provides no automation or feedback.</p>
        </div>
        <div class="concept-card">
          <div class="c-num">CONCEPT 2</div>
          <h3>HydroBrush Wet-Clean System</h3>
          <p>A semi-automatic system combining rotating brushes with a water-assisted mechanism. Effective against oil and sticky dirt but adds complexity due to waterproofing requirements, drainage design, and drying steps.</p>
        </div>
        <div class="concept-card">
          <div class="c-num">CONCEPT 3</div>
          <h3>UltraClean Sonic System</h3>
          <p>An ultrasonic cleaning machine that uses high-frequency vibrations in a liquid medium to dislodge dirt from comb teeth. Highly effective but significantly more expensive and complex to fabricate within budget constraints.</p>
        </div>
        <div class="concept-card">
          <div class="c-num">CONCEPT 4</div>
          <h3>RackDrive Brush System</h3>
          <p>A semi-automatic system using a rack and pinion mechanism to move the comb clamp linearly through rotating brushes. Functional but offers less precise and smoother traversal control compared to a lead screw mechanism.</p>
        </div>
        <div class="concept-card selected">
          <div class="selected-badge">✓ Selected Concept</div>
          <div class="c-num">CONCEPT 5</div>
          <h3>LeadScrew Web-Portal Cleaning System</h3>
          <p>A semi-automatic comb cleaning machine featuring an adjustable clamp driven by a lead screw for smooth, controlled linear traversal through dual counter-rotating DC-motor brushes. An ESP32 microcontroller enables web portal-based remote operation. An RGB LED system provides real-time cleaning status feedback (Red: ON, Blinking Blue: cleaning, Green: done). Selected for its precise traversal, effective dual-brush cleaning, clear status feedback, and remote operability within the ₹2500 budget.</p>
        </div>
      </div>
    </div>

    <!-- CONSTRAINTS -->
    <div class="section">
      <div class="section-label">Section 06</div>
      <h2>Constraints</h2>
      <div class="constraint-grid">
        <div class="constraint-card">
          <div class="c-title">Budget</div>
          <div class="c-val">≤ ₹2500</div>
          <div class="c-desc">Total fabrication cost</div>
        </div>
        <div class="constraint-card">
          <div class="c-title">Machine Size</div>
          <div class="c-val">1.5 × 1.5 × 1.5 ft</div>
          <div class="c-desc">Maximum overall dimensions</div>
        </div>
        <div class="constraint-card">
          <div class="c-title">Comb Length</div>
          <div class="c-val">9 cm – 20 cm</div>
          <div class="c-desc">Supported comb lengths</div>
        </div>
        <div class="constraint-card">
          <div class="c-title">Comb Width</div>
          <div class="c-val">2.5 cm – 5 cm</div>
          <div class="c-desc">Supported comb widths</div>
        </div>
        <div class="constraint-card">
          <div class="c-title">Timeline</div>
          <div class="c-val">3 Months</div>
          <div class="c-desc">Available fabrication time</div>
        </div>
        <div class="constraint-card">
          <div class="c-title">Components</div>
          <div class="c-val">Locally Available</div>
          <div class="c-desc">Off-the-shelf parts only</div>
        </div>
      </div>
    </div>

    <!-- EXPECTED OUTCOME -->
    <div class="section">
      <div class="section-label">Section 07</div>
      <h2>Expected Outcome</h2>
      <div class="outcome-box">
        <p>A Web Portal Controlled Comb Cleaning Machine that enables users to clean combs remotely through a web interface. The machine uses an adjustable clamp driven by a lead screw to pass the comb through dual counter-rotating brushes, removing hair, dust, and oil effectively. An LED indicator system communicates real-time machine status. The system is designed to reduce manual cleaning effort, provide reliable performance within the specified comb size range, and be fabricated within a ₹2500 budget.</p>
      </div>
    </div>

  </div>
</body>
</html>