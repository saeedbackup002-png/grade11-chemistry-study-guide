[grade11_chemistry_study_guide(1)(2).html](https://github.com/user-attachments/files/28803952/grade11_chemistry_study_guide.1.2.html)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Grade 11 Chemistry – Complete Study Guide</title>
<style>
  :root {
    --blue: #1a56db; --blue-light: #e8f0fe; --blue-mid: #3b82f6;
    --teal: #0f766e; --teal-light: #e6f7f5;
    --purple: #7c3aed; --purple-light: #f0ebff;
    --amber: #b45309; --amber-light: #fef3c7;
    --red: #b91c1c; --red-light: #fee2e2;
    --green: #15803d; --green-light: #dcfce7;
    --gray: #374151; --gray-light: #f3f4f6; --gray-mid: #6b7280;
    --border: #e5e7eb; --text: #111827; --bg: #ffffff;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Segoe UI', Arial, sans-serif; color: var(--text); background: #f9fafb; font-size: 15px; line-height: 1.7; }
  
  /* NAV */
  nav { background: var(--blue); color: #fff; padding: 0; position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 8px rgba(0,0,0,0.15); }
  nav .nav-title { padding: 14px 24px; font-size: 18px; font-weight: 700; border-bottom: 1px solid rgba(255,255,255,0.2); }
  nav .nav-links { display: flex; flex-wrap: wrap; gap: 2px; padding: 8px 16px; }
  nav a { color: rgba(255,255,255,0.85); text-decoration: none; padding: 5px 12px; border-radius: 6px; font-size: 13px; font-weight: 500; transition: background 0.15s; }
  nav a:hover { background: rgba(255,255,255,0.2); color: #fff; }

  /* LAYOUT */
  .container { max-width: 900px; margin: 0 auto; padding: 24px 20px 60px; }
  
  /* HERO */
  .hero { background: linear-gradient(135deg, #1a56db 0%, #7c3aed 100%); color: #fff; border-radius: 16px; padding: 40px 36px; margin-bottom: 36px; }
  .hero h1 { font-size: 30px; font-weight: 800; margin-bottom: 8px; }
  .hero p { font-size: 16px; opacity: 0.9; }
  .hero .badges { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 16px; }
  .badge { background: rgba(255,255,255,0.2); border: 1px solid rgba(255,255,255,0.3); border-radius: 20px; padding: 4px 14px; font-size: 12px; font-weight: 600; }

  /* SECTIONS */
  .section { background: #fff; border-radius: 14px; border: 1px solid var(--border); margin-bottom: 28px; overflow: hidden; }
  .section-header { padding: 18px 24px; display: flex; align-items: center; gap: 14px; cursor: pointer; user-select: none; }
  .section-header:hover { background: var(--gray-light); }
  .section-icon { width: 40px; height: 40px; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
  .section-title { font-size: 18px; font-weight: 700; }
  .section-sub { font-size: 13px; color: var(--gray-mid); margin-top: 2px; }
  .section-chevron { margin-left: auto; font-size: 18px; transition: transform 0.2s; }
  .section-body { padding: 4px 24px 24px; display: block; }
  .section-body.collapsed { display: none; }

  /* CONTENT BLOCKS */
  h2 { font-size: 17px; font-weight: 700; color: var(--blue); margin: 20px 0 10px; padding-bottom: 6px; border-bottom: 2px solid var(--blue-light); }
  h3 { font-size: 15px; font-weight: 700; color: var(--gray); margin: 16px 0 8px; }
  p { margin: 8px 0; }
  ul, ol { margin: 8px 0 8px 22px; }
  li { margin: 5px 0; }

  /* DEFINITION BOX */
  .def { background: var(--blue-light); border-left: 4px solid var(--blue); border-radius: 0 10px 10px 0; padding: 14px 18px; margin: 12px 0; }
  .def .def-label { font-size: 11px; font-weight: 700; color: var(--blue); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 4px; }
  .def .def-text { font-size: 14px; color: #1e3a8a; font-weight: 500; }

  /* THEOREM / RULE */
  .theorem { background: var(--purple-light); border-left: 4px solid var(--purple); border-radius: 0 10px 10px 0; padding: 14px 18px; margin: 12px 0; }
  .theorem .t-label { font-size: 11px; font-weight: 700; color: var(--purple); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 4px; }
  .theorem .t-text { font-size: 14px; color: #4c1d95; }

  /* FORMULA BOX */
  .formula-box { background: #1e1e2e; color: #e2e8f0; border-radius: 10px; padding: 16px 20px; margin: 12px 0; font-family: 'Courier New', monospace; font-size: 14px; }
  .formula-box .f-label { font-size: 11px; color: #94a3b8; font-family: 'Segoe UI', Arial, sans-serif; margin-bottom: 8px; text-transform: uppercase; letter-spacing: 0.05em; }
  .formula-box .f-main { font-size: 17px; color: #7dd3fc; font-weight: 700; margin-bottom: 6px; }
  .formula-box .f-sub { font-size: 13px; color: #94a3b8; }

  /* EXAMPLE BOX */
  .example { background: var(--green-light); border: 1px solid #86efac; border-radius: 10px; padding: 14px 18px; margin: 12px 0; }
  .example .ex-label { font-size: 11px; font-weight: 700; color: var(--green); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 6px; }
  .example .ex-text { font-size: 14px; color: #14532d; }

  /* WARNING / NOTE */
  .note { background: var(--amber-light); border-left: 4px solid #f59e0b; border-radius: 0 10px 10px 0; padding: 12px 16px; margin: 10px 0; font-size: 14px; color: #78350f; }
  .note::before { content: "⚠ "; font-weight: 700; }

  /* DIAGRAM */
  .diagram-wrap { background: var(--gray-light); border: 1px solid var(--border); border-radius: 10px; padding: 20px; margin: 14px 0; text-align: center; }
  .diagram-caption { font-size: 12px; color: var(--gray-mid); margin-top: 10px; font-style: italic; }
  svg text { font-family: 'Segoe UI', Arial, sans-serif; }

  /* TABLE */
  .tbl-wrap { overflow-x: auto; margin: 14px 0; border-radius: 10px; border: 1px solid var(--border); }
  table { width: 100%; border-collapse: collapse; font-size: 13px; }
  thead tr { background: var(--blue); color: #fff; }
  thead th { padding: 10px 14px; text-align: left; font-weight: 600; }
  tbody tr:nth-child(even) { background: var(--gray-light); }
  tbody td { padding: 9px 14px; border-top: 1px solid var(--border); }

  /* PROOF */
  .proof { background: #fff; border: 1px solid var(--border); border-radius: 10px; padding: 16px 20px; margin: 12px 0; }
  .proof-header { font-size: 13px; font-weight: 700; color: var(--teal); text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 10px; display: flex; align-items: center; gap: 8px; }
  .proof-step { display: flex; gap: 12px; margin: 6px 0; font-size: 14px; }
  .proof-step .step-num { background: var(--teal); color: #fff; border-radius: 50%; width: 22px; height: 22px; display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; flex-shrink: 0; margin-top: 2px; }
  .proof-step .step-text { color: var(--text); }
  .qed { text-align: right; font-weight: 700; color: var(--teal); font-size: 15px; margin-top: 8px; }

  /* GRID */
  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin: 12px 0; }
  @media(max-width:600px){ .grid2 { grid-template-columns: 1fr; } }

  /* SUMMARY CARD */
  .summary-card { background: var(--gray-light); border-radius: 10px; padding: 14px 18px; font-size: 13px; }
  .summary-card .sc-title { font-weight: 700; margin-bottom: 8px; font-size: 14px; }

  /* MEMORY AID */
  .memory { background: linear-gradient(135deg, #fef3c7, #fde68a); border-radius: 10px; padding: 14px 18px; margin: 12px 0; }
  .memory .m-label { font-size: 11px; font-weight: 700; color: #92400e; text-transform: uppercase; margin-bottom: 6px; }
  .memory .m-text { font-size: 14px; color: #78350f; font-weight: 500; }

  /* BACK TO TOP */
  .back-top { display: block; text-align: center; margin: 30px 0 0; }
  .back-top a { color: var(--blue); text-decoration: none; font-size: 13px; font-weight: 600; }

  /* PRINT */
  @media print {
    nav { position: static; }
    .section-body.collapsed { display: block !important; }
    .section-chevron { display: none; }
  }
</style>
</head>
<body>

<nav>
  <div class="nav-title">📗 Grade 11 Chemistry — Complete Study Guide</div>
  <div class="nav-links">
    <a href="#s1">1. Bonding</a>
    <a href="#s2">2. Lewis Structures</a>
    <a href="#s3">3. Molecular Shapes</a>
    <a href="#s4">4. Intermolecular Forces</a>
    <a href="#s5">5. Properties</a>
    <a href="#s6">6. Electronegativity</a>
    <a href="#s7">Quick Reference</a>
  </div>
</nav>

<div class="container">

<div class="hero">
  <h1>Grade 11 Physical Sciences: Chemistry</h1>
  <p>Complete study guide with definitions, theorems, proofs, diagrams and formulas — Paper 2 (Chemistry)</p>
  <div class="badges">
    <span class="badge">Bonding</span>
    <span class="badge">Molecular Structure</span>
    <span class="badge">Intermolecular Forces</span>
    <span class="badge">Electronegativity</span>
    <span class="badge">Properties of Substances</span>
  </div>
</div>

<!-- ============================================================ -->
<!-- SECTION 1: CHEMICAL BONDING -->
<!-- ============================================================ -->
<div class="section" id="s1">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-icon" style="background:#e8f0fe">🔗</div>
    <div>
      <div class="section-title">1. Chemical Bonding</div>
      <div class="section-sub">Covalent · Ionic · Dative · Polar bonds · Bond length · Bond energy</div>
    </div>
    <div class="section-chevron">▼</div>
  </div>
  <div class="section-body">

    <h2>1.1 What is a Chemical Bond?</h2>
    <div class="def">
      <div class="def-label">Definition</div>
      <div class="def-text">A chemical bond is a mutual attraction between two atoms resulting from the simultaneous attraction of their nuclei and outer electrons.</div>
    </div>
    <p>Bonds form because the bonded state has <strong>lower potential energy</strong> than the separated atoms — the system becomes more stable.</p>

    <h2>1.2 Types of Chemical Bonds</h2>

    <h3>A. Covalent Bond</h3>
    <div class="def">
      <div class="def-label">Definition</div>
      <div class="def-text">A covalent bond is formed by the sharing of one or more pairs of electrons between two non-metal atoms.</div>
    </div>
    <div class="grid2">
      <div class="summary-card">
        <div class="sc-title">Non-polar covalent</div>
        Electronegativity difference = 0 (or very small, &lt;0.4)<br>
        Electrons shared equally.<br>
        <em>Example: H₂, Cl₂, N₂, O₂</em>
      </div>
      <div class="summary-card">
        <div class="sc-title">Polar covalent</div>
        Electronegativity difference = 0.4 – 2.0<br>
        Electrons shared unequally; partial charges form (δ+ and δ−).<br>
        <em>Example: HCl, H₂O, NH₃, HF</em>
      </div>
    </div>
    <div class="example">
      <div class="ex-label">Bond Type Classification Rules</div>
      <div class="ex-text">
        Δ electronegativity &lt; 0.4 → Non-polar covalent<br>
        Δ electronegativity 0.4–2.0 → Polar covalent<br>
        Δ electronegativity &gt; 2.0 → Ionic bond
      </div>
    </div>

    <h3>B. Ionic Bond</h3>
    <div class="def">
      <div class="def-label">Definition</div>
      <div class="def-text">An ionic bond is formed by the complete transfer of one or more electrons from a metal atom to a non-metal atom, resulting in oppositely charged ions that attract each other electrostatically.</div>
    </div>
    <div class="example">
      <div class="ex-label">Example: Formation of NaCl</div>
      <div class="ex-text">Na (2,8,1) → Na⁺ (2,8) + e⁻ &nbsp;&nbsp; [sodium loses 1 electron]<br>
      Cl (2,8,7) + e⁻ → Cl⁻ (2,8,8) &nbsp;&nbsp; [chlorine gains 1 electron]<br>
      Na⁺ + Cl⁻ → NaCl &nbsp;&nbsp; [ionic bond by electrostatic attraction]</div>
    </div>

    <h3>C. Dative (Coordinate) Covalent Bond</h3>
    <div class="def">
      <div class="def-label">Definition</div>
      <div class="def-text">A dative covalent bond is a covalent bond in which BOTH electrons in the shared pair are donated by ONE atom only. The donor atom must have a lone pair; the acceptor atom must have an empty valence orbital.</div>
    </div>
    <div class="theorem">
      <div class="t-label">Two Conditions for Dative Bond Formation</div>
      <div class="t-text">
        1. One atom must have a lone pair of electrons (the donor).<br>
        2. The other atom must have an empty valence shell/orbital (the acceptor).
      </div>
    </div>
    <div class="example">
      <div class="ex-label">Example: Formation of H₃O⁺ (Hydronium ion)</div>
      <div class="ex-text">H₂O donates a lone pair → H⁺ (empty 1s orbital)<br>
      H₂O: &nbsp; H−Ö−H &nbsp; + &nbsp; H⁺ &nbsp; → &nbsp; [H−Ö−H]⁺ with a dative bond to the 4th H<br>
      The O in water has 2 lone pairs; H⁺ has an empty shell → dative bond forms.</div>
    </div>

    <!-- BOND ENERGY / LENGTH DIAGRAM -->
    <h2>1.3 Bond Energy and Bond Length</h2>
    <div class="def">
      <div class="def-label">Definition — Bond Energy</div>
      <div class="def-text">The amount of energy required to break one mole of a particular bond in the gaseous state. Unit: kJ·mol⁻¹. The higher the bond energy, the stronger the bond.</div>
    </div>
    <div class="def">
      <div class="def-label">Definition — Bond Length</div>
      <div class="def-text">The average distance between the nuclei of two bonded atoms when the molecule is in its lowest energy (equilibrium) state. Unit: pm (picometres) or nm.</div>
    </div>

    <div class="diagram-wrap">
      <svg width="520" height="260" viewBox="0 0 520 260">
        <!-- Axes -->
        <line x1="60" y1="200" x2="480" y2="200" stroke="#374151" stroke-width="2"/>
        <line x1="60" y1="20" x2="60" y2="210" stroke="#374151" stroke-width="2"/>
        <!-- Arrow heads -->
        <polygon points="480,196 490,200 480,204" fill="#374151"/>
        <polygon points="56,20 60,10 64,20" fill="#374151"/>
        <!-- Axis labels -->
        <text x="270" y="240" text-anchor="middle" font-size="13" fill="#374151">Distance between nuclei →</text>
        <text x="20" y="120" text-anchor="middle" font-size="13" fill="#374151" transform="rotate(-90,20,120)">Potential Energy →</text>
        <!-- Zero line -->
        <line x1="60" y1="100" x2="480" y2="100" stroke="#6b7280" stroke-width="1" stroke-dasharray="6,4"/>
        <text x="50" y="104" text-anchor="end" font-size="12" fill="#6b7280">0</text>
        <!-- Energy curve -->
        <path d="M 80,30 C 100,28 130,60 170,90 C 200,110 230,130 270,135 C 310,137 360,133 420,132" stroke="#1a56db" stroke-width="2.5" fill="none"/>
        <!-- Min point -->
        <circle cx="260" cy="135" r="5" fill="#1a56db"/>
        <!-- Bond length arrow -->
        <line x1="60" y1="148" x2="260" y2="148" stroke="#0f766e" stroke-width="1.5" stroke-dasharray="4,3"/>
        <line x1="60" y1="143" x2="60" y2="153" stroke="#0f766e" stroke-width="1.5"/>
        <line x1="260" y1="143" x2="260" y2="153" stroke="#0f766e" stroke-width="1.5"/>
        <text x="160" y="163" text-anchor="middle" font-size="12" fill="#0f766e" font-weight="600">Bond length</text>
        <!-- Bond energy arrow -->
        <line x1="280" y1="100" x2="280" y2="135" stroke="#b91c1c" stroke-width="1.5" stroke-dasharray="4,3"/>
        <polygon points="276,100 280,90 284,100" fill="#b91c1c"/>
        <polygon points="276,135 280,143 284,135" fill="#b91c1c"/>
        <text x="340" y="120" font-size="12" fill="#b91c1c" font-weight="600">Bond energy</text>
        <!-- Labels for points -->
        <text x="90" y="65" font-size="11" fill="#b91c1c">Repulsion</text>
        <text x="350" y="128" font-size="11" fill="#6b7280">Stable (equilibrium)</text>
        <!-- Stable marker -->
        <line x1="260" y1="135" x2="260" y2="200" stroke="#1a56db" stroke-width="1" stroke-dasharray="4,3"/>
      </svg>
      <div class="diagram-caption">Fig 1.1 — Potential energy vs internuclear distance curve showing bond length and bond energy</div>
    </div>

    <div class="theorem">
      <div class="t-label">Relationship: Bond Length ↔ Bond Energy (Inverse Relationship)</div>
      <div class="t-text">
        As bond length <strong>decreases</strong>, bond energy <strong>increases</strong> (bond is stronger).<br>
        As the number of bonds between atoms increases (single → double → triple), the bond length decreases and bond energy increases.
      </div>
    </div>

    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Bond</th><th>Bond Length (pm)</th><th>Bond Energy (kJ·mol⁻¹)</th><th>Relative Strength</th></tr></thead>
        <tbody>
          <tr><td>C – C</td><td>154</td><td>348</td><td>Weakest</td></tr>
          <tr><td>C = C</td><td>134</td><td>614</td><td>Medium</td></tr>
          <tr><td>C ≡ C</td><td>120</td><td>839</td><td>Strongest</td></tr>
          <tr><td>O – H</td><td>96</td><td>463</td><td>Strong</td></tr>
          <tr><td>N – H</td><td>101</td><td>389</td><td>Medium</td></tr>
          <tr><td>H – H</td><td>74</td><td>436</td><td>Strong</td></tr>
        </tbody>
      </table>
    </div>

    <div class="proof">
      <div class="proof-header">📐 Proof: Why shorter bonds have higher energy</div>
      <div class="proof-step"><div class="step-num">1</div><div class="step-text">More bonds between the same two atoms means more electron density is shared between the nuclei.</div></div>
      <div class="proof-step"><div class="step-num">2</div><div class="step-text">Greater electron density between nuclei → stronger electrostatic attraction → nuclei are pulled closer together → shorter bond length.</div></div>
      <div class="proof-step"><div class="step-num">3</div><div class="step-text">Because the attraction is stronger, more energy is required to pull the nuclei apart → higher bond energy.</div></div>
      <div class="qed">∴ Shorter bond length = Higher bond energy ■</div>
    </div>

  </div>
</div>

<!-- ============================================================ -->
<!-- SECTION 2: LEWIS STRUCTURES -->
<!-- ============================================================ -->
<div class="section" id="s2">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-icon" style="background:#f0ebff">🔵</div>
    <div>
      <div class="section-title">2. Lewis Structures (Electron Dot Diagrams)</div>
      <div class="section-sub">Rules · Common molecules · Lone pairs · Formal charge</div>
    </div>
    <div class="section-chevron">▼</div>
  </div>
  <div class="section-body">

    <div class="def">
      <div class="def-label">Definition — Lone Pair</div>
      <div class="def-text">A lone pair (non-bonding pair) is a pair of electrons in the valence shell of an atom that is NOT shared with another atom.</div>
    </div>
    <div class="def">
      <div class="def-label">Definition — Valence Electrons</div>
      <div class="def-text">Valence electrons are the electrons in the outermost energy level of an atom that are available for bonding.</div>
    </div>

    <div class="theorem">
      <div class="t-label">Rules for Drawing Lewis Structures</div>
      <div class="t-text">
        1. Count the total valence electrons of ALL atoms in the molecule.<br>
        2. Place the least electronegative atom in the centre (except H, which is always terminal).<br>
        3. Connect all atoms with single bonds (use 2 electrons per bond).<br>
        4. Complete octets on all outer atoms first (except H: needs only 2).<br>
        5. Place any remaining electrons on the central atom.<br>
        6. If the central atom does not have an octet, form double or triple bonds by sharing lone pairs.
      </div>
    </div>

    <h2>2.1 Key Lewis Structures</h2>

    <div class="diagram-wrap">
      <svg width="520" height="340" viewBox="0 0 520 340">
        <!-- Title -->
        <text x="260" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="#1e3a8a">Common Lewis Structures</text>

        <!-- H2O -->
        <text x="80" y="55" text-anchor="middle" font-size="13" font-weight="700" fill="#374151">H₂O (Water)</text>
        <!-- O -->
        <rect x="60" y="68" width="40" height="30" rx="5" fill="#dbeafe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="80" y="88" text-anchor="middle" font-size="15" font-weight="700" fill="#1e40af">O</text>
        <!-- Lone pairs on O -->
        <ellipse cx="68" cy="62" rx="9" ry="5" fill="#1a56db" opacity="0.15" stroke="#1a56db" stroke-width="1"/>
        <text x="68" y="65" text-anchor="middle" font-size="10" fill="#1a56db">••</text>
        <ellipse cx="92" cy="62" rx="9" ry="5" fill="#1a56db" opacity="0.15" stroke="#1a56db" stroke-width="1"/>
        <text x="92" y="65" text-anchor="middle" font-size="10" fill="#1a56db">••</text>
        <!-- H left -->
        <rect x="20" y="100" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="33" y="118" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="46" y1="113" x2="60" y2="98" stroke="#374151" stroke-width="2"/>
        <!-- H right -->
        <rect x="94" y="100" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="107" y="118" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="94" y1="98" x2="100" y2="113" stroke="#374151" stroke-width="2"/>
        <text x="80" y="148" text-anchor="middle" font-size="11" fill="#6b7280">2 lone pairs, bent shape</text>

        <!-- NH3 -->
        <text x="260" y="55" text-anchor="middle" font-size="13" font-weight="700" fill="#374151">NH₃ (Ammonia)</text>
        <rect x="240" y="68" width="40" height="30" rx="5" fill="#faf0fe" stroke="#7c3aed" stroke-width="1.5"/>
        <text x="260" y="88" text-anchor="middle" font-size="15" font-weight="700" fill="#7c3aed">N</text>
        <text x="260" y="62" text-anchor="middle" font-size="11" fill="#7c3aed">•• (1 lone pair)</text>
        <!-- 3 H atoms -->
        <rect x="200" y="110" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="213" y="128" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="226" y1="123" x2="240" y2="98" stroke="#374151" stroke-width="2"/>
        <rect x="247" y="110" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="260" y="128" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="260" y1="110" x2="260" y2="98" stroke="#374151" stroke-width="2"/>
        <rect x="294" y="110" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="307" y="128" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="294" y1="123" x2="280" y2="98" stroke="#374151" stroke-width="2"/>
        <text x="260" y="148" text-anchor="middle" font-size="11" fill="#6b7280">1 lone pair, trigonal pyramidal</text>

        <!-- CO2 -->
        <text x="450" y="55" text-anchor="middle" font-size="13" font-weight="700" fill="#374151">CO₂ (Carbon dioxide)</text>
        <!-- O left -->
        <rect x="390" y="68" width="36" height="30" rx="5" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="408" y="88" text-anchor="middle" font-size="15" font-weight="700" fill="#b91c1c">O</text>
        <text x="392" y="62" font-size="10" fill="#b91c1c">••</text>
        <text x="392" y="103" font-size="10" fill="#b91c1c">••</text>
        <!-- C centre -->
        <rect x="432" y="68" width="36" height="30" rx="5" fill="#e8f0fe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="450" y="88" text-anchor="middle" font-size="15" font-weight="700" fill="#1a56db">C</text>
        <!-- O right -->
        <rect x="474" y="68" width="36" height="30" rx="5" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="492" y="88" text-anchor="middle" font-size="15" font-weight="700" fill="#b91c1c">O</text>
        <text x="496" y="62" font-size="10" fill="#b91c1c">••</text>
        <text x="496" y="103" font-size="10" fill="#b91c1c">••</text>
        <!-- Double bonds -->
        <line x1="426" y1="79" x2="432" y2="79" stroke="#374151" stroke-width="2"/>
        <line x1="426" y1="87" x2="432" y2="87" stroke="#374151" stroke-width="2"/>
        <line x1="468" y1="79" x2="474" y2="79" stroke="#374151" stroke-width="2"/>
        <line x1="468" y1="87" x2="474" y2="87" stroke="#374151" stroke-width="2"/>
        <text x="450" y="120" text-anchor="middle" font-size="11" fill="#6b7280">No lone pairs on C, linear</text>

        <!-- CH4 -->
        <text x="80" y="180" text-anchor="middle" font-size="13" font-weight="700" fill="#374151">CH₄ (Methane)</text>
        <rect x="60" y="192" width="40" height="30" rx="5" fill="#e8f0fe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="80" y="212" text-anchor="middle" font-size="15" font-weight="700" fill="#1a56db">C</text>
        <rect x="20" y="192" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="33" y="210" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="46" y1="205" x2="60" y2="207" stroke="#374151" stroke-width="2"/>
        <rect x="94" y="192" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="107" y="210" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="100" y1="207" x2="94" y2="205" stroke="#374151" stroke-width="2"/>
        <rect x="60" y="162" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="73" y="180" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="80" y1="188" x2="80" y2="192" stroke="#374151" stroke-width="2"/>
        <rect x="60" y="228" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="73" y="246" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="80" y1="222" x2="80" y2="228" stroke="#374151" stroke-width="2"/>
        <text x="80" y="270" text-anchor="middle" font-size="11" fill="#6b7280">No lone pairs on C, tetrahedral</text>

        <!-- HCl polar bond -->
        <text x="300" y="180" text-anchor="middle" font-size="13" font-weight="700" fill="#374151">HCl (Polar covalent)</text>
        <rect x="250" y="192" width="36" height="30" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="268" y="212" text-anchor="middle" font-size="15" font-weight="700" fill="#15803d">H</text>
        <rect x="314" y="192" width="36" height="30" rx="5" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="332" y="212" text-anchor="middle" font-size="15" font-weight="700" fill="#b91c1c">Cl</text>
        <line x1="286" y1="207" x2="314" y2="207" stroke="#374151" stroke-width="2.5"/>
        <text x="268" y="235" font-size="11" fill="#15803d">δ+</text>
        <text x="326" y="235" font-size="11" fill="#b91c1c">δ−</text>
        <!-- lone pairs on Cl -->
        <text x="356" y="197" font-size="10" fill="#b91c1c">••</text>
        <text x="356" y="213" font-size="10" fill="#b91c1c">••</text>
        <text x="336" y="185" font-size="10" fill="#b91c1c">••</text>
        <text x="300" y="260" text-anchor="middle" font-size="11" fill="#6b7280">Δ EN = 0.9 → polar, 3 lone pairs on Cl</text>

        <!-- NH4+ dative -->
        <text x="450" y="180" text-anchor="middle" font-size="13" font-weight="700" fill="#374151">NH₄⁺ (Dative bond)</text>
        <rect x="430" y="192" width="40" height="30" rx="5" fill="#faf0fe" stroke="#7c3aed" stroke-width="1.5"/>
        <text x="450" y="212" text-anchor="middle" font-size="15" font-weight="700" fill="#7c3aed">N</text>
        <rect x="390" y="192" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="403" y="210" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="416" y1="205" x2="430" y2="207" stroke="#374151" stroke-width="2"/>
        <rect x="484" y="192" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="497" y="210" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="470" y1="207" x2="484" y2="205" stroke="#374151" stroke-width="2"/>
        <rect x="430" y="162" width="26" height="26" rx="5" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="443" y="180" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d">H</text>
        <line x1="450" y1="188" x2="450" y2="192" stroke="#374151" stroke-width="2"/>
        <!-- 4th H dative arrow -->
        <rect x="430" y="228" width="26" height="26" rx="5" fill="#fff7ed" stroke="#b45309" stroke-width="2"/>
        <text x="443" y="246" text-anchor="middle" font-size="14" font-weight="700" fill="#b45309">H</text>
        <line x1="450" y1="222" x2="450" y2="228" stroke="#b45309" stroke-width="2" stroke-dasharray="4,2"/>
        <text x="470" y="244" font-size="10" fill="#b45309">←dative</text>
        <text x="450" y="275" text-anchor="middle" font-size="11" fill="#6b7280">4th bond is dative (from N lone pair)</text>
      </svg>
      <div class="diagram-caption">Fig 2.1 — Lewis structures of common molecules (dot-and-cross representation simplified)</div>
    </div>

    <div class="note">When drawing Lewis structures in an exam, always show lone pairs as dots (••) and ensure every non-hydrogen atom achieves an octet (8 electrons around it).</div>

  </div>
</div>

<!-- ============================================================ -->
<!-- SECTION 3: MOLECULAR SHAPES (VSEPR) -->
<!-- ============================================================ -->
<div class="section" id="s3">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-icon" style="background:#e6f7f5">📐</div>
    <div>
      <div class="section-title">3. Molecular Shapes — VSEPR Theory</div>
      <div class="section-sub">Linear · Bent · Trigonal planar · Tetrahedral · Trigonal pyramidal</div>
    </div>
    <div class="section-chevron">▼</div>
  </div>
  <div class="section-body">

    <div class="def">
      <div class="def-label">VSEPR Theory (Valence Shell Electron Pair Repulsion)</div>
      <div class="def-text">Electron pairs around a central atom repel each other and arrange themselves as far apart as possible to minimise repulsion. The shape of the molecule is determined by the positions of the bonding pairs (lone pairs influence the bond angle but are not counted in naming the shape).</div>
    </div>

    <div class="theorem">
      <div class="t-label">VSEPR Repulsion Order (strongest → weakest)</div>
      <div class="t-text">Lone pair–Lone pair &gt; Lone pair–Bonding pair &gt; Bonding pair–Bonding pair<br>
      ∴ Each lone pair on the central atom <strong>reduces</strong> the bond angle by approximately 2°.</div>
    </div>

    <div class="diagram-wrap">
      <svg width="520" height="320" viewBox="0 0 520 320">
        <text x="260" y="20" text-anchor="middle" font-size="14" font-weight="700" fill="#1e3a8a">Molecular Shapes — VSEPR</text>

        <!-- LINEAR (CO2) -->
        <text x="80" y="50" text-anchor="middle" font-size="12" font-weight="700" fill="#374151">Linear (180°)</text>
        <circle cx="50" cy="75" r="14" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="50" y="80" text-anchor="middle" font-size="11" font-weight="700" fill="#b91c1c">O</text>
        <line x1="64" y1="75" x2="74" y2="75" stroke="#374151" stroke-width="2"/>
        <line x1="64" y1="71" x2="74" y2="71" stroke="#374151" stroke-width="2"/>
        <circle cx="88" cy="75" r="14" fill="#e8f0fe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="88" y="80" text-anchor="middle" font-size="11" font-weight="700" fill="#1a56db">C</text>
        <line x1="102" y1="75" x2="112" y2="75" stroke="#374151" stroke-width="2"/>
        <line x1="102" y1="71" x2="112" y2="71" stroke="#374151" stroke-width="2"/>
        <circle cx="126" cy="75" r="14" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="126" y="80" text-anchor="middle" font-size="11" font-weight="700" fill="#b91c1c">O</text>
        <text x="88" y="102" text-anchor="middle" font-size="11" fill="#6b7280">CO₂: 2 bp, 0 lp</text>
        <text x="88" y="114" text-anchor="middle" font-size="11" fill="#0f766e" font-weight="600">Non-polar</text>

        <!-- BENT/ANGULAR (H2O) -->
        <text x="270" y="50" text-anchor="middle" font-size="12" font-weight="700" fill="#374151">Bent / Angular (≈104.5°)</text>
        <circle cx="270" cy="80" r="14" fill="#dbeafe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="270" y="85" text-anchor="middle" font-size="11" font-weight="700" fill="#1a56db">O</text>
        <text x="254" y="65" font-size="10" fill="#1a56db">••</text>
        <text x="278" y="65" font-size="10" fill="#1a56db">••</text>
        <circle cx="240" cy="106" r="12" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="240" y="111" text-anchor="middle" font-size="11" font-weight="700" fill="#15803d">H</text>
        <line x1="252" y1="102" x2="258" y2="91" stroke="#374151" stroke-width="2"/>
        <circle cx="300" cy="106" r="12" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="300" y="111" text-anchor="middle" font-size="11" font-weight="700" fill="#15803d">H</text>
        <line x1="288" y1="102" x2="282" y2="91" stroke="#374151" stroke-width="2"/>
        <text x="270" y="130" text-anchor="middle" font-size="11" fill="#6b7280">H₂O: 2 bp, 2 lp</text>
        <text x="270" y="142" text-anchor="middle" font-size="11" fill="#b91c1c" font-weight="600">Polar</text>

        <!-- TRIGONAL PLANAR (BF3) -->
        <text x="440" y="50" text-anchor="middle" font-size="12" font-weight="700" fill="#374151">Trigonal Planar (120°)</text>
        <circle cx="440" cy="80" r="14" fill="#e8f0fe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="440" y="85" text-anchor="middle" font-size="11" font-weight="700" fill="#1a56db">B</text>
        <circle cx="410" cy="105" r="12" fill="#fef3c7" stroke="#b45309" stroke-width="1.5"/>
        <text x="410" y="110" text-anchor="middle" font-size="11" font-weight="700" fill="#b45309">F</text>
        <line x1="422" y1="101" x2="428" y2="92" stroke="#374151" stroke-width="2"/>
        <circle cx="470" cy="105" r="12" fill="#fef3c7" stroke="#b45309" stroke-width="1.5"/>
        <text x="470" y="110" text-anchor="middle" font-size="11" font-weight="700" fill="#b45309">F</text>
        <line x1="458" y1="101" x2="452" y2="92" stroke="#374151" stroke-width="2"/>
        <circle cx="440" cy="62" r="12" fill="#fef3c7" stroke="#b45309" stroke-width="1.5"/>
        <text x="440" y="67" text-anchor="middle" font-size="11" font-weight="700" fill="#b45309">F</text>
        <line x1="440" y1="74" x2="440" y2="66" stroke="#374151" stroke-width="2"/>
        <text x="440" y="130" text-anchor="middle" font-size="11" fill="#6b7280">BF₃: 3 bp, 0 lp</text>
        <text x="440" y="142" text-anchor="middle" font-size="11" fill="#0f766e" font-weight="600">Non-polar</text>

        <!-- TETRAHEDRAL (CH4) -->
        <text x="80" y="175" text-anchor="middle" font-size="12" font-weight="700" fill="#374151">Tetrahedral (109.5°)</text>
        <circle cx="80" cy="220" r="14" fill="#e8f0fe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="80" y="225" text-anchor="middle" font-size="11" font-weight="700" fill="#1a56db">C</text>
        <circle cx="50" cy="205" r="11" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="50" y="210" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">H</text>
        <line x1="61" y1="208" x2="66" y2="214" stroke="#374151" stroke-width="1.5"/>
        <circle cx="110" cy="205" r="11" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="110" y="210" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">H</text>
        <line x1="99" y1="208" x2="94" y2="214" stroke="#374151" stroke-width="1.5"/>
        <circle cx="80" cy="200" r="11" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="80" y="205" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">H</text>
        <line x1="80" y1="206" x2="80" y2="209" stroke="#374151" stroke-width="1.5"/>
        <circle cx="80" cy="244" r="11" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="80" y="249" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">H</text>
        <line x1="80" y1="234" x2="80" y2="243" stroke="#374151" stroke-width="1.5"/>
        <text x="80" y="268" text-anchor="middle" font-size="11" fill="#6b7280">CH₄: 4 bp, 0 lp</text>
        <text x="80" y="280" text-anchor="middle" font-size="11" fill="#0f766e" font-weight="600">Non-polar</text>

        <!-- TRIGONAL PYRAMIDAL (NH3) -->
        <text x="270" y="175" text-anchor="middle" font-size="12" font-weight="700" fill="#374151">Trigonal Pyramidal (≈107°)</text>
        <circle cx="270" cy="215" r="14" fill="#faf0fe" stroke="#7c3aed" stroke-width="1.5"/>
        <text x="270" y="220" text-anchor="middle" font-size="11" font-weight="700" fill="#7c3aed">N</text>
        <text x="270" y="201" text-anchor="middle" font-size="11" fill="#7c3aed">••</text>
        <circle cx="240" cy="240" r="11" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="240" y="245" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">H</text>
        <line x1="251" y1="237" x2="257" y2="225" stroke="#374151" stroke-width="1.5"/>
        <circle cx="300" cy="240" r="11" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="300" y="245" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">H</text>
        <line x1="289" y1="237" x2="283" y2="225" stroke="#374151" stroke-width="1.5"/>
        <circle cx="270" cy="248" r="11" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="270" y="253" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">H</text>
        <line x1="270" y1="237" x2="270" y2="248" stroke="#374151" stroke-width="1.5"/>
        <text x="270" y="274" text-anchor="middle" font-size="11" fill="#6b7280">NH₃: 3 bp, 1 lp</text>
        <text x="270" y="286" text-anchor="middle" font-size="11" fill="#b91c1c" font-weight="600">Polar</text>

        <!-- SO2 bent -->
        <text x="440" y="175" text-anchor="middle" font-size="12" font-weight="700" fill="#374151">Bent — SO₂ (≈119°)</text>
        <circle cx="440" cy="215" r="14" fill="#fef3c7" stroke="#b45309" stroke-width="1.5"/>
        <text x="440" y="220" text-anchor="middle" font-size="11" font-weight="700" fill="#b45309">S</text>
        <text x="440" y="201" text-anchor="middle" font-size="11" fill="#b45309">••</text>
        <circle cx="408" cy="238" r="13" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="408" y="243" text-anchor="middle" font-size="11" font-weight="700" fill="#b91c1c">O</text>
        <line x1="421" y1="233" x2="427" y2="222" stroke="#374151" stroke-width="2"/>
        <line x1="419" y1="237" x2="425" y2="226" stroke="#374151" stroke-width="2"/>
        <circle cx="472" cy="238" r="13" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="472" y="243" text-anchor="middle" font-size="11" font-weight="700" fill="#b91c1c">O</text>
        <line x1="459" y1="233" x2="453" y2="222" stroke="#374151" stroke-width="2"/>
        <text x="440" y="270" text-anchor="middle" font-size="11" fill="#6b7280">SO₂: 2 bp, 1 lp</text>
        <text x="440" y="282" text-anchor="middle" font-size="11" fill="#b91c1c" font-weight="600">Polar</text>
      </svg>
      <div class="diagram-caption">Fig 3.1 — All Grade 11 molecular shapes with polarity indicated</div>
    </div>

    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Bonding Pairs</th><th>Lone Pairs</th><th>Shape</th><th>Bond Angle</th><th>Example</th><th>Polar?</th></tr></thead>
        <tbody>
          <tr><td>2</td><td>0</td><td>Linear</td><td>180°</td><td>CO₂, BeCl₂</td><td>Non-polar</td></tr>
          <tr><td>3</td><td>0</td><td>Trigonal planar</td><td>120°</td><td>BF₃, SO₃</td><td>Non-polar</td></tr>
          <tr><td>2</td><td>1</td><td>Bent / angular</td><td>≈120°</td><td>SO₂</td><td>Polar</td></tr>
          <tr><td>4</td><td>0</td><td>Tetrahedral</td><td>109.5°</td><td>CH₄, CCl₄</td><td>Non-polar</td></tr>
          <tr><td>3</td><td>1</td><td>Trigonal pyramidal</td><td>≈107°</td><td>NH₃, PH₃</td><td>Polar</td></tr>
          <tr><td>2</td><td>2</td><td>Bent / angular</td><td>≈104.5°</td><td>H₂O</td><td>Polar</td></tr>
          <tr><td>5</td><td>0</td><td>Trigonal bipyramidal</td><td>90°/120°</td><td>PCl₅</td><td>Non-polar</td></tr>
          <tr><td>6</td><td>0</td><td>Octahedral</td><td>90°</td><td>SF₆</td><td>Non-polar</td></tr>
        </tbody>
      </table>
    </div>

    <div class="theorem">
      <div class="t-label">Rule — Molecular Polarity</div>
      <div class="t-text">A molecule is POLAR if:<br>
      (a) it has polar bonds (Δ EN ≠ 0), AND<br>
      (b) the bond dipoles do NOT cancel (i.e. the molecule is asymmetrical / has lone pairs on the central atom).<br><br>
      A molecule is NON-POLAR if:<br>
      (a) all bonds are non-polar, OR<br>
      (b) all bond dipoles cancel due to symmetrical shape.</div>
    </div>

    <div class="proof">
      <div class="proof-header">📐 Proof: Why CO₂ is non-polar despite polar C=O bonds</div>
      <div class="proof-step"><div class="step-num">1</div><div class="step-text">C=O bond: EN of O = 3.5, EN of C = 2.5 → Δ = 1.0 → polar bond with dipole pointing towards O.</div></div>
      <div class="proof-step"><div class="step-num">2</div><div class="step-text">CO₂ is linear (2 bonding pairs, 0 lone pairs on C): O=C=O with 180° angle.</div></div>
      <div class="proof-step"><div class="step-num">3</div><div class="step-text">The two dipoles point in exactly opposite directions (180° apart) and are equal in magnitude → they cancel exactly.</div></div>
      <div class="proof-step"><div class="step-num">4</div><div class="step-text">Net dipole moment = 0 → molecule is non-polar.</div></div>
      <div class="qed">∴ CO₂ has polar bonds but is a non-polar molecule ■</div>
    </div>

  </div>
</div>

<!-- ============================================================ -->
<!-- SECTION 4: INTERMOLECULAR FORCES -->
<!-- ============================================================ -->
<div class="section" id="s4">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-icon" style="background:#fef3c7">⚡</div>
    <div>
      <div class="section-title">4. Intermolecular Forces</div>
      <div class="section-sub">London · Dipole-dipole · Hydrogen bonding · Ion-dipole · Strength comparison</div>
    </div>
    <div class="section-chevron">▼</div>
  </div>
  <div class="section-body">

    <div class="def">
      <div class="def-label">Definition — Intermolecular Force</div>
      <div class="def-text">An intermolecular force is a force of attraction that exists BETWEEN molecules (as opposed to intramolecular forces, which are the bonds within a molecule).</div>
    </div>

    <div class="note">Intermolecular forces are always much WEAKER than intramolecular bonds (covalent, ionic). Breaking intermolecular forces causes phase changes (melting, boiling), not chemical reactions.</div>

    <h2>4.1 London (Dispersion) Forces</h2>
    <div class="def">
      <div class="def-label">Definition</div>
      <div class="def-text">London forces (also called dispersion forces or induced dipole–induced dipole forces) are weak, temporary attractive forces that arise due to the momentary uneven distribution of electrons creating temporary (instantaneous) dipoles, which then induce dipoles in neighbouring molecules.</div>
    </div>
    <ul>
      <li>Present in ALL molecules (both polar and non-polar).</li>
      <li>Strength increases with: increasing molecular mass / number of electrons / surface area.</li>
      <li>Weakest of all intermolecular forces.</li>
    </ul>
    <div class="example">
      <div class="ex-label">Examples</div>
      <div class="ex-text">H₂, Cl₂, I₂, CH₄, Noble gases, all hydrocarbons (hexane, octane), CO₂ (non-polar molecules)</div>
    </div>

    <h2>4.2 Dipole–Dipole Forces</h2>
    <div class="def">
      <div class="def-label">Definition</div>
      <div class="def-text">Dipole–dipole forces are intermolecular forces that exist between polar molecules. The partial positive end (δ+) of one molecule is attracted to the partial negative end (δ−) of a neighbouring molecule.</div>
    </div>
    <ul>
      <li>Only present in POLAR molecules (where Δ EN ≠ 0 and dipoles don't cancel).</li>
      <li>Stronger than London forces; weaker than hydrogen bonds.</li>
    </ul>
    <div class="example">
      <div class="ex-label">Examples</div>
      <div class="ex-text">HCl, HBr, HI, SO₂, CHCl₃ (chloroform), CH₃Cl</div>
    </div>

    <h2>4.3 Hydrogen Bonding</h2>
    <div class="def">
      <div class="def-label">Definition</div>
      <div class="def-text">Hydrogen bonding is a strong type of dipole–dipole force that occurs when a hydrogen atom that is covalently bonded to a small, highly electronegative atom (N, O, or F) is attracted to the lone pair of a neighbouring electronegative atom.</div>
    </div>
    <div class="theorem">
      <div class="t-label">Two Conditions for Hydrogen Bonding</div>
      <div class="t-text">
        1. H must be bonded to N, O, or F (small, highly electronegative atoms).<br>
        2. The neighbouring molecule must have N, O, or F with a lone pair (the hydrogen bond acceptor).
      </div>
    </div>
    <div class="example">
      <div class="ex-label">Examples of molecules with hydrogen bonds</div>
      <div class="ex-text">H₂O (water), NH₃ (ammonia), HF (hydrogen fluoride), CH₃OH (methanol), DNA base pairs</div>
    </div>

    <div class="diagram-wrap">
      <svg width="520" height="200" viewBox="0 0 520 200">
        <text x="260" y="20" text-anchor="middle" font-size="14" font-weight="700" fill="#1e3a8a">Intermolecular Forces — Strength Comparison</text>

        <!-- Strength bar -->
        <rect x="40" y="50" width="440" height="30" rx="8" fill="#f3f4f6" stroke="#e5e7eb" stroke-width="1"/>
        <rect x="40" y="50" width="80" height="30" rx="8" fill="#dbeafe"/>
        <text x="80" y="70" text-anchor="middle" font-size="11" font-weight="600" fill="#1e40af">London</text>
        <rect x="120" y="50" width="130" height="30" fill="#fef3c7"/>
        <text x="185" y="70" text-anchor="middle" font-size="11" font-weight="600" fill="#92400e">Dipole-dipole</text>
        <rect x="250" y="50" width="230" height="30" rx="0 8 8 0" fill="#dcfce7"/>
        <text x="365" y="70" text-anchor="middle" font-size="11" font-weight="600" fill="#15803d">Hydrogen bonds (strongest IMF)</text>
        <!-- Arrow -->
        <line x1="40" y1="100" x2="480" y2="100" stroke="#374151" stroke-width="2"/>
        <polygon points="480,97 490,100 480,103" fill="#374151"/>
        <text x="265" y="115" text-anchor="middle" font-size="12" fill="#374151">Increasing strength →</text>

        <!-- Labels -->
        <text x="80" y="145" text-anchor="middle" font-size="11" fill="#1e40af">All molecules</text>
        <text x="80" y="157" text-anchor="middle" font-size="11" fill="#6b7280">e.g. Cl₂, CH₄</text>
        <text x="185" y="145" text-anchor="middle" font-size="11" fill="#92400e">Polar molecules</text>
        <text x="185" y="157" text-anchor="middle" font-size="11" fill="#6b7280">e.g. HCl, SO₂</text>
        <text x="365" y="145" text-anchor="middle" font-size="11" fill="#15803d">H bonded to N, O, or F</text>
        <text x="365" y="157" text-anchor="middle" font-size="11" fill="#6b7280">e.g. H₂O, HF, NH₃</text>
      </svg>
      <div class="diagram-caption">Fig 4.1 — Relative strengths of intermolecular forces</div>
    </div>

    <h2>4.4 Hydrogen Bond Diagram — Water</h2>
    <div class="diagram-wrap">
      <svg width="400" height="210" viewBox="0 0 400 210">
        <!-- Water molecule 1 -->
        <circle cx="100" cy="90" r="18" fill="#dbeafe" stroke="#1a56db" stroke-width="2"/>
        <text x="100" y="95" text-anchor="middle" font-size="13" font-weight="700" fill="#1a56db">O</text>
        <text x="80" y="76" font-size="11" fill="#1a56db">••</text>
        <text x="108" y="76" font-size="11" fill="#1a56db">••</text>
        <circle cx="68" cy="120" r="12" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="68" y="125" text-anchor="middle" font-size="11" font-weight="700" fill="#15803d">H</text>
        <line x1="80" y1="116" x2="84" y2="103" stroke="#374151" stroke-width="2"/>
        <circle cx="132" cy="120" r="12" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="132" y="125" text-anchor="middle" font-size="11" font-weight="700" fill="#15803d">H</text>
        <line x1="120" y1="116" x2="116" y2="103" stroke="#374151" stroke-width="2"/>
        <text x="68" y="140" font-size="9" fill="#15803d">δ+</text>
        <text x="126" y="140" font-size="9" fill="#15803d">δ+</text>
        <text x="96" y="76" font-size="9" fill="#1a56db">δ−</text>

        <!-- Water molecule 2 -->
        <circle cx="290" cy="90" r="18" fill="#dbeafe" stroke="#1a56db" stroke-width="2"/>
        <text x="290" y="95" text-anchor="middle" font-size="13" font-weight="700" fill="#1a56db">O</text>
        <text x="270" y="76" font-size="11" fill="#1a56db">••</text>
        <text x="298" y="76" font-size="11" fill="#1a56db">••</text>
        <circle cx="258" cy="120" r="12" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="258" y="125" text-anchor="middle" font-size="11" font-weight="700" fill="#15803d">H</text>
        <line x1="270" y1="116" x2="274" y2="103" stroke="#374151" stroke-width="2"/>
        <circle cx="322" cy="120" r="12" fill="#f0fdf4" stroke="#15803d" stroke-width="1.5"/>
        <text x="322" y="125" text-anchor="middle" font-size="11" font-weight="700" fill="#15803d">H</text>
        <line x1="310" y1="116" x2="306" y2="103" stroke="#374151" stroke-width="2"/>
        <text x="258" y="140" font-size="9" fill="#15803d">δ+</text>
        <text x="316" y="140" font-size="9" fill="#15803d">δ+</text>
        <text x="286" y="76" font-size="9" fill="#1a56db">δ−</text>

        <!-- Hydrogen bond (dashed) -->
        <line x1="144" y1="120" x2="246" y2="120" stroke="#7c3aed" stroke-width="2.5" stroke-dasharray="6,4"/>
        <text x="195" y="115" text-anchor="middle" font-size="11" font-weight="700" fill="#7c3aed">H-bond</text>
        <text x="195" y="150" text-anchor="middle" font-size="10" fill="#6b7280">(δ+ H attracted to lone pair on O)</text>

        <text x="200" y="185" text-anchor="middle" font-size="12" fill="#374151">H₂O ···H−O−H &nbsp; (dashed = hydrogen bond)</text>
        <text x="200" y="200" text-anchor="middle" font-size="11" fill="#6b7280">Each water molecule can form up to 4 hydrogen bonds</text>
      </svg>
      <div class="diagram-caption">Fig 4.2 — Hydrogen bonding between water molecules</div>
    </div>

    <h2>4.5 Solubility and "Like Dissolves Like"</h2>
    <div class="theorem">
      <div class="t-label">Principle: Like dissolves like</div>
      <div class="t-text">
        Polar solvents (e.g. water) dissolve polar and ionic substances.<br>
        Non-polar solvents (e.g. hexane, oil) dissolve non-polar substances.<br>
        The intermolecular forces between solute and solvent must be of similar type and strength for dissolution to occur.
      </div>
    </div>
    <div class="example">
      <div class="ex-label">Example: KMnO₄ and I₂ in water/oil funnel</div>
      <div class="ex-text">
        KMnO₄ (ionic) → dissolves in water (polar) — ion-dipole forces form. Water layer turns purple-pink.<br>
        I₂ (non-polar, London forces only) → dissolves in oil (non-polar, London forces). Oil layer turns brown/violet.
      </div>
    </div>

  </div>
</div>

<!-- ============================================================ -->
<!-- SECTION 5: PROPERTIES OF SUBSTANCES -->
<!-- ============================================================ -->
<div class="section" id="s5">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-icon" style="background:#dcfce7">🌡️</div>
    <div>
      <div class="section-title">5. Properties of Substances</div>
      <div class="section-sub">Boiling point · Melting point · Vapour pressure · Heat of vaporisation</div>
    </div>
    <div class="section-chevron">▼</div>
  </div>
  <div class="section-body">

    <div class="def">
      <div class="def-label">Definition — Boiling Point</div>
      <div class="def-text">The boiling point is the temperature at which the vapour pressure of a liquid equals the atmospheric (external) pressure. At this point, the liquid converts to vapour throughout its bulk. (2 or 0 — must mention vapour pressure = atmospheric pressure)</div>
    </div>
    <div class="def">
      <div class="def-label">Definition — Vapour Pressure</div>
      <div class="def-text">The pressure exerted by the vapour of a liquid on the liquid's surface when the rate of evaporation equals the rate of condensation (at equilibrium).</div>
    </div>

    <div class="theorem">
      <div class="t-label">IMF Strength ↔ Physical Properties</div>
      <div class="t-text">
        Stronger intermolecular forces → <strong>higher</strong> boiling point, melting point, and heat of vaporisation.<br>
        Stronger IMF → <strong>lower</strong> vapour pressure (fewer molecules escape the liquid surface).<br><br>
        Order: Ionic bonds &gt; Hydrogen bonds &gt; Dipole-dipole &gt; London forces
      </div>
    </div>

    <h2>5.1 Boiling Point Trends — Group 16 Hydrides</h2>
    <div class="diagram-wrap">
      <svg width="500" height="260" viewBox="0 0 500 260">
        <text x="250" y="20" text-anchor="middle" font-size="14" font-weight="700" fill="#1e3a8a">Boiling points of Group 16 Hydrides</text>
        <!-- Axes -->
        <line x1="60" y1="210" x2="460" y2="210" stroke="#374151" stroke-width="2"/>
        <line x1="60" y1="30" x2="60" y2="220" stroke="#374151" stroke-width="2"/>
        <!-- Arrow -->
        <polygon points="460,207 470,210 460,213" fill="#374151"/>
        <polygon points="57,30 60,20 63,30" fill="#374151"/>
        <!-- Axis labels -->
        <text x="265" y="240" text-anchor="middle" font-size="12" fill="#374151">Period →</text>
        <text x="20" y="125" text-anchor="middle" font-size="12" fill="#374151" transform="rotate(-90,20,125)">Boiling point (°C)</text>
        <!-- Y-axis scale -->
        <line x1="56" y1="50" x2="64" y2="50" stroke="#374151" stroke-width="1"/>
        <text x="50" y="54" text-anchor="end" font-size="10" fill="#6b7280">100</text>
        <line x1="56" y1="110" x2="64" y2="110" stroke="#374151" stroke-width="1"/>
        <text x="50" y="114" text-anchor="end" font-size="10" fill="#6b7280">0</text>
        <line x1="56" y1="150" x2="64" y2="150" stroke="#374151" stroke-width="1"/>
        <text x="50" y="154" text-anchor="end" font-size="10" fill="#6b7280">-60</text>
        <line x1="56" y1="178" x2="64" y2="178" stroke="#374151" stroke-width="1"/>
        <text x="50" y="182" text-anchor="end" font-size="10" fill="#6b7280">-100</text>
        <!-- X positions -->
        <!-- Period 2: H2O at x=130, bp=100°C -> y=50 -->
        <!-- Period 3: H2S at x=220, bp=-60°C -> y=150 -->
        <!-- Period 4: H2Se at x=310, bp=-41°C -> y=143 -->
        <!-- Period 5: H2Te at x=400, bp=-2°C -> y=113 -->
        <!-- Points -->
        <circle cx="130" cy="50" r="7" fill="#b91c1c"/>
        <circle cx="220" cy="150" r="7" fill="#1a56db"/>
        <circle cx="310" cy="143" r="7" fill="#1a56db"/>
        <circle cx="400" cy="113" r="7" fill="#1a56db"/>
        <!-- Lines connecting -->
        <!-- Dashed anomaly line from H2O back -->
        <line x1="130" y1="50" x2="220" y2="150" stroke="#b91c1c" stroke-width="2" stroke-dasharray="6,4"/>
        <!-- Solid trend line H2S->H2Se->H2Te -->
        <line x1="220" y1="150" x2="310" y2="143" stroke="#1a56db" stroke-width="2"/>
        <line x1="310" y1="143" x2="400" y2="113" stroke="#1a56db" stroke-width="2"/>
        <!-- Labels -->
        <text x="130" y="42" text-anchor="middle" font-size="12" font-weight="700" fill="#b91c1c">H₂O</text>
        <text x="130" y="32" text-anchor="middle" font-size="10" fill="#b91c1c">Anomalous!</text>
        <text x="220" y="168" text-anchor="middle" font-size="11" fill="#1a56db">H₂S</text>
        <text x="310" y="161" text-anchor="middle" font-size="11" fill="#1a56db">H₂Se</text>
        <text x="400" y="103" text-anchor="middle" font-size="11" fill="#1a56db">H₂Te</text>
        <!-- Period numbers -->
        <text x="130" y="224" text-anchor="middle" font-size="11" fill="#6b7280">2</text>
        <text x="220" y="224" text-anchor="middle" font-size="11" fill="#6b7280">3</text>
        <text x="310" y="224" text-anchor="middle" font-size="11" fill="#6b7280">4</text>
        <text x="400" y="224" text-anchor="middle" font-size="11" fill="#6b7280">5</text>
        <!-- Legend -->
        <circle cx="76" cy="245" r="5" fill="#b91c1c"/>
        <text x="84" y="249" font-size="10" fill="#b91c1c">H₂O anomaly (H-bonds)</text>
        <circle cx="210" cy="245" r="5" fill="#1a56db"/>
        <text x="218" y="249" font-size="10" fill="#1a56db">Expected trend (London forces increase)</text>
      </svg>
      <div class="diagram-caption">Fig 5.1 — Boiling point anomaly of H₂O due to hydrogen bonding</div>
    </div>

    <div class="proof">
      <div class="proof-header">📐 Explanation: Why H₂O has an abnormally high boiling point</div>
      <div class="proof-step"><div class="step-num">1</div><div class="step-text">From H₂S → H₂Se → H₂Te: molar mass increases → electrons become more polarisable → London forces increase → boiling points increase as expected.</div></div>
      <div class="proof-step"><div class="step-num">2</div><div class="step-text">By the trend, H₂O would be expected to have the lowest boiling point of the group (around −90°C).</div></div>
      <div class="proof-step"><div class="step-num">3</div><div class="step-text">However, H₂O forms hydrogen bonds — O is highly electronegative and small, and H is bonded to it. Each water molecule can form up to 4 hydrogen bonds.</div></div>
      <div class="proof-step"><div class="step-num">4</div><div class="step-text">Hydrogen bonds are far stronger than London forces → much more energy is required to overcome them → boiling point is anomalously high (100°C).</div></div>
      <div class="qed">∴ H₂O boils at 100°C, far above the expected trend, due to hydrogen bonding ■</div>
    </div>

    <h2>5.2 NH₃ vs PH₃ — Boiling Point Comparison</h2>
    <div class="example">
      <div class="ex-label">Worked Explanation (Common Exam Question)</div>
      <div class="ex-text">
        NH₃ and PH₃ have the same trigonal pyramidal shape.<br><br>
        NH₃ has a HIGHER boiling point than PH₃ because:<br>
        — N is small and highly electronegative → NH₃ forms hydrogen bonds between molecules. ✓<br>
        — PH₃ only has dipole-dipole and London forces (P is too large and not electronegative enough for H-bonding). ✓<br>
        — More energy needed to break H-bonds in NH₃ → higher boiling point. ✓<br><br>
        PH₃ has HIGHER vapour pressure than NH₃ at the same temperature because its weaker IMF allow more molecules to escape the liquid → greater vapour pressure.
      </div>
    </div>

  </div>
</div>

<!-- ============================================================ -->
<!-- SECTION 6: ELECTRONEGATIVITY -->
<!-- ============================================================ -->
<div class="section" id="s6">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-icon" style="background:#fee2e2">⚗️</div>
    <div>
      <div class="section-title">6. Electronegativity</div>
      <div class="section-sub">Definition · Trends · Bond type prediction · Polarity</div>
    </div>
    <div class="section-chevron">▼</div>
  </div>
  <div class="section-body">

    <div class="def">
      <div class="def-label">Definition — Electronegativity</div>
      <div class="def-text">Electronegativity is a measure of the ability (tendency) of an atom to attract a shared pair of electrons towards itself in a covalent bond.</div>
    </div>

    <div class="theorem">
      <div class="t-label">Electronegativity Trends in the Periodic Table</div>
      <div class="t-text">
        Across a period (left → right): electronegativity INCREASES (more protons attract electrons more strongly).<br>
        Down a group (top → bottom): electronegativity DECREASES (more shielding layers, nucleus farther from bonding pair).<br><br>
        Most electronegative: F (4.0) &gt; O (3.5) &gt; N (3.0) &gt; Cl (3.0) &gt; Br (2.8)...<br>
        Least electronegative metals: Cs (0.7), Fr (0.7)
      </div>
    </div>

    <div class="diagram-wrap">
      <svg width="500" height="200" viewBox="0 0 500 200">
        <text x="250" y="20" text-anchor="middle" font-size="14" font-weight="700" fill="#1e3a8a">Electronegativity Trends in the Periodic Table</text>

        <!-- Period arrow -->
        <rect x="60" y="50" width="380" height="60" rx="8" fill="#e8f0fe" stroke="#1a56db" stroke-width="1.5"/>
        <text x="250" y="75" text-anchor="middle" font-size="13" fill="#1e40af">Electronegativity increases →</text>
        <text x="250" y="95" text-anchor="middle" font-size="11" fill="#3b82f6">Across a period (left to right)</text>
        <polygon points="432,75 446,75 439,65" fill="#1a56db"/>

        <!-- Group arrow (vertical) -->
        <rect x="110" y="120" width="280" height="55" rx="8" fill="#fef0f0" stroke="#b91c1c" stroke-width="1.5"/>
        <text x="250" y="148" text-anchor="middle" font-size="13" fill="#991b1b">Electronegativity decreases ↓</text>
        <text x="250" y="166" text-anchor="middle" font-size="11" fill="#b91c1c">Down a group (top to bottom)</text>
        <polygon points="230,148 250,160 270,148" fill="#b91c1c" opacity="0.3"/>

        <!-- F label -->
        <text x="450" y="55" font-size="12" font-weight="700" fill="#7c3aed">F = 4.0</text>
        <text x="450" y="68" font-size="11" fill="#6b7280">Highest EN</text>
      </svg>
      <div class="diagram-caption">Fig 6.1 — Electronegativity trends in the periodic table</div>
    </div>

    <h2>6.1 Using Electronegativity to Predict Bond Type</h2>
    <div class="formula-box">
      <div class="f-label">Bond Type Classification</div>
      <div class="f-main">Δ EN = |EN₁ − EN₂|</div>
      <div class="f-sub">
        Δ EN = 0 (identical atoms) → Non-polar covalent (e.g. H₂, Cl₂)<br>
        0 &lt; Δ EN ≤ 0.4 → Essentially non-polar covalent (e.g. C-H)<br>
        0.4 &lt; Δ EN ≤ 2.0 → Polar covalent (e.g. HCl: Δ=0.9, HF: Δ=1.9)<br>
        Δ EN &gt; 2.0 → Ionic (e.g. NaCl: Δ=2.1, MgO: Δ=2.3)
      </div>
    </div>

    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Molecule</th><th>EN Values</th><th>Δ EN</th><th>Bond Type</th><th>Molecule Polarity</th></tr></thead>
        <tbody>
          <tr><td>H₂</td><td>H=2.1, H=2.1</td><td>0</td><td>Non-polar covalent</td><td>Non-polar</td></tr>
          <tr><td>HF</td><td>H=2.1, F=4.0</td><td>1.9</td><td>Polar covalent</td><td>Polar</td></tr>
          <tr><td>HCl</td><td>H=2.1, Cl=3.0</td><td>0.9</td><td>Polar covalent</td><td>Polar</td></tr>
          <tr><td>CO₂</td><td>C=2.5, O=3.5</td><td>1.0</td><td>Polar covalent</td><td>Non-polar (linear, cancels)</td></tr>
          <tr><td>H₂O</td><td>H=2.1, O=3.5</td><td>1.4</td><td>Polar covalent</td><td>Polar (bent, doesn't cancel)</td></tr>
          <tr><td>NaCl</td><td>Na=0.9, Cl=3.0</td><td>2.1</td><td>Ionic</td><td>N/A (ionic)</td></tr>
          <tr><td>MgO</td><td>Mg=1.2, O=3.5</td><td>2.3</td><td>Ionic</td><td>N/A (ionic)</td></tr>
          <tr><td>N₂</td><td>N=3.0, N=3.0</td><td>0</td><td>Non-polar covalent (triple bond)</td><td>Non-polar</td></tr>
        </tbody>
      </table>
    </div>

    <div class="memory">
      <div class="m-label">🧠 Memory Aid — H-bonding atoms</div>
      <div class="m-text">"FON" — Fluorine, Oxygen, Nitrogen are the only three atoms that can form hydrogen bonds. H must be directly bonded to F, O, or N.</div>
    </div>

  </div>
</div>

<!-- ============================================================ -->
<!-- SECTION 7: QUICK REFERENCE -->
<!-- ============================================================ -->
<div class="section" id="s7">
  <div class="section-header" onclick="toggle(this)">
    <div class="section-icon" style="background:#f3f4f6">📋</div>
    <div>
      <div class="section-title">7. Quick Reference — All Key Definitions & Formulas</div>
      <div class="section-sub">Exam-ready cheat sheet</div>
    </div>
    <div class="section-chevron">▼</div>
  </div>
  <div class="section-body">

    <h2>Key Definitions (Learn Word for Word)</h2>
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Term</th><th>Definition</th></tr></thead>
        <tbody>
          <tr><td><strong>Bond energy</strong></td><td>Energy required to break one mole of a particular bond in the gaseous state (kJ·mol⁻¹).</td></tr>
          <tr><td><strong>Bond length</strong></td><td>Average distance between the nuclei of two bonded atoms at equilibrium (pm).</td></tr>
          <tr><td><strong>Electronegativity</strong></td><td>A measure of the ability of an atom to attract a shared pair of electrons towards itself.</td></tr>
          <tr><td><strong>Lone pair</strong></td><td>A pair of electrons in the valence shell of an atom not shared with another atom.</td></tr>
          <tr><td><strong>Covalent bond</strong></td><td>A bond formed by the sharing of one or more pairs of electrons between two non-metal atoms.</td></tr>
          <tr><td><strong>Dative covalent bond</strong></td><td>A covalent bond in which both electrons in the shared pair come from ONE atom only.</td></tr>
          <tr><td><strong>Ionic bond</strong></td><td>Electrostatic attraction between oppositely charged ions formed by electron transfer.</td></tr>
          <tr><td><strong>Intermolecular force</strong></td><td>A force of attraction BETWEEN molecules (not within a molecule).</td></tr>
          <tr><td><strong>Boiling point</strong></td><td>Temperature at which vapour pressure of a liquid equals the atmospheric pressure.</td></tr>
          <tr><td><strong>Vapour pressure</strong></td><td>Pressure exerted by vapour above a liquid when evaporation rate = condensation rate (equilibrium).</td></tr>
          <tr><td><strong>Valence electrons</strong></td><td>Electrons in the outermost energy level of an atom available for bonding.</td></tr>
          <tr><td><strong>Hydrogen bond</strong></td><td>A strong dipole-dipole force between an H bonded to N/O/F and a lone pair on a neighbouring N/O/F atom.</td></tr>
          <tr><td><strong>London force</strong></td><td>Weak temporary attractive force due to momentary dipoles in all molecules.</td></tr>
          <tr><td><strong>Dipole-dipole force</strong></td><td>IMF between permanent dipoles in polar molecules (δ+ end attracted to δ− end).</td></tr>
          <tr><td><strong>Polar molecule</strong></td><td>A molecule with a net dipole moment — has polar bonds AND the dipoles do NOT cancel.</td></tr>
        </tbody>
      </table>
    </div>

    <h2>All Important Relationships</h2>
    <div class="grid2">
      <div class="formula-box">
        <div class="f-label">Bond type from electronegativity</div>
        <div class="f-main">Δ EN = |EN₁ − EN₂|</div>
        <div class="f-sub">0: non-polar covalent<br>0.4–2.0: polar covalent<br>&gt;2.0: ionic</div>
      </div>
      <div class="formula-box">
        <div class="f-label">Bond length vs bond energy</div>
        <div class="f-main">↓ Length → ↑ Energy</div>
        <div class="f-sub">Inverse relationship<br>More bonds = shorter + stronger<br>Single &lt; Double &lt; Triple bond energy</div>
      </div>
      <div class="formula-box">
        <div class="f-label">IMF strength → boiling point</div>
        <div class="f-main">↑ IMF → ↑ B.P.</div>
        <div class="f-sub">Stronger IMF = more energy to overcome<br>= higher boiling/melting point<br>= lower vapour pressure</div>
      </div>
      <div class="formula-box">
        <div class="f-label">Molar mass → London forces</div>
        <div class="f-main">↑ M → ↑ London forces</div>
        <div class="f-sub">Larger molecules: more electrons<br>= more polarisable<br>= stronger London forces</div>
      </div>
    </div>

    <h2>Shape &amp; Polarity Summary</h2>
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Molecule</th><th>Shape</th><th>Bond Angle</th><th>IMF</th><th>Polar?</th></tr></thead>
        <tbody>
          <tr><td>H₂O</td><td>Bent</td><td>104.5°</td><td>Hydrogen bonds</td><td>Yes</td></tr>
          <tr><td>NH₃</td><td>Trigonal pyramidal</td><td>107°</td><td>Hydrogen bonds</td><td>Yes</td></tr>
          <tr><td>HF</td><td>Linear</td><td>—</td><td>Hydrogen bonds</td><td>Yes</td></tr>
          <tr><td>CH₄</td><td>Tetrahedral</td><td>109.5°</td><td>London forces</td><td>No</td></tr>
          <tr><td>CO₂</td><td>Linear</td><td>180°</td><td>London forces</td><td>No</td></tr>
          <tr><td>SO₂</td><td>Bent</td><td>≈119°</td><td>Dipole-dipole</td><td>Yes</td></tr>
          <tr><td>BF₃</td><td>Trigonal planar</td><td>120°</td><td>London forces</td><td>No</td></tr>
          <tr><td>CCl₄</td><td>Tetrahedral</td><td>109.5°</td><td>London forces</td><td>No</td></tr>
          <tr><td>HCl</td><td>Linear</td><td>—</td><td>Dipole-dipole</td><td>Yes</td></tr>
          <tr><td>H₃O⁺</td><td>Trigonal pyramidal</td><td>≈107°</td><td>—</td><td>Yes</td></tr>
          <tr><td>NH₄⁺</td><td>Tetrahedral</td><td>109.5°</td><td>—</td><td>No</td></tr>
          <tr><td>PCl₅</td><td>Trig. bipyramidal</td><td>90°/120°</td><td>London forces</td><td>No</td></tr>
        </tbody>
      </table>
    </div>

    <div class="memory">
      <div class="m-label">🧠 Memory Aid — Shapes</div>
      <div class="m-text">
        "2 bonds, 0 lone = Linear | 3+0 = Trigonal planar | 2+1 = Bent (~120°) | 4+0 = Tetrahedral | 3+1 = Trigonal pyramidal | 2+2 = Bent (~104.5°)"
      </div>
    </div>

    <div class="memory">
      <div class="m-label">🧠 Memory Aid — IMF order of strength</div>
      <div class="m-text">
        "London &lt; Dipole-dipole &lt; H-bonds" → "Little Dogs Happily bark" → L &lt; D &lt; H
      </div>
    </div>

    <div class="back-top"><a href="#">↑ Back to top</a></div>
  </div>
</div>

</div><!-- end container -->

<script>
function toggle(header){
  var body = header.nextElementSibling;
  var chevron = header.querySelector('.section-chevron');
  if(body.classList.contains('collapsed')){
    body.classList.remove('collapsed');
    chevron.style.transform = 'rotate(0deg)';
  } else {
    body.classList.add('collapsed');
    chevron.style.transform = 'rotate(-90deg)';
  }
}
</script>
</body>
</html>
