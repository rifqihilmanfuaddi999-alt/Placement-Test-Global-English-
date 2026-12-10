# Placement-Test-Global-English-[placementtttt.html](https://github.com/user-attachments/files/36136423/placementtttt.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CEFR English Level Assessment (4 Skills × 10 Questions)</title>
  <style>
    :root {
      --bg: #f4f7fb;
      --surface: #ffffff;
      --surface-alt: #eef3f9;
      --text: #162032;
      --muted: #526077;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #dbeafe;
      --success: #15803d;
      --success-soft: #dcfce7;
      --danger: #b91c1c;
      --danger-soft: #fee2e2;
      --border: #dbe3ef;
      --radius: 14px;
      --shadow: 0 10px 25px -5px rgba(22, 32, 50, 0.08), 0 4px 10px -6px rgba(22, 32, 50, 0.04);
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    .container {
      max-width: 980px;
      margin: 0 auto;
      padding: 24px 18px 64px;
    }

    header.hero {
      background: linear-gradient(135deg, #0f172a 0%, #1d4ed8 100%);
      color: #ffffff;
      border-radius: 18px;
      padding: 28px;
      box-shadow: var(--shadow);
      margin-bottom: 20px;
    }

    header.hero .badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      margin-bottom: 10px;
    }

    header.hero h1 {
      margin: 0 0 8px;
      font-size: clamp(1.5rem, 3.2vw, 2.2rem);
      line-height: 1.2;
    }

    header.hero p {
      margin: 0;
      color: rgba(255, 255, 255, 0.92);
      font-size: 0.98rem;
      max-width: 780px;
    }

    .meta-strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 12px;
      margin-top: 18px;
    }

    .meta-chip {
      background: rgba(255, 255, 255, 0.12);
      border-radius: 10px;
      padding: 10px 14px;
      font-size: 0.88rem;
    }

    .meta-chip strong {
      display: block;
      font-size: 1.05rem;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
      box-shadow: var(--shadow);
      margin-bottom: 18px;
    }

    .sticky-progress {
      position: sticky;
      top: 10px;
      z-index: 20;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 18px;
      margin-bottom: 20px;
      box-shadow: 0 6px 18px rgba(22, 32, 50, 0.07);
    }

    .progress-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 8px;
      font-size: 0.9rem;
      font-weight: 600;
    }

    .progress-bar-bg {
      height: 10px;
      background: var(--surface-alt);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #2563eb, #0ea5e9);
      transition: width 0.25s ease;
    }

    .skill-nav {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
    }

    .skill-jump {
      text-decoration: none;
      font-size: 0.82rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--surface-alt);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .skill-jump:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    .section-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: baseline;
      gap: 8px;
      border-bottom: 2px solid var(--surface-alt);
      padding-bottom: 10px;
      margin-bottom: 18px;
    }

    .section-header h2 {
      margin: 0;
      font-size: 1.3rem;
    }

    .section-sub {
      color: var(--muted);
      font-size: 0.88rem;
    }

    .question-box {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px 18px;
      margin-bottom: 14px;
      background: #fcfdff;
    }

    .question-box.unanswered {
      border-color: #f59e0b;
      background: #fffbeb;
    }

    .q-meta {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
      font-size: 0.82rem;
    }

    .q-num {
      font-weight: 700;
      color: var(--primary);
    }

    .level-tag {
      background: var(--primary-soft);
      color: var(--primary);
      padding: 2px 9px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.76rem;
    }

    .stimulus-box {
      background: var(--surface-alt);
      border-left: 4px solid var(--primary);
      border-radius: 8px;
      padding: 12px 14px;
      margin: 10px 0 12px;
      font-size: 0.96rem;
    }

    .audio-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin: 10px 0 12px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      border: none;
      border-radius: 10px;
      padding: 10px 16px;
      font-size: 0.94rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease, transform 0.08s ease, opacity 0.15s ease;
    }

    .btn:active:not(:disabled) {
      transform: scale(0.99);
    }

    .btn:disabled {
      opacity: 0.55;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--primary);
      color: #ffffff;
    }

    .btn-primary:hover:not(:disabled) {
      background: var(--primary-hover);
    }

    .btn-secondary {
      background: var(--surface-alt);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 8px 13px;
      font-size: 0.88rem;
    }

    .btn-secondary:hover:not(:disabled) {
      background: #e2e8f0;
    }

    .btn-export {
      background: #0f766e;
      color: #ffffff;
    }

    .btn-export:hover:not(:disabled) {
      background: #115e59;
    }

    .audio-status {
      font-size: 0.85rem;
      color: var(--muted);
      font-weight: 500;
    }

    .q-prompt {
      font-weight: 600;
      margin: 8px 0 10px;
      font-size: 1rem;
    }

    .options-list {
      display: grid;
      gap: 8px;
    }

    .option-label {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 9px;
      background: #ffffff;
      cursor: pointer;
      transition: border-color 0.15s ease, background 0.15s ease;
      font-size: 0.95rem;
    }

    .option-label:hover {
      border-color: var(--primary);
      background: #f8faff;
    }

    .option-label input[type="radio"] {
      margin-top: 3px;
      accent-color: var(--primary);
    }

    .actions-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-top: 8px;
    }

    .validation-msg {
      color: var(--danger);
      font-weight: 600;
      font-size: 0.92rem;
    }

    #results-section {
      display: none;
    }

    .level-banner {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      background: linear-gradient(135deg, #eff6ff 0%, #e0f2fe 100%);
      border: 1px solid #bfdbfe;
      border-radius: 14px;
      padding: 20px;
      margin-bottom: 18px;
    }

    .cefr-badge {
      font-size: 2rem;
      font-weight: 800;
      color: var(--primary);
      background: #ffffff;
      border: 2px solid #93c5fd;
      border-radius: 14px;
      padding: 10px 20px;
      line-height: 1.15;
      text-align: center;
      min-width: 145px;
    }

    .cefr-badge span {
      display: block;
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--muted);
      letter-spacing: 0.04em;
      text-transform: uppercase;
      margin-top: 4px;
    }

    .skill-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }

    .skill-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      background: var(--surface);
    }

    .skill-card h4 {
      margin: 0 0 4px;
      font-size: 0.95rem;
      color: var(--muted);
    }

    .skill-card .score-line {
      font-size: 1.2rem;
      font-weight: 700;
    }

    .skill-card .sub-note {
      font-size: 0.82rem;
      color: var(--muted);
      margin-top: 2px;
    }

    .explanation-box {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px 18px;
      margin-bottom: 16px;
    }

    .explanation-box h3 {
      margin: 0 0 8px;
      font-size: 1.08rem;
    }

    .descriptor-list {
      margin: 8px 0 0;
      padding-left: 20px;
    }

    .descriptor-list li {
      margin-bottom: 6px;
    }

    .review-item {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 14px;
      margin-bottom: 10px;
      font-size: 0.92rem;
    }

    .review-item.correct {
      border-left: 4px solid var(--success);
      background: #f0fdf4;
    }

    .review-item.incorrect {
      border-left: 4px solid var(--danger);
      background: #fef2f2;
    }

    .status-pill {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
    }

    .status-pill.ok {
      background: var(--success-soft);
      color: var(--success);
    }

    .status-pill.no {
      background: var(--danger-soft);
      color: var(--danger);
    }

    .student-info-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 12px;
      margin-top: 10px;
    }

    .field-group label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 4px;
      color: var(--muted);
    }

    .field-group input,
    .field-group select {
      width: 100%;
      padding: 9px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.95rem;
      background: #ffffff;
    }

    @media print {
      .sticky-progress, .no-print {
        display: none !important;
      }
      body {
        background: #ffffff;
      }
      .card {
        box-shadow: none;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="hero">
      <div class="badge">Global English • 4 Skills × 10 Varied-Level Questions</div>
      <h1>English Assessment Level Test</h1>
      <p>
        Tested across <strong>Listening</strong> (10), <strong>Reading</strong> (10), <strong>Grammar</strong> (10),
        and <strong>Vocabulary</strong> (10)—<strong>40 questions total</strong>. Within each skill, questions
        progress in difficulty from <strong>A1 to C1</strong>. Each listening clip plays <strong>once only</strong>
        with enhanced natural voice selection and no audio script displayed.
      </p>
      <div class="meta-strip">
        <div class="meta-chip"><strong>10 per Skill</strong>40 Questions Total</div>
        <div class="meta-chip"><strong>A1 → C1 Difficulty</strong>Graded Inside Every Skill</div>
        <div class="meta-chip"><strong>Enhanced Audio (1x)</strong>Natural Voice + Cue Chime</div>
        <div class="meta-chip"><strong>PDF &amp; CSV Export</strong>Download Full Test Result</div>
      </div>
    </header>

    <div class="sticky-progress no-print">
      <div class="progress-top">
        <span id="progress-text">Answered: 0 / 40 questions</span>
        <span id="progress-percent">0%</span>
      </div>
      <div class="progress-bar-bg">
        <div class="progress-bar-fill" id="progress-bar"></div>
      </div>
      <div class="skill-nav">
        <a class="skill-jump" href="#skill-listening">Listening (10)</a>
        <a class="skill-jump" href="#skill-reading">Reading (10)</a>
        <a class="skill-jump" href="#skill-grammar">Grammar (10)</a>
        <a class="skill-jump" href="#skill-vocabulary">Vocabulary (10)</a>
      </div>
    </div>

    <section class="card no-print" id="student-card">
      <h2 style="margin: 0 0 4px; font-size: 1.15rem;">Student Details &amp; Audio Setup</h2>
      <p style="margin: 0 0 8px; color: var(--muted); font-size: 0.9rem;">
        Select an English voice if desired (auto-picks the clearest natural voice available). Each listening clip plays <strong>once only</strong>.
      </p>
      <div class="student-info-row">
        <div class="field-group">
          <label for="student-name">Student Name (Optional)</label>
          <input type="text" id="student-name" placeholder="e.g., Dimas Saputra" />
        </div>
        <div class="field-group">
          <label for="voice-select">English Audio Voice</label>
          <select id="voice-select">
            <option value="auto">Auto (Best Available English Voice)</option>
          </select>
        </div>
        <div class="field-group">
          <label for="test-date">Assessment Date</label>
          <input type="date" id="test-date" />
        </div>
      </div>
    </section>

    <form id="test-form" class="no-print">
      <div id="skills-container"></div>

      <div class="card">
        <div class="actions-bar">
          <div>
            <button type="submit" class="btn btn-primary" id="submit-btn">
              Submit &amp; Show My English Level
            </button>
            <button type="button" class="btn btn-secondary" id="reset-btn" style="margin-left: 8px; padding: 10px 14px;">
              Reset Test &amp; Audio
            </button>
          </div>
          <div class="validation-msg" id="validation-msg"></div>
        </div>
      </div>
    </form>

    <section id="results-section"></section>
  </div>

  <script>
    const SKILLS = [
      { key: "listening", title: "Part 1: Listening (10 Questions)", sub: "Difficulty increases from A1 to C1 • 1 play per clip • No scripts" },
      { key: "reading", title: "Part 2: Reading (10 Questions)", sub: "Difficulty increases from A1 to C1 • Short notices to complex texts" },
      { key: "grammar", title: "Part 3: Grammar (10 Questions)", sub: "Difficulty increases from A1 to C1 • Sentence & clause accuracy" },
      { key: "vocabulary", title: "Part 4: Vocabulary (10 Questions)", sub: "Difficulty increases from A1 to C1 • Meaning & precision in context" }
    ];

    const CEFR_EXPLANATIONS = {
      BELOW_A1: {
        badge: "Pre-A1",
        title: "Below A1 — Foundational Starter",
        summary:
          "You are in the early foundation stage of English. You are beginning to recognize basic words and simple structures, and will benefit from structured A1 practice across listening, reading, grammar, and vocabulary.",
        listening: "Focus on catching individual words, numbers, times, and very slow, clear basic phrases about yourself and immediate surroundings.",
        reading: "Practice recognizing familiar names, common labels, simple signs, and short basic sentences.",
        speakingWriting: "Build ability to say and write short basic phrases about where you live, people you know, and simple personal details.",
        nextGoal: "Start with core A1 words, basic present-tense sentences, and slow listening exercises."
      },
      A1: {
        badge: "A1",
        title: "A1 — Beginner",
        summary:
          "Your overall results match Global English Level A1. You can understand familiar words and very basic phrases when speech is slow and clear, read simple notices or short sentences, and use basic everyday language.",
        listening: "You recognize familiar words and very basic phrases concerning yourself, your family, and immediate concrete surroundings when people speak slowly and clearly.",
        reading: "You understand familiar names, words, and very simple sentences, such as on notices, posters, or in catalogues.",
        speakingWriting: "According to the Global English grid, A1 users interact simply when others speak slowly/help out, use simple phrases to describe where they live and people they know, and write short postcards or personal form entries.",
        nextGoal: "Work toward A2 by learning high-frequency phrases for shopping, local errands, routines, past actions, and short notes."
      },
      A2: {
        badge: "A2",
        title: "A2 — Waystage / Elementary",
        summary:
          "Your overall results match Global English Level A2. You understand high-frequency phrases on immediate personal topics, catch main points in short clear messages or announcements, and locate predictable details in simple texts.",
        listening: "You understand phrases and highest-frequency vocabulary related to immediate personal relevance (family, shopping, local area, work) and catch main points in short, clear, simple messages and announcements.",
        reading: "You read very short, simple texts, find specific predictable information in everyday materials (advertisements, prospectuses, menus, timetables), and understand short simple personal letters.",
        speakingWriting: "According to the Global English grid, A2 users handle simple routine exchanges, describe family, living conditions, education, and work in simple terms, and write short notes or simple personal letters.",
        nextGoal: "Progress toward B1 by connecting phrases to explain experiences, feelings, hopes, and brief reasons for opinions."
      },
      B1: {
        badge: "B1",
        title: "B1 — Threshold / Intermediate",
        summary:
          "Your overall results match Global English Level B1. You follow the main points of clear standard speech on familiar work, school, and leisure topics, understand everyday/job-related texts, and handle familiar situations independently.",
        listening: "You understand the main points of clear standard speech on familiar matters regularly encountered in work, school, and leisure, as well as slower/clearer programmes on personal or current topics.",
        reading: "You understand texts consisting mainly of high-frequency everyday or job-related language, and understand descriptions of events, feelings, and wishes in personal letters.",
        speakingWriting: "According to the Global English grid, B1 users handle most travel situations, enter unprepared conversation on familiar topics, connect phrases to describe experiences and ambitions, give brief reasons for opinions, and write simple connected text.",
        nextGoal: "Advance toward B2 by following extended arguments, reading articles with distinct viewpoints, and weighing pros and cons."
      },
      B2: {
        badge: "B2",
        title: "B2 — Vantage / Upper-Intermediate",
        summary:
          "Your overall results match Global English Level B2. You follow extended speech and lines of argument on reasonably familiar topics, read contemporary articles adopting specific attitudes or viewpoints, and command intermediate-to-upper-intermediate grammar and vocabulary.",
        listening: "You understand extended speech and lectures and follow even complex lines of argument when the topic is reasonably familiar, as well as most TV news, current affairs, and standard-dialect films.",
        reading: "You read articles and reports on contemporary problems where writers adopt particular attitudes or viewpoints, and understand contemporary literary prose.",
        speakingWriting: "According to the Global English grid, B2 users interact fluently and spontaneously with native speakers, sustain viewpoints and pros/cons on topical issues, and write clear, detailed texts, essays, or reports.",
        nextGoal: "Build toward C1 by catching implied relationships in loosely structured speech, recognizing stylistic shifts in long texts, and structuring nuanced arguments."
      },
      C1: {
        badge: "C1",
        title: "C1 — Effective Operational Proficiency / Advanced",
        summary:
          "Your overall results match Global English Level C1. You understand extended speech even when relationships are implied rather than explicitly signalled, read long complex factual or literary texts with stylistic awareness, and handle advanced grammar and vocabulary.",
        listening: "You understand extended speech even when not clearly structured and when relationships are only implied rather than explicitly signalled, and follow TV programmes and films without much effort.",
        reading: "You understand long and complex factual and literary texts, appreciate distinctions of style, and read specialized articles and longer technical instructions even outside your own field.",
        speakingWriting: "According to the Global English grid, C1 users express themselves fluently and spontaneously without obvious searching for words, use language flexibly socially and professionally, and write clear, well-structured letters, essays, or reports highlighting salient issues.",
        nextGoal: "Consolidate C1 mastery and aim toward C2 effortless comprehension of fast native speech, abstract/idiomatic usage, and subtle persuasion."
      }
    };

    const QUESTIONS = [
      // ================= LISTENING (10 QUESTIONS: A1 -> C1) =================
      {
        id: "L1", skill: "listening", level: "A1", rate: 0.84, pitch: 1.02,
        audioText: "Hello, my name is Tariq. I have two brothers, and I live in a small house.",
        prompt: "How many brothers does Tariq have?",
        options: ["Two brothers", "One brother", "Three brothers", "No brothers"],
        answer: 0
      },
      {
        id: "L2", skill: "listening", level: "A1", rate: 0.85, pitch: 0.99,
        audioText: "My favorite color is green, and I drink tea every morning.",
        prompt: "What does the speaker drink every morning?",
        options: ["Tea", "Coffee", "Milk", "Orange juice"],
        answer: 0
      },
      {
        id: "L3", skill: "listening", level: "A2", rate: 0.9, pitch: 1.01,
        audioText: "Excuse me. The post office is next to the bank on Main Street, and it opens at eight-thirty.",
        prompt: "Where is the post office located?",
        options: ["Next to the bank on Main Street", "Across from the train station", "Inside the shopping mall", "Behind the city library"],
        answer: 0
      },
      {
        id: "L4", skill: "listening", level: "A2", rate: 0.92, pitch: 0.98,
        audioText: "We planned to have lunch in the park today, but it started raining, so we ate at a small noodle shop instead.",
        prompt: "Why did they eat at a noodle shop instead of the park?",
        options: ["Because it started raining", "Because the park was closed for repairs", "Because they forgot their picnic basket", "Because the noodle shop was cheaper"],
        answer: 0
      },
      {
        id: "L5", skill: "listening", level: "B1", rate: 0.98, pitch: 1.01,
        audioText: "I switched to cycling to work last spring. Although it takes about the same time as the bus, I feel much more energetic when I arrive.",
        prompt: "What benefit does the speaker get from cycling to work?",
        options: ["Feeling more energetic upon arrival", "Arriving twice as fast as by bus", "Never having to buy a bike", "Avoiding all outdoor weather"],
        answer: 0
      },
      {
        id: "L6", skill: "listening", level: "B1", rate: 0.98, pitch: 1.0,
        audioText: "Before our trip to Kyoto, I spent two months practicing basic Japanese phrases so I could order food and ask for directions politely.",
        prompt: "Why did the speaker practice Japanese phrases before the trip?",
        options: ["To order food and ask for directions politely", "To translate legal contracts", "To pass a university teaching exam", "To write a travel novel"],
        answer: 0
      },
      {
        id: "L7", skill: "listening", level: "B2", rate: 1.03, pitch: 0.99,
        audioText: "Replacing paper receipts with digital ones saves trees and reduces clutter, yet it can be inconvenient when a phone battery dies right before a warranty check.",
        prompt: "What drawback of digital receipts does the speaker point out?",
        options: ["A dead phone battery can cause trouble during warranty checks", "They cannot be stored on any computer", "They cost more to print than paper", "Stores refuse to issue them legally"],
        answer: 0
      },
      {
        id: "L8", skill: "listening", level: "B2", rate: 1.03, pitch: 1.01,
        audioText: "The museum's new interactive exhibit draws younger visitors who rarely browse traditional display cases, though curators still debate whether sound effects distract from quiet reflection.",
        prompt: "What debate exists among curators regarding the new exhibit?",
        options: ["Whether sound effects distract from quiet reflection", "Whether ticket prices are set too low", "Whether the building needs a new roof", "Whether the exhibit should close on weekends"],
        answer: 0
      },
      {
        id: "L9", skill: "listening", level: "C1", rate: 1.08, pitch: 0.98,
        audioText: "The memo promised 'streamlined reporting,' which in practice meant filling out three separate spreadsheets instead of one—a textbook example of bureaucratic efficiency in name only.",
        prompt: "How does the speaker view the 'streamlined reporting' change?",
        options: ["As creating more paperwork despite sounding efficient", "As a major time-saver for everyone", "As an unrelated software upgrade", "As a permanent cancelation of reports"],
        answer: 0
      },
      {
        id: "L10", skill: "listening", level: "C1", rate: 1.08, pitch: 1.0,
        audioText: "While early commentators assumed the small coastal town would quickly gentrify once the ferry upgraded, rising housing costs actually pushed young local workers farther inland.",
        prompt: "What happened in contrast to early expectations?",
        options: ["Higher housing costs drove young local workers further inland", "The ferry service shut down immediately", "All coastal homes became public parks", "Local wages doubled overnight"],
        answer: 0
      },

      // ================= READING (10 QUESTIONS: A1 -> C1) =================
      {
        id: "R1", skill: "reading", level: "A1",
        passage: "SCHOOL NOTICE: The art club meets every Wednesday at 3:15 PM in Room 104.",
        prompt: "When does the art club meet?",
        options: ["Every Wednesday at 3:15 PM", "Every Monday at 9:00 AM", "Every Friday at 5:00 PM", "On Sunday mornings"],
        answer: 0
      },
      {
        id: "R2", skill: "reading", level: "A1",
        passage: "Anna has three apples, two bananas, and one bottle of water in her lunchbox.",
        prompt: "How many bananas does Anna have in her lunchbox?",
        options: ["Two", "Three", "One", "Four"],
        answer: 0
      },
      {
        id: "R3", skill: "reading", level: "A2",
        passage: "Hi Daniel, I'm running ten minutes late for our 2:00 PM study session at the cafe. Please order a glass of iced tea for me and save a table near the window. – Sari",
        prompt: "What does Sari ask Daniel to do while she is on her way?",
        options: ["Order iced tea for her and save a window table", "Pay for her train ticket", "Cancel the study session", "Move to a different cafe"],
        answer: 0
      },
      {
        id: "R4", skill: "reading", level: "A2",
        passage: "CITY POOL PASS: Monthly pass is $25. Single entry is $4. Swimming caps are required in the main pool.",
        prompt: "What is required in the main pool?",
        options: ["A swimming cap", "A monthly pass only", "A personal trainer", "Scuba gear"],
        answer: 0
      },
      {
        id: "R5", skill: "reading", level: "B1",
        passage: "Dear Leo, I finally passed my driving test on the second try! I'm still a bit cautious on busy roundabouts, but having a car will make visiting my grandparents much easier.",
        prompt: "Why is passing the driving test helpful to Leo's friend?",
        options: ["It makes visiting grandparents easier", "It guarantees a promotion at work", "It eliminates all traffic rules", "It means never walking again"],
        answer: 0
      },
      {
        id: "R6", skill: "reading", level: "B1",
        passage: "Many small bookstores survive by hosting weekly book clubs and local author talks, turning a quiet shop into a neighborhood gathering place rather than competing solely on price.",
        prompt: "How do many small bookstores attract their community?",
        options: ["By hosting book clubs and author talks as a gathering space", "By selling items at zero profit", "By closing during evenings and weekends", "By removing all fiction shelves"],
        answer: 0
      },
      {
        id: "R7", skill: "reading", level: "B2",
        passage: "Although fast-fashion brands can bring new silhouettes to market within weeks, critics warn that rapid turnover encourages disposable habits and strains textile waste systems.",
        prompt: "What concern do critics raise about fast fashion?",
        options: ["Rapid turnover promotes disposable habits and strains waste systems", "Designs take too many years to reach stores", "Clothing is made exclusively from natural silk", "Prices are too high for ordinary shoppers"],
        answer: 0
      },
      {
        id: "R8", skill: "reading", level: "B2",
        passage: "Working from home has given many parents greater scheduling flexibility, yet some report feeling 'always on' when evening messages blur the boundary between job and family life.",
        prompt: "What challenge do some remote-working parents experience?",
        options: ["Evening messages blur work and family boundaries, making them feel 'always on'", "They have no control over their daytime schedule", "They cannot use video calls", "They are required to commute three hours each way"],
        answer: 0
      },
      {
        id: "R9", skill: "reading", level: "C1",
        passage: "While the city's heritage grant successfully restored nineteenth-century facades, preservationists noted that rising commercial rents gradually displaced the independent craftspeople who gave the district its character.",
        prompt: "What unintended outcome did preservationists point out?",
        options: ["Rising rents pushed out independent craftspeople despite facade restoration", "The nineteenth-century buildings were demolished", "Tourists stopped visiting the district completely", "Commercial rents fell to historic lows"],
        answer: 0
      },
      {
        id: "R10", skill: "reading", level: "C1",
        passage: "Scientific consensus rarely emerges from a single dramatic experiment; more often, it crystallizes gradually as independent teams replicate findings, refine methods, and resolve anomalies.",
        prompt: "How does scientific consensus typically develop according to the passage?",
        options: ["Gradually through independent replication, refined methods, and resolving anomalies", "Instantly from one isolated experiment", "By ignoring anomalies and avoiding replication", "Through public voting on opinions"],
        answer: 0
      },

      // ================= GRAMMAR (10 QUESTIONS: A1 -> C1) =================
      {
        id: "G1", skill: "grammar", level: "A1",
        prompt: "Where _____ your friends from?",
        options: ["are", "is", "am", "be"],
        answer: 0
      },
      {
        id: "G2", skill: "grammar", level: "A1",
        prompt: "He _____ breakfast at 7:00 AM every day.",
        options: ["eats", "eat", "eating", "is eat"],
        answer: 0
      },
      {
        id: "G3", skill: "grammar", level: "A2",
        prompt: "Did you _____ the movie last night?",
        options: ["watch", "watched", "watching", "watches"],
        answer: 0
      },
      {
        id: "G4", skill: "grammar", level: "A2",
        prompt: "There aren't _____ apples left in the basket.",
        options: ["any", "much", "an", "a"],
        answer: 0
      },
      {
        id: "G5", skill: "grammar", level: "B1",
        prompt: "I have lived in this town _____ six years.",
        options: ["for", "since", "during", "ago"],
        answer: 0
      },
      {
        id: "G6", skill: "grammar", level: "B1",
        prompt: "If I _____ more free time, I would learn to play the guitar.",
        options: ["had", "have", "will have", "am having"],
        answer: 0
      },
      {
        id: "G7", skill: "grammar", level: "B2",
        prompt: "By next June, she _____ her engineering degree.",
        options: ["will have completed", "completes", "is completing", "has complete"],
        answer: 0
      },
      {
        id: "G8", skill: "grammar", level: "B2",
        prompt: "The proposal, _____ was submitted yesterday, is under review.",
        options: ["which", "what", "who", "whom"],
        answer: 0
      },
      {
        id: "G9", skill: "grammar", level: "C1",
        prompt: "Seldom _____ such a thorough investigation into municipal spending.",
        options: ["has there been", "there has been", "was there being", "it has been"],
        answer: 0
      },
      {
        id: "G10", skill: "grammar", level: "C1",
        prompt: "Had the team acted more decisively, the disruption _____ far less severe.",
        options: ["would have been", "will be", "is", "would be"],
        answer: 0
      },

      // ================= VOCABULARY (10 QUESTIONS: A1 -> C1) =================
      {
        id: "V1", skill: "vocabulary", level: "A1",
        prompt: "Please open your _____ to page twelve and read the first line.",
        options: ["book", "shoe", "spoon", "hat"],
        answer: 0
      },
      {
        id: "V2", skill: "vocabulary", level: "A1",
        prompt: "It is very hot today. Let's turn on the _____.",
        options: ["fan", "blanket", "coat", "scarf"],
        answer: 0
      },
      {
        id: "V3", skill: "vocabulary", level: "A2",
        prompt: "Don't forget to _____ the lights before you leave the room.",
        options: ["turn off", "put on", "look for", "fill out"],
        answer: 0
      },
      {
        id: "V4", skill: "vocabulary", level: "A2",
        prompt: "The hotel room is very _____; it has a comfortable bed and a quiet view.",
        options: ["pleasant", "crowded", "noisy", "broken"],
        answer: 0
      },
      {
        id: "V5", skill: "vocabulary", level: "B1",
        prompt: "He was _____ to accept the job at first because it required moving abroad.",
        options: ["hesitant", "eager", "certain", "generous"],
        answer: 0
      },
      {
        id: "V6", skill: "vocabulary", level: "B1",
        prompt: "Good communication helps _____ misunderstandings among team members.",
        options: ["prevent", "invent", "postpone", "multiply"],
        answer: 0
      },
      {
        id: "V7", skill: "vocabulary", level: "B2",
        prompt: "The new software significantly _____ our workflow by automating routine checks.",
        options: ["streamlined", "hindered", "obscured", "jeopardized"],
        answer: 0
      },
      {
        id: "V8", skill: "vocabulary", level: "B2",
        prompt: "Her argument was _____ backed by clear evidence from three independent studies.",
        options: ["compellingly", "vaguely", "reluctantly", "casually"],
        answer: 0
      },
      {
        id: "V9", skill: "vocabulary", level: "C1",
        prompt: "The diplomat chose his words with _____ care so as not to escalate the dispute.",
        options: ["scrupulous", "flippant", "haphazard", "ostentatious"],
        answer: 0
      },
      {
        id: "V10", skill: "vocabulary", level: "C1",
        prompt: "Even after months of negotiation, a wide _____ remained between both sides' core demands.",
        options: ["chasm", "reprieve", "conduit", "catalyst"],
        answer: 0
      }
    ];

    const playedAudioSet = new Set();
    let isSpeaking = false;
    let latestEvalData = null;
    let availableEnglishVoices = [];
    let audioCtx = null;

    const skillsContainer = document.getElementById("skills-container");
    const testForm = document.getElementById("test-form");
    const resultsSection = document.getElementById("results-section");
    const progressText = document.getElementById("progress-text");
    const progressPercent = document.getElementById("progress-percent");
    const progressBar = document.getElementById("progress-bar");
    const validationMsg = document.getElementById("validation-msg");
    const voiceSelect = document.getElementById("voice-select");

    document.getElementById("test-date").valueAsDate = new Date();

    function scoreVoiceQuality(voice) {
      const name = (voice.name || "").toLowerCase();
      const lang = (voice.lang || "").toLowerCase();
      let score = 0;
      if (lang.startsWith("en")) score += 10;
      if (lang === "en-us" || lang === "en-gb") score += 5;
      if (name.includes("natural") || name.includes("neural") || name.includes("online")) score += 25;
      if (name.includes("google") || name.includes("samantha") || name.includes("daniel") || name.includes("aria") || name.includes("guy")) score += 15;
      if (name.includes("espeak")) score -= 20;
      return score;
    }

    function populateVoices() {
      if (!("speechSynthesis" in window)) return;
      const allVoices = window.speechSynthesis.getVoices() || [];
      availableEnglishVoices = allVoices
        .filter((v) => (v.lang || "").toLowerCase().startsWith("en"))
        .sort((a, b) => scoreVoiceQuality(b) - scoreVoiceQuality(a));

      const currentVal = voiceSelect.value;
      voiceSelect.innerHTML = `<option value="auto">Auto (Best Available English Voice)</option>`;

      availableEnglishVoices.forEach((v, idx) => {
        const opt = document.createElement("option");
        opt.value = String(idx);
        opt.textContent = `${v.name} (${v.lang})`;
        voiceSelect.appendChild(opt);
      });

      if ([...voiceSelect.options].some((o) => o.value === currentVal)) {
        voiceSelect.value = currentVal;
      }
    }

    function pickBestVoice() {
      if (!availableEnglishVoices.length) {
        populateVoices();
      }
      if (voiceSelect.value !== "auto") {
        const idx = Number(voiceSelect.value);
        if (availableEnglishVoices[idx]) return availableEnglishVoices[idx];
      }
      return availableEnglishVoices[0] || null;
    }

    function playReadyCue() {
      try {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) return Promise.resolve();
        if (!audioCtx) audioCtx = new AudioContextClass();
        if (audioCtx.state === "suspended") audioCtx.resume();

        return new Promise((resolve) => {
          const now = audioCtx.currentTime;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();

          osc.type = "sine";
          osc.frequency.setValueAtTime(587.33, now);
          osc.frequency.setValueAtTime(783.99, now + 0.11);

          gain.gain.setValueAtTime(0.0001, now);
          gain.gain.exponentialRampToValueAtTime(0.05, now + 0.02);
          gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.24);

          osc.connect(gain);
          gain.connect(audioCtx.destination);

          osc.start(now);
          osc.stop(now + 0.25);
          osc.onended = () => setTimeout(resolve, 140);
        });
      } catch (_) {
        return Promise.resolve();
      }
    }

    function splitIntoPhrases(text) {
      return text
        .match(/[^.!?—,;]+[.!?—,;]?/g)
        ?.map((s) => s.trim())
        .filter(Boolean) || [text];
    }

    function renderTest() {
      skillsContainer.innerHTML = "";

      SKILLS.forEach((sk) => {
        const card = document.createElement("section");
        card.className = "card";
        card.id = `skill-${sk.key}`;

        const header = document.createElement("div");
        header.className = "section-header";
        header.innerHTML = `<h2>${sk.title}</h2><span class="section-sub">${sk.sub}</span>`;
        card.appendChild(header);

        const skillQs = QUESTIONS.filter((q) => q.skill === sk.key);

        skillQs.forEach((q, idx) => {
          const box = document.createElement("div");
          box.className = "question-box";
          box.id = `box-${q.id}`;

          let stimulusHtml = "";
          if (q.skill === "listening") {
            const used = playedAudioSet.has(q.id);
            stimulusHtml = `
              <div class="audio-controls">
                <button
                  type="button"
                  class="btn btn-secondary play-once-btn"
                  id="play-btn-${q.id}"
                  data-qid="${q.id}"
                  ${used ? "disabled" : ""}
                >
                  ${used ? "Audio Used (1/1 Play)" : "▶ Play Audio (1x Only)"}
                </button>
                <span class="audio-status" id="audio-status-${q.id}">
                  ${used ? "Single play limit reached for this clip." : "Can only be played once."}
                </span>
              </div>
            `;
          } else if (q.passage) {
            stimulusHtml = `<div class="stimulus-box">${q.passage}</div>`;
          }

          const optionsHtml = q.options
            .map(
              (opt, optIdx) => `
              <label class="option-label">
                <input type="radio" name="${q.id}" value="${optIdx}" />
                <span>${opt}</span>
              </label>
            `
            )
            .join("");

          box.innerHTML = `
            <div class="q-meta">
              <span class="q-num">Question ${idx + 1} of 10</span>
              <span class="level-tag">Level: ${q.level}</span>
            </div>
            ${stimulusHtml}
            <div class="q-prompt">${q.prompt}</div>
            <div class="options-list">${optionsHtml}</div>
          `;

          card.appendChild(box);
        });

        skillsContainer.appendChild(card);
      });

      bindEvents();
      updateProgress();
    }

    async function playSingleAudio(q) {
      if (playedAudioSet.has(q.id) || isSpeaking) return;

      playedAudioSet.add(q.id);
      isSpeaking = true;

      const btn = document.getElementById(`play-btn-${q.id}`);
      const statusEl = document.getElementById(`audio-status-${q.id}`);

      if (btn) {
        btn.disabled = true;
        btn.textContent = "Audio Used (1/1 Play)";
      }

      if (statusEl) statusEl.textContent = "Cueing audio (1 of 1 play)...";
      await playReadyCue();

      if (!("speechSynthesis" in window)) {
        isSpeaking = false;
        if (statusEl) statusEl.textContent = "Browser speech audio unavailable on this device (1/1 play used).";
        return;
      }

      window.speechSynthesis.cancel();
      const chosenVoice = pickBestVoice();
      const phrases = splitIntoPhrases(q.audioText);

      if (statusEl) {
        statusEl.textContent = chosenVoice
          ? `Playing via ${chosenVoice.name} (1 of 1 play)...`
          : "Playing now (1 of 1 play)...";
      }

      let currentIndex = 0;

      function speakNextPhrase() {
        if (currentIndex >= phrases.length) {
          isSpeaking = false;
          if (statusEl) statusEl.textContent = "Finished. Replay is locked (1/1 play used).";
          return;
        }

        const chunk = phrases[currentIndex];
        currentIndex += 1;

        const utterance = new SpeechSynthesisUtterance(chunk);
        utterance.lang = chosenVoice ? chosenVoice.lang : "en-US";
        if (chosenVoice) utterance.voice = chosenVoice;
        utterance.rate = q.rate || 1.0;
        utterance.pitch = q.pitch || 1.0;

        utterance.onend = () => {
          setTimeout(speakNextPhrase, 120);
        };

        utterance.onerror = () => {
          isSpeaking = false;
          if (statusEl) statusEl.textContent = "Playback stopped. Replay is locked (1/1 play used).";
        };

        window.speechSynthesis.speak(utterance);
      }

      speakNextPhrase();
    }

    function bindEvents() {
      document.querySelectorAll('input[type="radio"]').forEach((input) => {
        input.addEventListener("change", () => {
          const box = document.getElementById(`box-${input.name}`);
          if (box) box.classList.remove("unanswered");
          validationMsg.textContent = "";
          updateProgress();
        });
      });

      document.querySelectorAll(".play-once-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          const q = QUESTIONS.find((item) => item.id === btn.dataset.qid);
          if (q) playSingleAudio(q);
        });
      });
    }

    function updateProgress() {
      let answered = 0;
      QUESTIONS.forEach((q) => {
        if (document.querySelector(`input[name="${q.id}"]:checked`)) {
          answered++;
        }
      });
      const total = QUESTIONS.length;
      const pct = Math.round((answered / total) * 100);
      progressText.textContent = `Answered: ${answered} / ${total} questions`;
      progressPercent.textContent = `${pct}%`;
      progressBar.style.width = `${pct}%`;
    }

    function levelToCefr(pct) {
      if (pct >= 88) return "C1";
      if (pct >= 70) return "B2";
      if (pct >= 50) return "B1";
      if (pct >= 30) return "A2";
      if (pct >= 15) return "A1";
      return "BELOW_A1";
    }

    function evaluateAssessment() {
      const levelWeights = { A1: 1, A2: 2, B1: 3, B2: 4, C1: 5 };
      let earnedWeight = 0;
      let totalWeight = 0;

      const details = QUESTIONS.map((q) => {
        const w = levelWeights[q.level] || 1;
        totalWeight += w;
        const checked = document.querySelector(`input[name="${q.id}"]:checked`);
        const selected = checked ? Number(checked.value) : null;
        const isCorrect = selected === q.answer;
        const audioPlaysUsed = q.skill === "listening" ? (playedAudioSet.has(q.id) ? "1/1" : "0/1") : "N/A";
        if (isCorrect) earnedWeight += w;
        return { ...q, selected, isCorrect, audioPlaysUsed };
      });

      const totalCorrect = details.filter((d) => d.isCorrect).length;
      const weightedPct = (earnedWeight / totalWeight) * 100;
      const overallLevelKey = levelToCefr(weightedPct);

      const skillStats = SKILLS.map((sk) => {
        const items = details.filter((d) => d.skill === sk.key);
        const correct = items.filter((d) => d.isCorrect).length;
        let sEarned = 0;
        let sTotal = 0;
        items.forEach((it) => {
          const w = levelWeights[it.level] || 1;
          sTotal += w;
          if (it.isCorrect) sEarned += w;
        });
        const sPct = Math.round((sEarned / sTotal) * 100);
        const estKey = levelToCefr(sPct);
        const estLabel = estKey === "BELOW_A1" ? "Below A1" : estKey;
        return { ...sk, correct, total: items.length, sPct, estLabel };
      });

      return { details, skillStats, overallLevelKey, totalCorrect };
    }

    // ================= DIRECT CLIENT-SIDE PDF GENERATOR =================
    function toWinAnsiSafe(str) {
      return String(str ?? "")
        .replace(/[\u2018\u2019]/g, "'")
        .replace(/[\u201C\u201D]/g, '"')
        .replace(/[\u2013\u2014]/g, "-")
        .replace(/\u2022/g, "*")
        .replace(/[^\x20-\x7E]/g, " ");
    }

    function escapePdfText(str) {
      return toWinAnsiSafe(str)
        .replace(/\\/g, "\\\\")
        .replace(/\(/g, "\\(")
        .replace(/\)/g, "\\)");
    }

    function wrapPdfText(text, maxChars) {
      const clean = toWinAnsiSafe(text).replace(/\s+/g, " ").trim();
      if (!clean) return [""];
      const words = clean.split(" ");
      const lines = [];
      let current = "";
      for (const word of words) {
        if (!current) {
          current = word;
        } else if (current.length + 1 + word.length <= maxChars) {
          current += " " + word;
        } else {
          lines.push(current);
          current = word;
        }
      }
      if (current) lines.push(current);
      return lines;
    }

    function exportResultsToPdf(evalData) {
      const studentName = document.getElementById("student-name").value.trim() || "Student";
      const testDate = document.getElementById("test-date").value || new Date().toISOString().slice(0, 10);
      const profile = CEFR_EXPLANATIONS[evalData.overallLevelKey];

      const pages = [];
      let currentOps = [];
      let y = 785;
      const marginX = 46;
      const bottomY = 52;

      function startNewPage() {
        pages.push(currentOps.join("\n"));
        currentOps = [];
        y = 785;
        drawRect(0, 816, 595, 26, [0.11, 0.23, 0.37]);
        drawText("Global English Level Assessment Report (Continued)", marginX, 825, 9, true, [1, 1, 1]);
      }

      function ensureSpace(neededHeight) {
        if (y - neededHeight < bottomY) {
          startNewPage();
        }
      }

      function drawRect(x, rectY, w, h, rgb) {
        currentOps.push(`${rgb[0].toFixed(2)} ${rgb[1].toFixed(2)} ${rgb[2].toFixed(2)} rg`);
        currentOps.push(`${x} ${rectY} ${w} ${h} re f`);
      }

      function drawLine(x1, y1, x2, y2, rgb) {
        currentOps.push(`${rgb[0].toFixed(2)} ${rgb[1].toFixed(2)} ${rgb[2].toFixed(2)} RG`);
        currentOps.push(`0.8 w ${x1} ${y1} m ${x2} ${y2} l S`);
      }

      function drawText(text, x, textY, fontSize, isBold, rgb = [0.09, 0.13, 0.2]) {
        const fontKey = isBold ? "/F2" : "/F1";
        currentOps.push("BT");
        currentOps.push(`${fontKey} ${fontSize} Tf`);
        currentOps.push(`${rgb[0].toFixed(2)} ${rgb[1].toFixed(2)} ${rgb[2].toFixed(2)} rg`);
        currentOps.push(`1 0 0 1 ${x} ${textY} Tm`);
        currentOps.push(`(${escapePdfText(text)}) Tj`);
        currentOps.push("ET");
      }

      function drawParagraph(text, x, fontSize, isBold, maxChars, lineHeight, rgb = [0.09, 0.13, 0.2]) {
        const lines = wrapPdfText(text, maxChars);
        for (const line of lines) {
          ensureSpace(lineHeight);
          drawText(line, x, y, fontSize, isBold, rgb);
          y -= lineHeight;
        }
      }

      // Page 1 Header Banner
      drawRect(0, 752, 595, 90, [0.09, 0.17, 0.34]);
      drawText("GLOBAL ENGLISH * CEFR PLACEMENT ASSESSMENT", marginX, 814, 8.5, true, [0.75, 0.86, 1.0]);
      drawText("English Level Assessment Result Report", marginX, 792, 18, true, [1, 1, 1]);
      drawText(
        `Student: ${studentName}   |   Date: ${testDate}   |   Score: ${evalData.totalCorrect} / 40`,
        marginX,
        770,
        10,
        false,
        [0.9, 0.94, 1.0]
      );

      y = 726;

      // Overall Level Highlight Box
      drawRect(marginX, y - 54, 503, 62, [0.93, 0.96, 1.0]);
      drawText("OVERALL ASSIGNED CEFR LEVEL:", marginX + 12, y - 10, 8.5, true, [0.11, 0.31, 0.85]);
      drawText(profile.title, marginX + 12, y - 28, 14, true, [0.09, 0.13, 0.2]);
      drawText(
        `Total Score: ${evalData.totalCorrect} out of 40 questions across Listening, Reading, Grammar & Vocabulary`,
        marginX + 12,
        y - 45,
        9.5,
        false,
        [0.32, 0.38, 0.47]
      );
      y -= 72;

      // Section 1: Skill Breakdown
      drawText("1. Skill-by-Skill Performance (10 Varied-Level Questions Each)", marginX, y, 12, true, [0.11, 0.23, 0.37]);
      y -= 6;
      drawLine(marginX, y, 549, y, [0.78, 0.83, 0.9]);
      y -= 16;

      evalData.skillStats.forEach((ss) => {
        ensureSpace(18);
        const skillName = ss.title.split(" (")[0].replace(/^Part \d+:\s*/, "");
        drawText(`${skillName}:`, marginX + 6, y, 10, true);
        drawText(
          `${ss.correct} / ${ss.total} correct   |   Weighted Score: ${ss.sPct}%   |   Estimated CEFR Band: ${ss.estLabel}`,
          marginX + 95,
          y,
          10,
          false
        );
        y -= 16;
      });

      y -= 8;

      // Section 2: Current Level Explanation
      ensureSpace(40);
      drawText("2. Explanation of Current English Level (Global English Grid)", marginX, y, 12, true, [0.11, 0.23, 0.37]);
      y -= 6;
      drawLine(marginX, y, 549, y, [0.78, 0.83, 0.9]);
      y -= 15;

      drawParagraph(`Summary: ${profile.summary}`, marginX, 9.8, false, 94, 14);
      y -= 4;
      drawParagraph(`* Listening Profile: ${profile.listening}`, marginX + 6, 9.5, false, 92, 13.5);
      y -= 3;
      drawParagraph(`* Reading Profile: ${profile.reading}`, marginX + 6, 9.5, false, 92, 13.5);
      y -= 3;
      drawParagraph(`* Speaking & Writing Grid Benchmark: ${profile.speakingWriting}`, marginX + 6, 9.5, false, 92, 13.5);
      y -= 3;
      drawParagraph(`* Recommended Next Focus: ${profile.nextGoal}`, marginX + 6, 9.5, true, 92, 13.5, [0.08, 0.35, 0.24]);
      y -= 10;

      // Section 3: Full 40-Question Itemized Results
      ensureSpace(45);
      drawText("3. Complete 40-Question Test Answers & Item Review", marginX, y, 12, true, [0.11, 0.23, 0.37]);
      y -= 6;
      drawLine(marginX, y, 549, y, [0.78, 0.83, 0.9]);
      y -= 16;

      evalData.details.forEach((d, idx) => {
        const chosenText = d.selected !== null ? d.options[d.selected] : "Unanswered";
        const rightText = d.options[d.answer];
        const statusStr = d.isCorrect ? "[CORRECT]" : "[INCORRECT]";
        const statusColor = d.isCorrect ? [0.08, 0.5, 0.24] : [0.72, 0.11, 0.11];

        const promptLines = wrapPdfText(`Q${idx + 1} (${d.skill.toUpperCase()} - ${d.level}): ${d.prompt}`, 82);
        const ansLines = wrapPdfText(
          d.isCorrect
            ? `Student Answer: ${chosenText}`
            : `Student Answer: ${chosenText}   |   Correct Answer: ${rightText}`,
          92
        );
        const blockHeight = promptLines.length * 12 + ansLines.length * 11.5 + 8;
        ensureSpace(blockHeight);

        drawText(statusStr, 488, y, 8.5, true, statusColor);
        promptLines.forEach((pl) => {
          drawText(pl, marginX, y, 9.2, true, [0.09, 0.13, 0.2]);
          y -= 12;
        });
        ansLines.forEach((al) => {
          drawText(al, marginX + 10, y, 8.8, false, [0.28, 0.34, 0.42]);
          y -= 11.5;
        });
        y -= 5;
      });

      pages.push(currentOps.join("\n"));

      const objects = [];
      const addObj = (content) => {
        objects.push(content);
        return objects.length;
      };

      const catalogId = addObj("");
      const pagesId = addObj("");
      const fontRegularId = addObj("<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>");
      const fontBoldId = addObj("<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica-Bold >>");

      const pageIds = [];
      pages.forEach((streamText) => {
        const contentId = addObj(`<< /Length ${streamText.length} >>\nstream\n${streamText}\nendstream`);
        const pageId = addObj(
          `<< /Type /Page /Parent ${pagesId} 0 R /MediaBox [0 0 595 842] /Resources << /Font << /F1 ${fontRegularId} 0 R /F2 ${fontBoldId} 0 R >> >> /Contents ${contentId} 0 R >>`
        );
        pageIds.push(pageId);
      });

      objects[catalogId - 1] = `<< /Type /Catalog /Pages ${pagesId} 0 R >>`;
      objects[pagesId - 1] = `<< /Type /Pages /Kids [${pageIds.map((id) => `${id} 0 R`).join(" ")}] /Count ${pageIds.length} >>`;

      let pdf = "%PDF-1.4\n";
      const offsets = [0];
      objects.forEach((obj, i) => {
        offsets.push(pdf.length);
        pdf += `${i + 1} 0 obj\n${obj}\nendobj\n`;
      });

      const xrefStart = pdf.length;
      pdf += `xref\n0 ${objects.length + 1}\n`;
      pdf += "0000000000 65535 f \n";
      for (let i = 1; i <= objects.length; i++) {
        pdf += `${String(offsets[i]).padStart(10, "0")} 00000 n \n`;
      }
      pdf += `trailer\n<< /Size ${objects.length + 1} /Root ${catalogId} 0 R >>\nstartxref\n${xrefStart}\n%%EOF`;

      const bytes = new Uint8Array(pdf.length);
      for (let i = 0; i < pdf.length; i++) {
        bytes[i] = pdf.charCodeAt(i) & 0xff;
      }

      const blob = new Blob([bytes], { type: "application/pdf" });
      const url = URL.createObjectURL(blob);
      const safeName = studentName.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "") || "student";
      const link = document.createElement("a");
      link.href = url;
      link.download = `global-english-result-${safeName}-${testDate}.pdf`;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
    }

    function csvCell(val) {
      let str = String(val ?? "");
      if (/^[=+\-@\t\r]/.test(str)) {
        str = "'" + str;
      }
      return `"${str.replace(/"/g, '""')}"`;
    }

    function exportResultsToCsv(evalData) {
      const studentName = document.getElementById("student-name").value.trim() || "Student";
      const testDate = document.getElementById("test-date").value || new Date().toISOString().slice(0, 10);
      const profile = CEFR_EXPLANATIONS[evalData.overallLevelKey];

      const rows = [
        ["GLOBAL ENGLISH • CEFR LEVEL ASSESSMENT REPORT"],
        ["Student Name", studentName],
        ["Assessment Date", testDate],
        ["Overall CEFR Level", profile.title],
        ["Total Score", `${evalData.totalCorrect} / 40`],
        ["Level Summary", profile.summary],
        ["Listening Profile", profile.listening],
        ["Reading Profile", profile.reading],
        ["Speaking & Writing Grid Benchmark", profile.speakingWriting],
        ["Recommended Next Focus", profile.nextGoal],
        [],
        ["SKILL BREAKDOWN"],
        ["Skill", "Score", "Weighted %", "Estimated CEFR Band"],
        ...evalData.skillStats.map((ss) => [
          ss.title.split(" (")[0].replace(/^Part \d+:\s*/, ""),
          `${ss.correct} / ${ss.total}`,
          `${ss.sPct}%`,
          ss.estLabel
        ]),
        [],
        ["40-QUESTION ANSWERS & ITEM LOG"],
        [
          "Question #",
          "Question ID",
          "Skill",
          "CEFR Level",
          "Prompt",
          "Student Answer",
          "Correct Answer",
          "Result",
          "Audio Plays Used"
        ],
        ...evalData.details.map((d, idx) => {
          const chosenText = d.selected !== null ? d.options[d.selected] : "Unanswered";
          const rightText = d.options[d.answer];
          return [
            idx + 1,
            d.id,
            d.skill.toUpperCase(),
            d.level,
            d.prompt,
            chosenText,
            rightText,
            d.isCorrect ? "Correct" : "Incorrect",
            d.audioPlaysUsed
          ];
        })
      ];

      const csvContent = "\uFEFF" + rows.map((r) => r.map(csvCell).join(",")).join("\r\n");
      const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);

      const safeName = studentName.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "") || "student";
      const link = document.createElement("a");
      link.href = url;
      link.download = `global-english-assessment-${safeName}-${testDate}.csv`;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
    }

    function renderResults(evalData) {
      if ("speechSynthesis" in window) {
        window.speechSynthesis.cancel();
        isSpeaking = false;
      }

      latestEvalData = evalData;

      const studentName = document.getElementById("student-name").value.trim() || "Student";
      const testDate = document.getElementById("test-date").value || new Date().toISOString().slice(0, 10);
      const profile = CEFR_EXPLANATIONS[evalData.overallLevelKey];

      const skillCardsHtml = evalData.skillStats
        .map(
          (ss) => `
          <div class="skill-card">
            <h4>${ss.title.split(" (")[0].replace(/^Part \d+:\s*/, "")}</h4>
            <div class="score-line">${ss.correct} / ${ss.total}</div>
            <div class="sub-note">Skill level: <strong>${ss.estLabel}</strong> (${ss.sPct}% weighted)</div>
          </div>
        `
        )
        .join("");

      const reviewHtml = evalData.details
        .map((d, idx) => {
          const chosenText = d.selected !== null ? d.options[d.selected] : "Unanswered";
          const rightText = d.options[d.answer];
          return `
            <div class="review-item ${d.isCorrect ? "correct" : "incorrect"}">
              <div style="display:flex; justify-content:space-between; gap:8px; flex-wrap:wrap;">
                <strong>Q${idx + 1} • ${d.skill.toUpperCase()} • Level ${d.level}</strong>
                <span class="status-pill ${d.isCorrect ? "ok" : "no"}">${d.isCorrect ? "Correct" : "Incorrect"}</span>
              </div>
              <div style="margin:6px 0;">${d.prompt}</div>
              <div><strong>Your answer:</strong> ${chosenText}</div>
              ${!d.isCorrect ? `<div><strong>Correct answer:</strong> ${rightText}</div>` : ""}
            </div>
          `;
        })
        .join("");

      resultsSection.innerHTML = `
        <div class="card">
          <div class="level-banner">
            <div>
              <div style="font-size:0.86rem; color:var(--muted); font-weight:600;">
                Global English Report for <strong>${studentName}</strong> • Date: ${testDate}
              </div>
              <h2 style="margin:4px 0 6px; font-size:1.5rem;">${profile.title}</h2>
              <p style="margin:0; max-width:640px;">${profile.summary}</p>
            </div>
            <div class="cefr-badge">
              ${profile.badge}
              <span>${evalData.totalCorrect} / 40 Score</span>
            </div>
          </div>

          <h3 style="margin: 0 0 10px; font-size: 1.05rem;">Skill Breakdown (10 Varied-Level Questions Each)</h3>
          <div class="skill-grid">${skillCardsHtml}</div>

          <div class="explanation-box">
            <h3>Detailed Explanation of Current English Level (Global English Grid)</h3>
            <ul class="descriptor-list">
              <li><strong>Listening Profile:</strong> ${profile.listening}</li>
              <li><strong>Reading Profile:</strong> ${profile.reading}</li>
              <li><strong>Speaking &amp; Writing Grid Benchmark:</strong> ${profile.speakingWriting}</li>
              <li><strong>Recommended Next Focus:</strong> ${profile.nextGoal}</li>
            </ul>
          </div>

          <div class="actions-bar no-print" style="margin-bottom: 18px;">
            <div style="display:flex; flex-wrap:wrap; gap:8px;">
              <button type="button" class="btn btn-primary" id="export-pdf-btn">
                ⬇ Download Result as PDF
              </button>
              <button type="button" class="btn btn-export" id="export-csv-btn">
                ⬇ Download CSV Report
              </button>
              <button type="button" class="btn btn-secondary" id="retake-btn" style="padding:10px 14px;">
                Retake Assessment
              </button>
            </div>
          </div>

          <h3 style="margin: 0 0 12px;">Full 40-Question Review</h3>
          ${reviewHtml}
        </div>
      `;

      resultsSection.style.display = "block";
      resultsSection.scrollIntoView({ behavior: "smooth" });

      document.getElementById("export-pdf-btn").addEventListener("click", () => {
        if (latestEvalData) exportResultsToPdf(latestEvalData);
      });

      document.getElementById("export-csv-btn").addEventListener("click", () => {
        if (latestEvalData) exportResultsToCsv(latestEvalData);
      });

      document.getElementById("retake-btn").addEventListener("click", () => {
        resetAll();
        window.scrollTo({ top: 0, behavior: "smooth" });
      });
    }

    function resetAll() {
      if ("speechSynthesis" in window) {
        window.speechSynthesis.cancel();
        isSpeaking = false;
      }
      playedAudioSet.clear();
      latestEvalData = null;
      testForm.reset();
      validationMsg.textContent = "";
      resultsSection.style.display = "none";
      resultsSection.innerHTML = "";
      renderTest();
    }

    testForm.addEventListener("submit", (e) => {
      e.preventDefault();
      let firstUnanswered = null;

      QUESTIONS.forEach((q) => {
        const checked = document.querySelector(`input[name="${q.id}"]:checked`);
        const box = document.getElementById(`box-${q.id}`);
        if (!checked) {
          box.classList.add("unanswered");
          if (!firstUnanswered) firstUnanswered = box;
        } else {
          box.classList.remove("unanswered");
        }
      });

      if (firstUnanswered) {
        validationMsg.textContent = "Please answer all 40 questions before viewing your CEFR level.";
        firstUnanswered.scrollIntoView({ behavior: "smooth", block: "center" });
        return;
      }

      const evalData = evaluateAssessment();
      renderResults(evalData);
    });

    document.getElementById("reset-btn").addEventListener("click", resetAll);

    if ("speechSynthesis" in window) {
      populateVoices();
      window.speechSynthesis.onvoiceschanged = populateVoices;
    }

    renderTest();
  </script>
</body>
</html>
