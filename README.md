<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Supervised Learning — README</title>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;600;700&family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,700;1,9..144,400&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --bg: #0d0f14;
      --surface: #13161e;
      --surface2: #1b1f2b;
      --border: #252a38;
      --accent: #5af0a0;
      --accent2: #3d8bff;
      --accent3: #ffb347;
      --accent4: #e05cff;
      --text: #e8eaf2;
      --muted: #6b7394;
      --code-bg: #0a0c11;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'JetBrains Mono', monospace;
      font-size: 14px;
      line-height: 1.75;
      min-height: 100vh;
    }

    /* ── NOISE TEXTURE OVERLAY ── */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 0;
    }

    .container {
      max-width: 860px;
      margin: 0 auto;
      padding: 60px 32px 100px;
      position: relative;
      z-index: 1;
    }

    /* ── HEADER ── */
    .repo-bar {
      display: flex;
      align-items: center;
      gap: 10px;
      color: var(--muted);
      font-size: 12px;
      margin-bottom: 48px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border);
    }
    .repo-bar .sep { color: var(--border); }
    .repo-bar a { color: var(--accent2); text-decoration: none; }
    .repo-bar a:hover { text-decoration: underline; }

    .badges {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 28px;
    }
    .badge {
      font-size: 11px;
      padding: 3px 10px;
      border-radius: 3px;
      font-weight: 600;
      letter-spacing: .04em;
      border: 1px solid;
    }
    .badge-green  { color: var(--accent);  border-color: var(--accent);  background: rgba(90,240,160,.07); }
    .badge-blue   { color: var(--accent2); border-color: var(--accent2); background: rgba(61,139,255,.07); }
    .badge-orange { color: var(--accent3); border-color: var(--accent3); background: rgba(255,179,71,.07); }
    .badge-purple { color: var(--accent4); border-color: var(--accent4); background: rgba(224,92,255,.07); }

    h1.main-title {
      font-family: 'Fraunces', serif;
      font-size: clamp(2.2rem, 5vw, 3.4rem);
      font-weight: 700;
      line-height: 1.15;
      letter-spacing: -.02em;
      margin-bottom: 14px;
    }
    h1.main-title span { color: var(--accent); }

    .subtitle {
      color: var(--muted);
      font-size: 13px;
      max-width: 560px;
      margin-bottom: 40px;
    }

    /* ── SECTION HEADERS ── */
    h2 {
      font-family: 'Fraunces', serif;
      font-size: 1.45rem;
      font-weight: 700;
      margin: 52px 0 16px;
      display: flex;
      align-items: center;
      gap: 12px;
    }
    h2 .icon {
      width: 28px; height: 28px;
      border-radius: 6px;
      display: flex; align-items: center; justify-content: center;
      font-size: 14px;
      flex-shrink: 0;
    }
    h2 .icon.green  { background: rgba(90,240,160,.12); }
    h2 .icon.blue   { background: rgba(61,139,255,.12); }
    h2 .icon.orange { background: rgba(255,179,71,.12); }
    h2 .icon.purple { background: rgba(224,92,255,.12); }

    h3 {
      font-family: 'Fraunces', serif;
      font-size: 1.05rem;
      font-weight: 700;
      margin: 28px 0 10px;
      color: var(--text);
    }

    p { margin-bottom: 14px; color: #c4c8db; }

    /* ── DIVIDER ── */
    hr {
      border: none;
      height: 1px;
      background: var(--border);
      margin: 8px 0;
    }

    /* ── CALLOUT BOXES ── */
    .callout {
      border-left: 3px solid;
      padding: 14px 18px;
      border-radius: 0 8px 8px 0;
      margin: 22px 0;
      font-size: 13px;
    }
    .callout.green  { border-color: var(--accent);  background: rgba(90,240,160,.05);  }
    .callout.blue   { border-color: var(--accent2); background: rgba(61,139,255,.05);  }
    .callout.orange { border-color: var(--accent3); background: rgba(255,179,71,.05);  }
    .callout.purple { border-color: var(--accent4); background: rgba(224,92,255,.05);  }
    .callout strong { display: block; margin-bottom: 4px; }
    .callout.green  strong { color: var(--accent); }
    .callout.blue   strong { color: var(--accent2); }
    .callout.orange strong { color: var(--accent3); }
    .callout.purple strong { color: var(--accent4); }

    /* ── CODE BLOCKS ── */
    pre {
      background: var(--code-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 20px 22px;
      overflow-x: auto;
      margin: 18px 0;
      font-size: 12.5px;
      line-height: 1.65;
    }
    code {
      font-family: 'JetBrains Mono', monospace;
    }
    .kw   { color: #e05cff; }
    .fn   { color: #5af0a0; }
    .str  { color: #ffb347; }
    .cmt  { color: #444d66; font-style: italic; }
    .num  { color: #3d8bff; }
    .cls  { color: #ffd27d; }

    /* ── STEP CARDS ── */
    .steps {
      display: flex;
      flex-direction: column;
      gap: 0;
      margin: 22px 0;
      position: relative;
    }
    .steps::before {
      content: '';
      position: absolute;
      left: 19px;
      top: 32px;
      bottom: 32px;
      width: 2px;
      background: linear-gradient(to bottom, var(--accent), var(--accent2), var(--accent4));
      border-radius: 2px;
    }
    .step {
      display: flex;
      gap: 20px;
      padding: 16px 0;
      position: relative;
    }
    .step-num {
      width: 40px; height: 40px;
      border-radius: 50%;
      background: var(--surface2);
      border: 2px solid var(--accent);
      display: flex; align-items: center; justify-content: center;
      font-weight: 700;
      font-size: 13px;
      color: var(--accent);
      flex-shrink: 0;
      z-index: 1;
    }
    .step:nth-child(2) .step-num { border-color: var(--accent2); color: var(--accent2); }
    .step:nth-child(3) .step-num { border-color: var(--accent3); color: var(--accent3); }
    .step:nth-child(4) .step-num { border-color: var(--accent4); color: var(--accent4); }
    .step:nth-child(5) .step-num { border-color: var(--accent);  color: var(--accent);  }
    .step:nth-child(6) .step-num { border-color: var(--accent2); color: var(--accent2); }
    .step-body { padding-top: 8px; }
    .step-body strong { color: var(--text); font-size: 13.5px; }
    .step-body p { margin: 4px 0 0; font-size: 12.5px; }

    /* ── TYPE CARDS ── */
    .type-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin: 22px 0;
    }
    @media (max-width: 600px) { .type-grid { grid-template-columns: 1fr; } }
    .type-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 20px 22px;
      position: relative;
      overflow: hidden;
      transition: border-color .2s, transform .2s;
    }
    .type-card:hover { transform: translateY(-2px); }
    .type-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
    }
    .type-card.c1::before { background: var(--accent);  }
    .type-card.c2::before { background: var(--accent2); }
    .type-card.c3::before { background: var(--accent3); }
    .type-card.c4::before { background: var(--accent4); }
    .type-card:hover.c1 { border-color: var(--accent);  }
    .type-card:hover.c2 { border-color: var(--accent2); }
    .type-card:hover.c3 { border-color: var(--accent3); }
    .type-card:hover.c4 { border-color: var(--accent4); }
    .type-tag {
      font-size: 10px;
      font-weight: 700;
      letter-spacing: .1em;
      text-transform: uppercase;
      margin-bottom: 8px;
    }
    .type-card.c1 .type-tag { color: var(--accent); }
    .type-card.c2 .type-tag { color: var(--accent2); }
    .type-card.c3 .type-tag { color: var(--accent3); }
    .type-card.c4 .type-tag { color: var(--accent4); }
    .type-card h3 { margin: 0 0 8px; font-size: 1rem; }
    .type-card p  { font-size: 12px; margin: 0 0 12px; color: var(--muted); }
    .examples {
      display: flex; flex-wrap: wrap; gap: 6px;
    }
    .ex-tag {
      font-size: 10.5px;
      padding: 2px 8px;
      border-radius: 4px;
      background: var(--surface2);
      color: var(--muted);
      border: 1px solid var(--border);
    }

    /* ── ALGO TABLE ── */
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 22px 0;
      font-size: 12.5px;
    }
    thead th {
      background: var(--surface2);
      padding: 10px 14px;
      text-align: left;
      font-weight: 600;
      color: var(--muted);
      text-transform: uppercase;
      font-size: 10.5px;
      letter-spacing: .07em;
      border-bottom: 1px solid var(--border);
    }
    tbody td {
      padding: 11px 14px;
      border-bottom: 1px solid var(--border);
      color: #c4c8db;
    }
    tbody tr:last-child td { border-bottom: none; }
    tbody tr:hover td { background: var(--surface2); }
    .tag-green  { color: var(--accent);  }
    .tag-blue   { color: var(--accent2); }
    .tag-orange { color: var(--accent3); }

    /* ── TOC ── */
    .toc {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 22px 26px;
      margin: 32px 0;
    }
    .toc-title {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: .1em;
      color: var(--muted);
      margin-bottom: 14px;
    }
    .toc ol { padding-left: 18px; }
    .toc li { margin-bottom: 5px; }
    .toc a { color: var(--accent2); text-decoration: none; font-size: 13px; }
    .toc a:hover { color: var(--accent); text-decoration: underline; }

    /* ── FORMULA BOX ── */
    .formula {
      background: var(--code-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 16px 22px;
      text-align: center;
      font-size: 16px;
      letter-spacing: .04em;
      color: var(--accent);
      margin: 18px 0;
    }

    /* ── FOOTER ── */
    footer {
      margin-top: 72px;
      padding-top: 24px;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: 11.5px;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    /* ── ANIMATIONS ── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(16px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    .container > * {
      animation: fadeUp .45s ease both;
    }
    .container > *:nth-child(2) { animation-delay: .05s; }
    .container > *:nth-child(3) { animation-delay: .10s; }
    .container > *:nth-child(4) { animation-delay: .15s; }

    /* inline code */
    p code, li code {
      background: var(--surface2);
      border: 1px solid var(--border);
      padding: 1px 6px;
      border-radius: 4px;
      font-size: 12.5px;
      color: var(--accent3);
    }

    ul { padding-left: 20px; margin-bottom: 14px; color: #c4c8db; }
    li { margin-bottom: 5px; font-size: 13px; }
  </style>
</head>
<body>
<div class="container">

  <!-- Repo bar -->
  <div class="repo-bar">
    <span>📁</span>
    <a href="#">ml-fundamentals</a>
    <span class="sep">/</span>
    <strong style="color:var(--text)">supervised-learning</strong>
    <span class="sep"> · </span>
    <span>README.html</span>
  </div>

  <!-- Badges -->
  <div class="badges">
    <span class="badge badge-green">✓ Beginner Friendly</span>
    <span class="badge badge-blue">ML · AI</span>
    <span class="badge badge-orange">Python 3.9+</span>
    <span class="badge badge-purple">scikit-learn</span>
  </div>

  <!-- Title -->
  <h1 class="main-title">Supervised<br><span>Learning</span></h1>
  <p class="subtitle">
    A comprehensive guide to the foundations, workflow, types, and algorithms
    of supervised machine learning — with code examples.
  </p>

  <!-- TOC -->
  <div class="toc">
    <div class="toc-title">📋 Table of Contents</div>
    <ol>
      <li><a href="#what-is">What is Supervised Learning?</a></li>
      <li><a href="#how-it-works">How It Works</a></li>
      <li><a href="#steps">Step-by-Step Workflow</a></li>
      <li><a href="#types">Types of Supervised Learning</a></li>
      <li><a href="#algorithms">Common Algorithms</a></li>
      <li><a href="#code">Code Example</a></li>
      <li><a href="#metrics">Evaluation Metrics</a></li>
      <li><a href="#pros-cons">Pros & Cons</a></li>
    </ol>
  </div>

  <hr/>

  <!-- SECTION 1 -->
  <h2 id="what-is">
    <span class="icon green">🤖</span>
    What is Supervised Learning?
  </h2>

  <p>
    <strong>Supervised learning</strong> is a category of machine learning where an algorithm
    learns to map input data (<code>X</code>) to output labels (<code>y</code>) by training on
    a <em>labeled dataset</em> — a collection of input-output pairs where the correct answer
    is already known.
  </p>

  <p>
    The term <em>"supervised"</em> comes from the analogy of a teacher supervising a student:
    the model is guided by labeled examples until it can generalize to new, unseen data.
  </p>

  <div class="callout green">
    <strong>🔑 Core Idea</strong>
    Given a training set of (input, label) pairs, learn a function <code>f(X) → y</code>
    that generalizes well to new, unseen inputs.
  </div>

  <div class="formula">
    f : X → y &nbsp;&nbsp;|&nbsp;&nbsp; minimize Loss(f(X), y)
  </div>

  <hr/>

  <!-- SECTION 2 -->
  <h2 id="how-it-works">
    <span class="icon blue">⚙️</span>
    How It Works
  </h2>

  <p>
    A supervised learning model ingests a dataset where each example has <strong>features</strong>
    (the inputs, also called predictors or independent variables) and a <strong>label</strong>
    (the target output). The model is exposed to many examples and adjusts its internal
    parameters to minimize a <em>loss function</em> — a measure of how wrong its predictions are.
  </p>

  <p>
    Once trained, the model can receive brand-new inputs it has never seen and produce
    predictions based on the patterns it discovered.
  </p>

  <div class="callout blue">
    <strong>📌 Example</strong>
    Training a spam detector: inputs = email text features, labels = "spam" / "not spam".
    After training, feed it any new email and it predicts the category.
  </div>

  <hr/>

  <!-- SECTION 3 -->
  <h2 id="steps">
    <span class="icon orange">🗂️</span>
    Step-by-Step Workflow
  </h2>

  <div class="steps">
    <div class="step">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>Collect & Prepare Data</strong>
        <p>Gather a labeled dataset. Clean missing values, remove duplicates, handle outliers, and ensure labels are accurate.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong>Feature Engineering</strong>
        <p>Select, transform, and create relevant input features. Encode categorical variables, normalize numeric ones, and extract meaningful signals.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong>Split the Dataset</strong>
        <p>Divide data into <code>train</code>, <code>validation</code>, and <code>test</code> sets — typically 70 / 15 / 15 or 80 / 10 / 10 — to evaluate generalization.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-num">4</div>
      <div class="step-body">
        <strong>Choose & Train a Model</strong>
        <p>Select an algorithm suited to the task. Fit it on the training set so it learns the mapping from features to labels.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-num">5</div>
      <div class="step-body">
        <strong>Evaluate & Tune</strong>
        <p>Measure performance using appropriate metrics. Tune hyperparameters using the validation set via grid search or random search.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-num">6</div>
      <div class="step-body">
        <strong>Deploy & Monitor</strong>
        <p>Deploy the final model to production. Monitor for data drift and retrain periodically to maintain accuracy.</p>
      </div>
    </div>
  </div>

  <hr/>

  <!-- SECTION 4 -->
  <h2 id="types">
    <span class="icon purple">🧩</span>
    Types of Supervised Learning
  </h2>

  <p>Supervised learning tasks split into two major families based on the nature of the output label:</p>

  <div class="type-grid">
    <div class="type-card c1">
      <div class="type-tag">Type 01</div>
      <h3>Binary Classification</h3>
      <p>Predict one of exactly two possible classes. The output is a discrete label.</p>
      <div class="examples">
        <span class="ex-tag">Spam detection</span>
        <span class="ex-tag">Fraud detection</span>
        <span class="ex-tag">Disease diagnosis</span>
      </div>
    </div>
    <div class="type-card c2">
      <div class="type-tag">Type 02</div>
      <h3>Multi-class Classification</h3>
      <p>Predict one label from three or more mutually exclusive categories.</p>
      <div class="examples">
        <span class="ex-tag">Handwritten digits</span>
        <span class="ex-tag">Image recognition</span>
        <span class="ex-tag">Sentiment (3-class)</span>
      </div>
    </div>
    <div class="type-card c3">
      <div class="type-tag">Type 03</div>
      <h3>Regression</h3>
      <p>Predict a continuous numeric value rather than a discrete category.</p>
      <div class="examples">
        <span class="ex-tag">House price</span>
        <span class="ex-tag">Stock forecast</span>
        <span class="ex-tag">Temperature</span>
      </div>
    </div>
    <div class="type-card c4">
      <div class="type-tag">Type 04</div>
      <h3>Multi-label Classification</h3>
      <p>Assign multiple non-exclusive labels to a single input simultaneously.</p>
      <div class="examples">
        <span class="ex-tag">Image tagging</span>
        <span class="ex-tag">Document topics</span>
        <span class="ex-tag">Gene function</span>
      </div>
    </div>
  </div>

  <hr/>

  <!-- SECTION 5 -->
  <h2 id="algorithms">
    <span class="icon green">📐</span>
    Common Algorithms
  </h2>

  <table>
    <thead>
      <tr>
        <th>Algorithm</th>
        <th>Task</th>
        <th>Key Strength</th>
        <th>Complexity</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Linear Regression</strong></td>
        <td class="tag-orange">Regression</td>
        <td>Fast, interpretable baseline</td>
        <td class="tag-green">Low</td>
      </tr>
      <tr>
        <td><strong>Logistic Regression</strong></td>
        <td class="tag-blue">Classification</td>
        <td>Probabilistic output, fast</td>
        <td class="tag-green">Low</td>
      </tr>
      <tr>
        <td><strong>Decision Tree</strong></td>
        <td class="tag-blue">Both</td>
        <td>Highly interpretable, no scaling needed</td>
        <td class="tag-green">Low</td>
      </tr>
      <tr>
        <td><strong>Random Forest</strong></td>
        <td class="tag-blue">Both</td>
        <td>Robust, handles noise well</td>
        <td class="tag-orange">Medium</td>
      </tr>
      <tr>
        <td><strong>SVM</strong></td>
        <td class="tag-blue">Both</td>
        <td>Strong on high-dim data</td>
        <td class="tag-orange">Medium</td>
      </tr>
      <tr>
        <td><strong>k-Nearest Neighbors</strong></td>
        <td class="tag-blue">Both</td>
        <td>Simple, no training phase</td>
        <td class="tag-green">Low</td>
      </tr>
      <tr>
        <td><strong>Gradient Boosting (XGBoost)</strong></td>
        <td class="tag-blue">Both</td>
        <td>State-of-the-art on tabular data</td>
        <td style="color:var(--accent4)">High</td>
      </tr>
      <tr>
        <td><strong>Neural Networks</strong></td>
        <td class="tag-blue">Both</td>
        <td>Universal approximator, scales with data</td>
        <td style="color:var(--accent4)">Very High</td>
      </tr>
    </tbody>
  </table>

  <hr/>

  <!-- SECTION 6 -->
  <h2 id="code">
    <span class="icon blue">💻</span>
    Code Example
  </h2>

  <p>A complete end-to-end supervised learning workflow using <code>scikit-learn</code>:</p>

  <pre><code><span class="cmt"># ── Supervised Learning: Classification Example ──────────────────</span>
<span class="kw">from</span> sklearn.datasets <span class="kw">import</span> <span class="fn">load_iris</span>
<span class="kw">from</span> sklearn.model_selection <span class="kw">import</span> <span class="fn">train_test_split</span>
<span class="kw">from</span> sklearn.preprocessing <span class="kw">import</span> <span class="cls">StandardScaler</span>
<span class="kw">from</span> sklearn.ensemble <span class="kw">import</span> <span class="cls">RandomForestClassifier</span>
<span class="kw">from</span> sklearn.metrics <span class="kw">import</span> <span class="fn">accuracy_score</span>, <span class="fn">classification_report</span>

<span class="cmt"># Step 1 — Load dataset</span>
data = <span class="fn">load_iris</span>()
X, y = data.data, data.target

<span class="cmt"># Step 2 — Train / Test split (80 / 20)</span>
X_train, X_test, y_train, y_test = <span class="fn">train_test_split</span>(
    X, y, test_size=<span class="num">0.2</span>, random_state=<span class="num">42</span>
)

<span class="cmt"># Step 3 — Feature scaling</span>
scaler = <span class="cls">StandardScaler</span>()
X_train = scaler.<span class="fn">fit_transform</span>(X_train)
X_test  = scaler.<span class="fn">transform</span>(X_test)

<span class="cmt"># Step 4 — Train model</span>
model = <span class="cls">RandomForestClassifier</span>(n_estimators=<span class="num">100</span>, random_state=<span class="num">42</span>)
model.<span class="fn">fit</span>(X_train, y_train)

<span class="cmt"># Step 5 — Evaluate</span>
y_pred = model.<span class="fn">predict</span>(X_test)
<span class="fn">print</span>(<span class="str">f"Accuracy: {accuracy_score(y_test, y_pred):.4f}"</span>)
<span class="fn">print</span>(<span class="fn">classification_report</span>(y_test, y_pred, target_names=data.target_names))
</code></pre>

  <hr/>

  <!-- SECTION 7 -->
  <h2 id="metrics">
    <span class="icon orange">📊</span>
    Evaluation Metrics
  </h2>

  <h3>Classification Metrics</h3>
  <ul>
    <li><strong>Accuracy</strong> — Fraction of correct predictions. Best for balanced classes.</li>
    <li><strong>Precision</strong> — Of predicted positives, how many are truly positive?</li>
    <li><strong>Recall (Sensitivity)</strong> — Of actual positives, how many were caught?</li>
    <li><strong>F1-Score</strong> — Harmonic mean of precision and recall.</li>
    <li><strong>ROC-AUC</strong> — Area under the Receiver Operating Characteristic curve.</li>
    <li><strong>Confusion Matrix</strong> — Full breakdown of TP, FP, TN, FN.</li>
  </ul>

  <h3>Regression Metrics</h3>
  <ul>
    <li><strong>MAE</strong> — Mean Absolute Error. Robust to outliers.</li>
    <li><strong>MSE / RMSE</strong> — Mean / Root Mean Squared Error. Penalizes large errors.</li>
    <li><strong>R² (R-squared)</strong> — Proportion of variance explained by the model.</li>
    <li><strong>MAPE</strong> — Mean Absolute Percentage Error. Scale-independent.</li>
  </ul>

  <div class="callout orange">
    <strong>⚠️ Choosing the Right Metric</strong>
    Never rely solely on accuracy for imbalanced datasets. Prefer F1-Score, ROC-AUC,
    or precision-recall curves when one class is much rarer than the other.
  </div>

  <hr/>

  <!-- SECTION 8 -->
  <h2 id="pros-cons">
    <span class="icon purple">⚖️</span>
    Pros &amp; Cons
  </h2>

  <div style="display:grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 18px;">
    <div class="callout green" style="margin:0">
      <strong>✅ Advantages</strong>
      <ul style="margin:8px 0 0; padding-left:16px;">
        <li>Clear objective and measurable performance</li>
        <li>Wide variety of well-understood algorithms</li>
        <li>Strong theoretical foundations</li>
        <li>Works well when labeled data is available</li>
        <li>Interpretable models exist (e.g., linear, tree-based)</li>
      </ul>
    </div>
    <div class="callout purple" style="margin:0">
      <strong>❌ Limitations</strong>
      <ul style="margin:8px 0 0; padding-left:16px;">
        <li>Requires large amounts of <em>labeled</em> data</li>
        <li>Labeling is expensive and time-consuming</li>
        <li>May overfit with small datasets</li>
        <li>Struggles with out-of-distribution inputs</li>
        <li>Label quality directly affects model quality</li>
      </ul>
    </div>
  </div>

  <hr style="margin-top:48px"/>

  <footer>
    <span>📄 supervised-learning/README.html</span>
    <span>Built with scikit-learn · Python 3.9+</span>
    <span>License: MIT</span>
  </footer>

</div>
</body>
</html>
