<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mamdouh_Seleman_Portfolio.psd — Adobe Photoshop Workspace</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --ps-bg-darkest: #181818;
      --ps-bg-panel: #262626;
      --ps-bg-panel-alt: #2d2d2d;
      --ps-bg-hover: #383838;
      --ps-bg-active: #444444;
      --ps-border: #141414;
      --ps-border-light: #3b3b3b;
      --ps-text: #e0e0e0;
      --ps-text-muted: #9a9a9a;
      --ps-accent: #31A8FF;
      --ps-accent-soft: rgba(49, 168, 255, 0.16);
      --ps-flutter: #54C5F8;
      --canvas-bg: #1e1e1e;
      --artboard-bg: #12151c;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
      background-color: var(--ps-bg-darkest);
      color: var(--ps-text);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      overflow: hidden;
      user-select: none;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #1b1b1b;
    }
    ::-webkit-scrollbar-thumb {
      background: #444;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #5a5a5a;
    }

    /* App Shell */
    .ps-app {
      display: flex;
      flex-direction: column;
      height: 100vh;
      width: 100vw;
    }

    /* 1. Top Menu Bar */
    .ps-menubar {
      height: 30px;
      background: var(--ps-bg-panel);
      border-bottom: 1px solid var(--ps-border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 10px;
      font-size: 12px;
      z-index: 50;
    }

    .ps-menubar-left {
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .ps-logo {
      width: 20px;
      height: 20px;
      background: #001E36;
      border: 1.5px solid #31A8FF;
      color: #31A8FF;
      border-radius: 4px;
      font-weight: 800;
      font-size: 11px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-right: 8px;
      letter-spacing: -0.5px;
    }

    .menu-item {
      padding: 4px 8px;
      border-radius: 3px;
      cursor: pointer;
      color: var(--ps-text);
      transition: background 0.15s;
      position: relative;
    }
    .menu-item:hover {
      background: var(--ps-bg-hover);
    }

    .ps-menubar-right {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 11px;
      color: var(--ps-text-muted);
    }

    .export-btn {
      background: var(--ps-accent);
      color: #09131c;
      border: none;
      padding: 3px 10px;
      border-radius: 3px;
      font-weight: 600;
      font-size: 11px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 5px;
      transition: filter 0.15s;
    }
    .export-btn:hover {
      filter: brightness(1.1);
    }

    /* 2. Options Bar */
    .ps-optionsbar {
      height: 34px;
      background: var(--ps-bg-panel-alt);
      border-bottom: 1px solid var(--ps-border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 12px;
      font-size: 11.5px;
      color: var(--ps-text-muted);
      gap: 16px;
      overflow-x: auto;
    }

    .options-left {
      display: flex;
      align-items: center;
      gap: 14px;
      white-space: nowrap;
    }

    .option-badge {
      display: flex;
      align-items: center;
      gap: 6px;
      color: var(--ps-text);
    }

    .option-check {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      cursor: pointer;
    }

    .option-btn {
      background: var(--ps-bg-panel);
      border: 1px solid var(--ps-border-light);
      color: var(--ps-text);
      padding: 3px 9px;
      border-radius: 3px;
      font-size: 11px;
      cursor: pointer;
    }
    .option-btn:hover, .option-btn.active {
      border-color: var(--ps-accent);
      color: var(--ps-accent);
    }

    /* 3. Main Workspace */
    .ps-workspace {
      flex: 1;
      display: flex;
      overflow: hidden;
      position: relative;
    }

    /* Left Toolbar */
    .ps-toolbar {
      width: 44px;
      background: var(--ps-bg-panel);
      border-right: 1px solid var(--ps-border);
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 8px 0;
      gap: 4px;
      z-index: 20;
    }

    .tool-btn {
      width: 32px;
      height: 32px;
      border-radius: 4px;
      border: 1px solid transparent;
      background: transparent;
      color: #bdbdbd;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      transition: all 0.15s;
    }

    .tool-btn:hover {
      background: var(--ps-bg-hover);
      color: #fff;
    }

    .tool-btn.active {
      background: #1a1a1a;
      border-color: var(--ps-border-light);
      color: var(--ps-accent);
      box-shadow: inset 0 0 0 1px rgba(255,255,255,0.05);
    }

    .tool-btn::after {
      content: attr(data-tooltip);
      position: absolute;
      left: 42px;
      top: 50%;
      transform: translateY(-50%);
      background: #111;
      color: #fff;
      font-size: 11px;
      padding: 4px 8px;
      border-radius: 3px;
      white-space: nowrap;
      border: 1px solid #333;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.15s;
      z-index: 100;
    }
    .tool-btn:hover::after {
      opacity: 1;
    }

    .tool-divider {
      width: 24px;
      height: 1px;
      background: var(--ps-border-light);
      margin: 4px 0;
    }

    .color-swatches-tool {
      margin-top: auto;
      margin-bottom: 8px;
      position: relative;
      width: 28px;
      height: 28px;
      cursor: pointer;
    }
    .swatch-bg {
      width: 17px;
      height: 17px;
      background: #12151c;
      border: 1px solid #777;
      position: absolute;
      bottom: 0;
      right: 0;
    }
    .swatch-fg {
      width: 17px;
      height: 17px;
      background: var(--ps-accent);
      border: 1px solid #fff;
      position: absolute;
      top: 0;
      left: 0;
      z-index: 2;
    }

    /* Central Canvas Area */
    .ps-canvas-container {
      flex: 1;
      display: flex;
      flex-direction: column;
      background: var(--canvas-bg);
      overflow: hidden;
      position: relative;
    }

    /* Document Tabs */
    .ps-doctabs {
      height: 28px;
      background: #1f1f1f;
      border-bottom: 1px solid var(--ps-border);
      display: flex;
      align-items: center;
      padding: 0 6px;
      gap: 2px;
    }

    .doc-tab {
      height: 26px;
      padding: 0 12px;
      background: var(--ps-bg-panel-alt);
      border: 1px solid var(--ps-border);
      border-bottom: none;
      border-radius: 4px 4px 0 0;
      font-size: 11.5px;
      color: var(--ps-text);
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 2px;
    }

    .doc-tab-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: var(--ps-accent);
    }

    /* Rulers & Viewport */
    .canvas-with-rulers {
      flex: 1;
      display: grid;
      grid-template-columns: 20px 1fr;
      grid-template-rows: 20px 1fr;
      overflow: hidden;
      position: relative;
    }

    .ruler-corner {
      background: #242424;
      border-right: 1px solid #141414;
      border-bottom: 1px solid #141414;
      font-size: 9px;
      color: #777;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'JetBrains Mono', monospace;
    }

    .ruler-top {
      background: #242424;
      border-bottom: 1px solid #141414;
      background-image: repeating-linear-gradient(
        to right,
        #555 0px, #555 1px,
        transparent 1px, transparent 10px
      ),
      repeating-linear-gradient(
        to right,
        #888 0px, #888 1px,
        transparent 1px, transparent 50px
      );
      background-size: 10px 6px, 50px 12px;
      background-position: bottom left;
      background-repeat: repeat-x;
      position: relative;
      overflow: hidden;
    }

    .ruler-left {
      background: #242424;
      border-right: 1px solid #141414;
      background-image: repeating-linear-gradient(
        to bottom,
        #555 0px, #555 1px,
        transparent 1px, transparent 10px
      ),
      repeating-linear-gradient(
        to bottom,
        #888 0px, #888 1px,
        transparent 1px, transparent 50px
      );
      background-size: 6px 10px, 12px 50px;
      background-position: top right;
      background-repeat: repeat-y;
    }

    /* Scrollable Artboard Viewport */
    .canvas-scroll {
      overflow-y: auto;
      overflow-x: hidden;
      padding: 28px 24px 60px;
      position: relative;
      scroll-behavior: smooth;
      background-color: #1c1c1c;
      background-image:
        radial-gradient(circle at 50% 0%, rgba(49, 168, 255, 0.05), transparent 60%);
    }

    /* Optional Grid Overlay */
    .canvas-scroll.show-grid::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      background-image:
        linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255,255,255,0.03) 1px, transparent 1px);
      background-size: 24px 24px;
      z-index: 5;
    }

    /* Brush Drawing Canvas */
    #paintCanvas {
      position: absolute;
      top: 0;
      left: 0;
      z-index: 40;
      pointer-events: none;
    }
    .brush-mode #paintCanvas {
      pointer-events: auto;
      cursor: crosshair;
    }

    /* Artboard Wrapper */
    .artboard {
      max-width: 960px;
      margin: 0 auto;
      background: var(--artboard-bg);
      border: 1px solid #2e3440;
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.65);
      position: relative;
      transition: transform 0.25s ease;
      transform-origin: top center;
      user-select: text;
    }

    .artboard-label {
      position: absolute;
      top: -20px;
      left: 0;
      font-size: 11px;
      font-family: 'JetBrains Mono', monospace;
      color: #8892a4;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    /* Portfolio Sections (Layers) */
    .ps-section {
      padding: 56px 48px;
      border-bottom: 1px dashed rgba(255, 255, 255, 0.08);
      position: relative;
      transition: opacity 0.25s ease, outline 0.2s;
    }
    .ps-section:last-child {
      border-bottom: none;
    }
    .ps-section.layer-hidden {
      display: none;
    }
    .ps-section.layer-selected {
      outline: 1.5px solid var(--ps-accent);
      outline-offset: -1.5px;
    }

    /* Transform Handles on Selected Section */
    .transform-box {
      display: none;
      pointer-events: none;
    }
    .ps-section.layer-selected .transform-box {
      display: block;
    }
    .handle {
      position: absolute;
      width: 7px;
      height: 7px;
      background: #fff;
      border: 1.5px solid var(--ps-accent);
      z-index: 15;
    }
    .h-tl { top: -4px; left: -4px; }
    .h-tr { top: -4px; right: -4px; }
    .h-bl { bottom: -4px; left: -4px; }
    .h-br { bottom: -4px; right: -4px; }

    .layer-tag {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      color: var(--ps-accent);
      background: var(--ps-accent-soft);
      padding: 4px 10px;
      border-radius: 4px;
      border: 1px solid rgba(49, 168, 255, 0.25);
      margin-bottom: 18px;
    }

    /* Section 1: Hero */
    .hero-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 36px;
      align-items: center;
    }

    .hero-title {
      font-size: clamp(32px, 4.5vw, 52px);
      font-weight: 800;
      line-height: 1.1;
      letter-spacing: -1px;
      margin-bottom: 12px;
      color: #fff;
    }

    .hero-title span {
      background: linear-gradient(135deg, var(--ps-accent), #a8e0ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-subtitle {
      font-size: 18px;
      font-weight: 500;
      color: #cbd5e1;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .hero-desc {
      font-size: 14.5px;
      line-height: 1.7;
      color: #94a3b8;
      margin-bottom: 26px;
      max-width: 520px;
    }

    .hero-cta {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn-primary {
      background: var(--ps-accent);
      color: #07131e;
      font-weight: 700;
      font-size: 13.5px;
      padding: 11px 22px;
      border-radius: 6px;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border: none;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s;
    }
    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 24px rgba(49, 168, 255, 0.35);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.05);
      color: #e2e8f0;
      font-weight: 600;
      font-size: 13.5px;
      padding: 11px 20px;
      border-radius: 6px;
      text-decoration: none;
      border: 1px solid rgba(255, 255, 255, 0.15);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s;
    }
    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.1);
      border-color: var(--ps-accent);
    }

    /* Hero Visual Mockup Card */
    .hero-card {
      background: linear-gradient(145deg, #1b2230, #131722);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 14px;
      padding: 22px;
      position: relative;
      box-shadow: 0 20px 50px rgba(0,0,0,0.45);
    }

    .hero-card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 18px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      color: #7c8b9e;
    }

    .avatar-circle {
      width: 78px;
      height: 78px;
      border-radius: 18px;
      background: linear-gradient(135deg, var(--ps-accent), #02569B);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
      font-weight: 800;
      color: #fff;
      margin-bottom: 14px;
      box-shadow: 0 10px 25px rgba(49, 168, 255, 0.25);
    }

    .dual-badges {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-top: 14px;
    }

    .mini-stat {
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.07);
      padding: 9px 12px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
    }

    .mini-stat span:first-child {
      color: #94a3b8;
    }
    .mini-stat span:last-child {
      color: #fff;
      font-weight: 600;
      font-family: 'JetBrains Mono', monospace;
    }

    /* Section 2: About & Specialization */
    .section-heading {
      font-size: 26px;
      font-weight: 700;
      color: #fff;
      margin-bottom: 10px;
    }
    .section-sub {
      font-size: 14px;
      color: #94a3b8;
      margin-bottom: 28px;
      max-width: 620px;
      line-height: 1.6;
    }

    .spec-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 20px;
    }

    .spec-card {
      background: rgba(255,255,255,0.025);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 12px;
      padding: 24px;
      transition: border-color 0.2s, transform 0.2s;
    }
    .spec-card:hover {
      border-color: var(--ps-accent);
      transform: translateY(-3px);
    }
    .spec-icon {
      width: 42px;
      height: 42px;
      border-radius: 10px;
      background: var(--ps-accent-soft);
      color: var(--ps-accent);
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 14px;
    }
    .spec-card h3 {
      font-size: 17px;
      color: #fff;
      margin-bottom: 8px;
    }
    .spec-card p {
      font-size: 13.5px;
      color: #94a3b8;
      line-height: 1.6;
    }

    /* Section 3: Skills */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
    }

    .skill-pill-card {
      background: #181d27;
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 10px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      transition: all 0.2s;
    }
    .skill-pill-card:hover {
      border-color: var(--ps-accent);
      background: #1d2432;
    }

    .skill-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .skill-name {
      font-weight: 600;
      font-size: 14px;
      color: #fff;
    }
    .skill-tag {
      font-family: 'JetBrains Mono', monospace;
      font-size: 10px;
      padding: 2px 7px;
      border-radius: 4px;
      background: rgba(255,255,255,0.06);
      color: var(--ps-accent);
    }
    .skill-bar {
      height: 5px;
      background: rgba(255,255,255,0.07);
      border-radius: 99px;
      overflow: hidden;
    }
    .skill-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--ps-accent), #80d4ff);
      border-radius: 99px;
    }

    /* Section 4: Projects Showcase */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .project-card {
      background: #171b24;
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.2s, border-color 0.2s;
    }
    .project-card:hover {
      transform: translateY(-4px);
      border-color: var(--ps-accent);
    }

    .project-thumb {
      height: 145px;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      padding: 16px;
    }
    .thumb-flutter {
      background: linear-gradient(135deg, #062a47, #0b4f82);
    }
    .thumb-design {
      background: linear-gradient(135deg, #2a1238, #581c59);
    }
    .thumb-ui {
      background: linear-gradient(135deg, #102b2a, #175c55);
    }

    .mockup-phone {
      width: 68px;
      height: 112px;
      background: #0d1117;
      border: 2px solid rgba(255,255,255,0.25);
      border-radius: 12px;
      padding: 6px;
      display: flex;
      flex-direction: column;
      gap: 5px;
      box-shadow: 0 12px 24px rgba(0,0,0,0.4);
    }
    .mockup-bar {
      height: 6px;
      background: var(--ps-accent);
      border-radius: 3px;
      width: 60%;
    }
    .mockup-box {
      flex: 1;
      background: rgba(255,255,255,0.08);
      border-radius: 6px;
    }

    .project-body {
      padding: 16px;
      flex: 1;
      display: flex;
      flex-direction: column;
    }
    .project-cat {
      font-family: 'JetBrains Mono', monospace;
      font-size: 10.5px;
      color: var(--ps-accent);
      margin-bottom: 6px;
    }
    .project-body h3 {
      font-size: 15.5px;
      color: #fff;
      margin-bottom: 6px;
    }
    .project-body p {
      font-size: 12.5px;
      color: #94a3b8;
      line-height: 1.5;
      flex: 1;
    }

    /* Section 5: Contact */
    .contact-box {
      background: linear-gradient(135deg, rgba(49, 168, 255, 0.08), rgba(255,255,255,0.02));
      border: 1px solid rgba(49, 168, 255, 0.25);
      border-radius: 14px;
      padding: 32px;
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 28px;
      align-items: center;
    }

    .contact-methods {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .contact-item {
      background: rgba(15, 19, 28, 0.8);
      border: 1px solid rgba(255,255,255,0.08);
      padding: 13px 16px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      text-decoration: none;
      color: #fff;
      transition: border-color 0.2s;
    }
    .contact-item:hover {
      border-color: var(--ps-accent);
    }

    .contact-item-left {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .contact-label {
      font-size: 11px;
      color: #94a3b8;
      display: block;
    }
    .contact-val {
      font-size: 13.5px;
      font-weight: 600;
      font-family: 'JetBrains Mono', monospace;
    }

    .copy-mini {
      background: rgba(255,255,255,0.07);
      border: none;
      color: #ccc;
      font-size: 11px;
      padding: 4px 8px;
      border-radius: 4px;
      cursor: pointer;
    }
    .copy-mini:hover {
      background: var(--ps-accent);
      color: #000;
    }

    /* Right Panels (Properties + Layers) */
    .ps-panels {
      width: 270px;
      background: var(--ps-bg-panel);
      border-left: 1px solid var(--ps-border);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      z-index: 20;
    }

    .panel-box {
      display: flex;
      flex-direction: column;
      border-bottom: 1px solid var(--ps-border);
    }

    .panel-header {
      height: 28px;
      background: #2f2f2f;
      border-bottom: 1px solid var(--ps-border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 10px;
      font-size: 11px;
      font-weight: 600;
      color: #d4d4d4;
    }

    .panel-tabs {
      display: flex;
      gap: 12px;
    }
    .panel-tab {
      color: #888;
      cursor: pointer;
    }
    .panel-tab.active {
      color: #fff;
      border-bottom: 2px solid var(--ps-accent);
      padding-bottom: 4px;
      margin-bottom: -5px;
    }

    .properties-content {
      padding: 12px;
      font-size: 11.5px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .prop-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    .prop-label {
      color: var(--ps-text-muted);
    }
    .prop-val {
      background: #1c1c1c;
      border: 1px solid #3c3c3c;
      padding: 3px 8px;
      border-radius: 3px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      color: #fff;
    }

    .accent-dots {
      display: flex;
      gap: 7px;
    }
    .accent-dot {
      width: 18px;
      height: 18px;
      border-radius: 3px;
      border: 1px solid rgba(255,255,255,0.25);
      cursor: pointer;
      transition: transform 0.15s;
    }
    .accent-dot:hover {
      transform: scale(1.15);
    }

    /* Layers Panel */
    .layers-panel {
      flex: 1;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .layers-controls {
      padding: 8px 10px;
      border-bottom: 1px solid var(--ps-border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 11px;
    }

    .blend-select {
      background: #1e1e1e;
      color: #ddd;
      border: 1px solid #3c3c3c;
      border-radius: 3px;
      padding: 2px 6px;
      font-size: 11px;
    }

    .opacity-wrap {
      display: flex;
      align-items: center;
      gap: 5px;
      color: var(--ps-text-muted);
    }
    .opacity-wrap input {
      width: 68px;
      accent-color: var(--ps-accent);
    }

    .layers-list {
      flex: 1;
      overflow-y: auto;
      padding: 4px 0;
    }

    .layer-row {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 7px 10px;
      border-bottom: 1px solid #202020;
      cursor: pointer;
      font-size: 12px;
      transition: background 0.15s;
    }
    .layer-row:hover {
      background: #323232;
    }
    .layer-row.active {
      background: #444a55;
    }

    .eye-btn {
      background: none;
      border: none;
      color: #bdbdbd;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 20px;
      height: 20px;
      border-radius: 3px;
    }
    .eye-btn:hover {
      background: rgba(255,255,255,0.08);
      color: #fff;
    }
    .eye-btn.hidden-eye {
      opacity: 0.3;
    }

    .layer-thumb {
      width: 26px;
      height: 22px;
      background: #141923;
      border: 1px solid #444;
      border-radius: 2px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 10px;
      font-family: 'JetBrains Mono', monospace;
      color: var(--ps-accent);
      flex-shrink: 0;
    }

    .layer-name {
      flex: 1;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      font-size: 11.5px;
    }

    /* Bottom Status Bar */
    .ps-statusbar {
      height: 24px;
      background: #202020;
      border-top: 1px solid var(--ps-border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 12px;
      font-size: 11px;
      font-family: 'JetBrains Mono', monospace;
      color: #8f8f8f;
    }

    .status-left {
      display: flex;
      align-items: center;
      gap: 16px;
    }

    /* Toast notification */
    .ps-toast {
      position: fixed;
      bottom: 36px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: #111;
      border: 1px solid var(--ps-accent);
      color: #fff;
      padding: 8px 16px;
      border-radius: 6px;
      font-size: 12px;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s;
      z-index: 200;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);
    }
    .ps-toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* Mobile / Tablet Adaptations */
    .mobile-panels-toggle {
      display: none;
    }

    @media (max-width: 1024px) {
      .ps-panels {
        position: fixed;
        right: -280px;
        top: 64px;
        bottom: 24px;
        transition: right 0.25s ease;
        box-shadow: -10px 0 30px rgba(0,0,0,0.6);
      }
      .ps-panels.open {
        right: 0;
      }
      .mobile-panels-toggle {
        display: inline-flex;
      }
      .hero-grid, .spec-grid, .projects-grid, .contact-box {
        grid-template-columns: 1fr;
      }
      .skills-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 640px) {
      .ps-menubar-left .menu-item:nth-child(n+4) {
        display: none;
      }
      .ps-toolbar {
        width: 38px;
      }
      .canvas-with-rulers {
        grid-template-columns: 0 1fr;
        grid-template-rows: 0 1fr;
      }
      .ruler-corner, .ruler-top, .ruler-left {
        display: none;
      }
      .canvas-scroll {
        padding: 16px 10px 40px;
      }
      .ps-section {
        padding: 32px 20px;
      }
      .skills-grid {
        grid-template-columns: 1fr;
      }
      .ps-statusbar .hide-mobile {
        display: none;
      }
    }
  </style>
</head>
<body>
  <div class="ps-app" id="psApp">

    <!-- 1. Top Menu Bar -->
    <header class="ps-menubar">
      <div class="ps-menubar-left">
        <div class="ps-logo">Ps</div>
        <div class="menu-item" onclick="scrollToLayer('hero')">File</div>
        <div class="menu-item" onclick="scrollToLayer('about')">Edit</div>
        <div class="menu-item" onclick="scrollToLayer('skills')">Skills</div>
        <div class="menu-item" onclick="scrollToLayer('projects')">Layers</div>
        <div class="menu-item" onclick="toggleGrid()">View</div>
        <div class="menu-item" onclick="scrollToLayer('contact')">Contact</div>
      </div>
      <div class="ps-menubar-right">
        <button class="option-btn mobile-panels-toggle" onclick="togglePanels()">Layers ▾</button>
        <button class="export-btn" onclick="scrollToLayer('contact')">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          Hire / Contact
        </button>
      </div>
    </header>

    <!-- 2. Options Bar -->
    <div class="ps-optionsbar">
      <div class="options-left">
        <div class="option-badge">
          <strong id="activeToolName">Move Tool (V)</strong>
        </div>
        <label class="option-check">
          <input type="checkbox" id="transformToggle" checked onchange="toggleTransformHandles(this.checked)">
          Show Transform Controls
        </label>
        <button class="option-btn" id="gridBtn" onclick="toggleGrid()">Toggle Grid</button>
        <button class="option-btn" id="clearPaintBtn" style="display:none;" onclick="clearPaint()">Clear Brush Strokes</button>
      </div>
      <div class="options-right" style="white-space:nowrap;">
        <span>Workspace: <strong style="color:#fff">Mamdouh_Creative_Studio</strong></span>
      </div>
    </div>

    <!-- 3. Main Workspace -->
    <div class="ps-workspace">

      <!-- Left Toolbar -->
      <aside class="ps-toolbar">
        <button class="tool-btn active" data-tool="move" data-tooltip="Move Tool (V)" onclick="setTool('move', 'Move Tool (V)', this)">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 9l-3 3 3 3M9 5l3-3 3 3M15 19l-3 3-3-3M19 9l3 3-3 3M2 12h20M12 2v20"/></svg>
        </button>
        <button class="tool-btn" data-tool="marquee" data-tooltip="Select Sections (M)" onclick="setTool('marquee', 'Rectangular Marquee (M)', this); scrollToLayer('about')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="3 3"><rect x="4" y="4" width="16" height="16"/></svg>
        </button>
        <button class="tool-btn" data-tool="brush" data-tooltip="Brush Tool (B) — Draw on Canvas!" onclick="setTool('brush', 'Brush Tool (B) — Draw Freely!', this)">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9.06 11.9l8.07-8.06a2.85 2.85 0 1 1 4.03 4.03l-8.06 8.08"/><path d="M7.07 14.94c-1.66 0-3 1.35-3 3.02 0 1.33-2.5 1.52-2 2.02 1.08 1.1 2.49 2.02 4 2.02 2.2 0 4-1.8 4-4.04a3.01 3.01 0 0 0-3-3.02z"/></svg>
        </button>
        <button class="tool-btn" data-tool="type" data-tooltip="Type / Skills (T)" onclick="setTool('type', 'Horizontal Type Tool (T)', this); scrollToLayer('skills')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="4 7 4 4 20 4 20 7"/><line x1="9" y1="20" x2="15" y2="20"/><line x1="12" y1="4" x2="12" y2="20"/></svg>
        </button>
        <button class="tool-btn" data-tool="eyedropper" data-tooltip="Switch Theme Color (I)" onclick="cycleAccent()">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M2 22l1-1h3l9-9"/><path d="M3 21v-3l9-9"/><path d="M15 6l3.4-3.4a2.1 2.1 0 1 1 3 3L18 9l.4.4a2.1 2.1 0 1 1-3 3l-3.8-3.8a2.1 2.1 0 1 1 3-3l.4.4z"/></svg>
        </button>
        <button class="tool-btn" data-tool="zoom" data-tooltip="Toggle Zoom (Z)" onclick="toggleZoom()">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/><line x1="11" y1="8" x2="11" y2="14"/><line x1="8" y1="11" x2="14" y2="11"/></svg>
        </button>

        <div class="tool-divider"></div>

        <button class="tool-btn" data-tooltip="Call Mamdouh" onclick="window.location.href='tel:01019596225'">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
        </button>

        <div class="color-swatches-tool" title="Click to switch Accent Color" onclick="cycleAccent()">
          <div class="swatch-bg"></div>
          <div class="swatch-fg" id="fgSwatch"></div>
        </div>
      </aside>

      <!-- Center Canvas -->
      <main class="ps-canvas-container">
        <div class="ps-doctabs">
          <div class="doc-tab">
            <span class="doc-tab-dot"></span>
            <span>Mamdouh_Seleman_Portfolio.psd @ <span id="zoomTextTab">100%</span> (RGB/8)</span>
          </div>
        </div>

        <div class="canvas-with-rulers">
          <div class="ruler-corner">px</div>
          <div class="ruler-top"></div>
          <div class="ruler-left"></div>

          <div class="canvas-scroll" id="canvasScroll">
            <canvas id="paintCanvas"></canvas>

            <div class="artboard" id="artboard">
              <div class="artboard-label">
                <span>Artboard 1: Portfolio_Master</span>
                <span style="color:#555">•</span>
                <span>Flutter &amp; Graphic Design</span>
              </div>

              <!-- LAYER 1: HERO -->
              <section class="ps-section layer-selected" id="sec-hero" data-layer="hero" onclick="selectLayer('hero')">
                <div class="transform-box">
                  <span class="handle h-tl"></span><span class="handle h-tr"></span>
                  <span class="handle h-bl"></span><span class="handle h-br"></span>
                </div>

                <div class="hero-grid">
                  <div>
                    <div class="layer-tag">
                      <span>// LAYER_01: IDENTITY.PSD</span>
                    </div>
                    <h1 class="hero-title">Mamdouh <span>Seleman</span></h1>
                    <div class="hero-subtitle">
                      <span>Flutter Developer</span>
                      <span style="color:var(--ps-accent)">&amp;</span>
                      <span>Graphic Designer</span>
                    </div>
                    <p class="hero-desc">
                      Specializing in <strong>Cross-Platform Mobile Development &amp; Creative Visual Design</strong>. I bridge the gap between clean, high-performance Flutter code and bold, memorable visual storytelling.
                    </p>
                    <div class="hero-cta">
                      <a href="#sec-contact" onclick="scrollToLayer('contact'); return false;" class="btn-primary">
                        Let's Work Together
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
                      </a>
                      <a href="#sec-projects" onclick="scrollToLayer('projects'); return false;" class="btn-secondary">
                        View Artboards
                      </a>
                    </div>
                  </div>

                  <div class="hero-card">
                    <div class="hero-card-header">
                      <span>LAYER_PROPERTIES</span>
                      <span style="color:#4ade80">● AVAILABLE</span>
                    </div>
                    <div class="avatar-circle">MS</div>
                    <div style="font-weight:700; font-size:16px; color:#fff;">Mamdouh Seleman</div>
                    <div style="font-size:12px; color:#94a3b8; margin-top:2px;">Cross-Platform &amp; Visual Designer</div>

                    <div class="dual-badges">
                      <div class="mini-stat">
                        <span>Core Engine</span>
                        <span>Flutter / Dart</span>
                      </div>
                      <div class="mini-stat">
                        <span>Creative Suite</span>
                        <span>UI &amp; Graphic Design</span>
                      </div>
                      <div class="mini-stat">
                        <span>Direct Line</span>
                        <span>01019596225</span>
                      </div>
                    </div>
                  </div>
                </div>
              </section>

              <!-- LAYER 2: ABOUT & SPECIALIZATION -->
              <section class="ps-section" id="sec-about" data-layer="about" onclick="selectLayer('about')">
                <div class="transform-box">
                  <span class="handle h-tl"></span><span class="handle h-tr"></span>
                  <span class="handle h-bl"></span><span class="handle h-br"></span>
                </div>

                <div class="layer-tag">// LAYER_02: SPECIALIZATION</div>
                <h2 class="section-heading">Where Code Meets Visual Craft</h2>
                <p class="section-sub">
                  Most developers struggle with aesthetics, and most designers struggle with implementation. I combine both worlds to ship pixel-perfect mobile experiences.
                </p>

                <div class="spec-grid">
                  <div class="spec-card">
                    <div class="spec-icon">
                      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="2" width="14" height="20" rx="2" ry="2"/><line x1="12" y1="18" x2="12.01" y2="18"/></svg>
                    </div>
                    <h3>Cross-Platform Mobile Development</h3>
                    <p>
                      Building smooth, native-feeling Android &amp; iOS applications from a single codebase using <strong>Flutter &amp; Dart</strong> with clean architecture and responsive UI.
                    </p>
                  </div>

                  <div class="spec-card">
                    <div class="spec-icon">
                      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="12 2 2 7 12 12 22 7 12 2"/><polyline points="2 17 12 22 22 17"/><polyline points="2 12 12 17 22 12"/></svg>
                    </div>
                    <h3>Creative Visual Design</h3>
                    <p>
                      Crafting intuitive <strong>UI Designs</strong>, impactful <strong>Graphic Design</strong> assets, and cohesive <strong>Visual Communication</strong> that elevate brand identity.
                    </p>
                  </div>
                </div>
              </section>

              <!-- LAYER 3: TECHNICAL SKILLS -->
              <section class="ps-section" id="sec-skills" data-layer="skills" onclick="selectLayer('skills')">
                <div class="transform-box">
                  <span class="handle h-tl"></span><span class="handle h-tr"></span>
                  <span class="handle h-bl"></span><span class="handle h-br"></span>
                </div>

                <div class="layer-tag">// LAYER_03: TECHNICAL_SKILLS</div>
                <h2 class="section-heading">Toolkit &amp; Technical Stack</h2>
                <p class="section-sub">Core technologies and creative disciplines powering my mobile apps and visual designs.</p>

                <div class="skills-grid">
                  <div class="skill-pill-card">
                    <div class="skill-top">
                      <span class="skill-name">Flutter</span>
                      <span class="skill-tag">MOBILE</span>
                    </div>
                    <div class="skill-bar"><div class="skill-fill" style="width:94%"></div></div>
                  </div>

                  <div class="skill-pill-card">
                    <div class="skill-top">
                      <span class="skill-name">Dart</span>
                      <span class="skill-tag">LANGUAGE</span>
                    </div>
                    <div class="skill-bar"><div class="skill-fill" style="width:92%"></div></div>
                  </div>

                  <div class="skill-pill-card">
                    <div class="skill-top">
                      <span class="skill-name">Mobile App Development</span>
                      <span class="skill-tag">iOS / ANDROID</span>
                    </div>
                    <div class="skill-bar"><div class="skill-fill" style="width:90%"></div></div>
                  </div>

                  <div class="skill-pill-card">
                    <div class="skill-top">
                      <span class="skill-name">UI Design</span>
                      <span class="skill-tag">INTERFACE</span>
                    </div>
                    <div class="skill-bar"><div class="skill-fill" style="width:93%"></div></div>
                  </div>

                  <div class="skill-pill-card">
                    <div class="skill-top">
                      <span class="skill-name">Graphic Design</span>
                      <span class="skill-tag">CREATIVE</span>
                    </div>
                    <div class="skill-bar"><div class="skill-fill" style="width:95%"></div></div>
                  </div>

                  <div class="skill-pill-card">
                    <div class="skill-top">
                      <span class="skill-name">Visual Communication</span>
                      <span class="skill-tag">BRANDING</span>
                    </div>
                    <div class="skill-bar"><div class="skill-fill" style="width:90%"></div></div>
                  </div>
                </div>
              </section>

              <!-- LAYER 4: PROJECTS SHOWCASE -->
              <section class="ps-section" id="sec-projects" data-layer="projects" onclick="selectLayer('projects')">
                <div class="transform-box">
                  <span class="handle h-tl"></span><span class="handle h-tr"></span>
                  <span class="handle h-bl"></span><span class="handle h-br"></span>
                </div>

                <div class="layer-tag">// LAYER_04: ARTBOARDS_SHOWCASE</div>
                <h2 class="section-heading">Featured Work Concepts</h2>
                <p class="section-sub">A blend of cross-platform Flutter applications and creative visual design systems.</p>

                <div class="projects-grid">
                  <div class="project-card">
                    <div class="project-thumb thumb-flutter">
                      <div class="mockup-phone">
                        <div class="mockup-bar"></div>
                        <div class="mockup-box"></div>
                        <div class="mockup-box" style="flex:0.5"></div>
                      </div>
                    </div>
                    <div class="project-body">
                      <span class="project-cat">FLUTTER &amp; DART</span>
                      <h3>Cross-Platform Commerce App</h3>
                      <p>High-speed shopping experience with custom animations, smooth state management, and responsive UI across iOS &amp; Android.</p>
                    </div>
                  </div>

                  <div class="project-card">
                    <div class="project-thumb thumb-design">
                      <div style="text-align:center; color:#fff;">
                        <div style="font-size:28px; font-weight:800; letter-spacing:2px;">Aa</div>
                        <div style="font-size:10px; opacity:0.75; font-family:'JetBrains Mono',monospace;">BRAND SYSTEM</div>
                      </div>
                    </div>
                    <div class="project-body">
                      <span class="project-cat">GRAPHIC DESIGN</span>
                      <h3>Visual Identity &amp; Social Campaigns</h3>
                      <p>Complete visual communication assets, brand guidelines, posters, and high-converting digital creatives.</p>
                    </div>
                  </div>

                  <div class="project-card">
                    <div class="project-thumb thumb-ui">
                      <div class="mockup-phone" style="transform: rotate(-6deg);">
                        <div class="mockup-bar" style="background:#34d399"></div>
                        <div class="mockup-box"></div>
                      </div>
                    </div>
                    <div class="project-body">
                      <span class="project-cat">UI DESIGN + FLUTTER</span>
                      <h3>Smart Service Booking UI</h3>
                      <p>End-to-end product design from wireframes and visual hierarchy to clean, production-ready Flutter widgets.</p>
                    </div>
                  </div>
                </div>
              </section>

              <!-- LAYER 5: CONTACT -->
              <section class="ps-section" id="sec-contact" data-layer="contact" onclick="selectLayer('contact')">
                <div class="transform-box">
                  <span class="handle h-tl"></span><span class="handle h-tr"></span>
                  <span class="handle h-bl"></span><span class="handle h-br"></span>
                </div>

                <div class="layer-tag">// LAYER_05: EXPORT_CONTACT</div>
                <div class="contact-box">
                  <div>
                    <h2 class="section-heading">Ready to Export Your Next Project?</h2>
                    <p class="section-sub" style="margin-bottom:20px;">
                      Whether you need a cross-platform <strong>Flutter Mobile App</strong> or standout <strong>Graphic &amp; UI Design</strong>, let's bring your idea to life.
                    </p>
                    <div style="display:flex; gap:10px; flex-wrap:wrap;">
                      <a href="https://wa.me/201019596225" target="_blank" class="btn-primary">
                        WhatsApp Me
                      </a>
                      <a href="mailto:mamdouhseleman92@gmail.com" class="btn-secondary">
                        Send Email
                      </a>
                    </div>
                  </div>

                  <div class="contact-methods">
                    <div class="contact-item">
                      <a href="tel:01019596225" class="contact-item-left" style="text-decoration:none; color:inherit;">
                        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--ps-accent)" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
                        <div>
                          <span class="contact-label">Phone / WhatsApp</span>
                          <span class="contact-val">01019596225</span>
                        </div>
                      </a>
                      <button class="copy-mini" onclick="copyText('01019596225', 'Phone number copied!')">Copy</button>
                    </div>

                    <div class="contact-item">
                      <a href="mailto:mamdouhseleman92@gmail.com" class="contact-item-left" style="text-decoration:none; color:inherit; overflow:hidden;">
                        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--ps-accent)" stroke-width="2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
                        <div style="overflow:hidden;">
                          <span class="contact-label">Email Address</span>
                          <span class="contact-val" style="font-size:12px;">mamdouhseleman92@gmail.com</span>
                        </div>
                      </a>
                      <button class="copy-mini" onclick="copyText('mamdouhseleman92@gmail.com', 'Email copied!')">Copy</button>
                    </div>
                  </div>
                </div>
              </section>

            </div>
          </div>
        </div>
      </main>

      <!-- Right Panels: Properties & Layers -->
      <aside class="ps-panels" id="psPanels">
        <!-- Properties Panel -->
        <div class="panel-box">
          <div class="panel-header">
            <div class="panel-tabs">
              <span class="panel-tab active">Properties</span>
              <span class="panel-tab" onclick="cycleAccent()">Swatches</span>
            </div>
            <span>≡</span>
          </div>
          <div class="properties-content">
            <div class="prop-row">
              <span class="prop-label">Selected</span>
              <span class="prop-val" id="propLayerName">01_HERO</span>
            </div>
            <div class="prop-row">
              <span class="prop-label">Role</span>
              <span class="prop-val">Flutter &amp; Design</span>
            </div>
            <div class="prop-row">
              <span class="prop-label">Theme Accent</span>
              <div class="accent-dots">
                <div class="accent-dot" style="background:#31A8FF" title="Photoshop Blue" onclick="setAccent('#31A8FF')"></div>
                <div class="accent-dot" style="background:#54C5F8" title="Flutter Cyan" onclick="setAccent('#54C5F8')"></div>
                <div class="accent-dot" style="background:#FF3366" title="Creative Magenta" onclick="setAccent('#FF3366')"></div>
                <div class="accent-dot" style="background:#10B981" title="Emerald" onclick="setAccent('#10B981')"></div>
                <div class="accent-dot" style="background:#F59E0B" title="Amber" onclick="setAccent('#F59E0B')"></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Layers Panel -->
        <div class="layers-panel">
          <div class="panel-header">
            <div class="panel-tabs">
              <span class="panel-tab active">Layers</span>
              <span class="panel-tab">Channels</span>
            </div>
            <span>≡</span>
          </div>

          <div class="layers-controls">
            <select class="blend-select" title="Blend Mode">
              <option>Normal</option>
              <option>Screen</option>
              <option>Overlay</option>
            </select>
            <div class="opacity-wrap">
              <span>Opacity:</span>
              <input type="range" min="20" max="100" value="100" id="opacitySlider" oninput="changeLayerOpacity(this.value)">
              <span id="opacityVal">100%</span>
            </div>
          </div>

          <div class="layers-list">
            <div class="layer-row active" data-layer-row="hero" onclick="scrollToLayer('hero')">
              <button class="eye-btn" onclick="toggleLayerVis(event, 'hero')" title="Toggle Layer Visibility">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
              </button>
              <div class="layer-thumb">MS</div>
              <span class="layer-name">01_Hero_Identity</span>
            </div>

            <div class="layer-row" data-layer-row="about" onclick="scrollToLayer('about')">
              <button class="eye-btn" onclick="toggleLayerVis(event, 'about')" title="Toggle Layer Visibility">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
              </button>
              <div class="layer-thumb">SP</div>
              <span class="layer-name">02_Specialization</span>
            </div>

            <div class="layer-row" data-layer-row="skills" onclick="scrollToLayer('skills')">
              <button class="eye-btn" onclick="toggleLayerVis(event, 'skills')" title="Toggle Layer Visibility">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
              </button>
              <div class="layer-thumb">SK</div>
              <span class="layer-name">03_Flutter_&_Design_Skills</span>
            </div>

            <div class="layer-row" data-layer-row="projects" onclick="scrollToLayer('projects')">
              <button class="eye-btn" onclick="toggleLayerVis(event, 'projects')" title="Toggle Layer Visibility">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
              </button>
              <div class="layer-thumb">UI</div>
              <span class="layer-name">04_Artboards_Showcase</span>
            </div>

            <div class="layer-row" data-layer-row="contact" onclick="scrollToLayer('contact')">
              <button class="eye-btn" onclick="toggleLayerVis(event, 'contact')" title="Toggle Layer Visibility">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
              </button>
              <div class="layer-thumb">@</div>
              <span class="layer-name">05_Contact_Export</span>
            </div>

            <div class="layer-row" style="opacity:0.6; cursor:default;">
              <span style="width:20px; text-align:center;">🔒</span>
              <div class="layer-thumb" style="background:#0d1016">BG</div>
              <span class="layer-name">Background_Artboard</span>
            </div>
          </div>
        </div>
      </aside>

    </div>

    <!-- 4. Bottom Status Bar -->
    <footer class="ps-statusbar">
      <div class="status-left">
        <span id="zoomStatus">100%</span>
        <span class="hide-mobile">Doc: 960px × Auto (300 ppi)</span>
        <span id="coordsText">X: 0 px, Y: 0 px</span>
      </div>
      <div>
        <span>Mamdouh Seleman © 2026</span>
      </div>
    </footer>

  </div>

  <!-- Toast -->
  <div class="ps-toast" id="psToast">Copied!</div>

  <script>
    let currentLayer = 'hero';
    let isZoomedOut = false;
    const accents = ['#31A8FF', '#54C5F8', '#FF3366', '#10B981', '#F59E0B'];
    let accentIndex = 0;

    // Toast Helper
    function showToast(msg) {
      const toast = document.getElementById('psToast');
      toast.textContent = msg;
      toast.classList.add('show');
      setTimeout(() => toast.classList.remove('show'), 2200);
    }

    // Copy Helper
    function copyText(text, msg) {
      navigator.clipboard.writeText(text).then(() => showToast(msg));
    }

    // Select Layer & Update UI
    function selectLayer(layerName) {
      currentLayer = layerName;
      document.querySelectorAll('.ps-section').forEach(sec => {
        sec.classList.toggle('layer-selected', sec.dataset.layer === layerName);
      });
      document.querySelectorAll('.layer-row[data-layer-row]').forEach(row => {
        row.classList.toggle('active', row.dataset.layerRow === layerName);
      });
      const labels = {
        hero: '01_HERO',
        about: '02_SPECIALIZATION',
        skills: '03_SKILLS',
        projects: '04_PROJECTS',
        contact: '05_CONTACT'
      };
      document.getElementById('propLayerName').textContent = labels[layerName] || layerName;

      // Sync opacity slider with section opacity
      const activeSec = document.getElementById('sec-' + layerName);
      if (activeSec) {
        const op = Math.round((parseFloat(activeSec.style.opacity || 1)) * 100);
        document.getElementById('opacitySlider').value = op;
        document.getElementById('opacityVal').textContent = op + '%';
      }
    }

    // Scroll to Layer
    function scrollToLayer(layerName) {
      selectLayer(layerName);
      const sec = document.getElementById('sec-' + layerName);
      if (sec && !sec.classList.contains('layer-hidden')) {
        sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
      if (window.innerWidth <= 1024) {
        document.getElementById('psPanels').classList.remove('open');
      }
    }

    // Toggle Eye Visibility
    function toggleLayerVis(e, layerName) {
      e.stopPropagation();
      const sec = document.getElementById('sec-' + layerName);
      const btn = e.currentTarget;
      sec.classList.toggle('layer-hidden');
      btn.classList.toggle('hidden-eye');
      showToast(sec.classList.contains('layer-hidden') ? `Layer "${layerName}" hidden` : `Layer "${layerName}" visible`);
    }

    // Change Opacity
    function changeLayerOpacity(val) {
      document.getElementById('opacityVal').textContent = val + '%';
      const sec = document.getElementById('sec-' + currentLayer);
      if (sec) sec.style.opacity = val / 100;
    }

    // Toggle Transform Handles
    function toggleTransformHandles(show) {
      document.querySelectorAll('.transform-box').forEach(box => {
        box.style.visibility = show ? 'visible' : 'hidden';
      });
    }

    // Toggle Grid
    function toggleGrid() {
      const cs = document.getElementById('canvasScroll');
      cs.classList.toggle('show-grid');
      document.getElementById('gridBtn').classList.toggle('active');
    }

    // Toggle Zoom
    function toggleZoom() {
      isZoomedOut = !isZoomedOut;
      const artboard = document.getElementById('artboard');
      const scale = isZoomedOut ? '0.85' : '1';
      const label = isZoomedOut ? '85%' : '100%';
      artboard.style.transform = `scale(${scale})`;
      document.getElementById('zoomStatus').textContent = label;
      document.getElementById('zoomTextTab').textContent = label;
    }

    // Accent Theme Changer
    function setAccent(hex) {
      document.documentElement.style.setProperty('--ps-accent', hex);
      document.getElementById('fgSwatch').style.background = hex;
      showToast('Accent Color Updated!');
    }

    function cycleAccent() {
      accentIndex = (accentIndex + 1) % accents.length;
      setAccent(accents[accentIndex]);
    }

    // Mobile Panels Drawer
    function togglePanels() {
      document.getElementById('psPanels').classList.toggle('open');
    }

    // Live Mouse Coordinates
    const canvasScroll = document.getElementById('canvasScroll');
    canvasScroll.addEventListener('mousemove', (e) => {
      const rect = canvasScroll.getBoundingClientRect();
      const x = Math.max(0, Math.round(e.clientX - rect.left));
      const y = Math.max(0, Math.round(e.clientY - rect.top + canvasScroll.scrollTop));
      document.getElementById('coordsText').textContent = `X: ${x} px, Y: ${y} px`;
    });

    // Interactive Brush Tool on Canvas
    const paintCanvas = document.getElementById('paintCanvas');
    const ctx = paintCanvas.getContext('2d');
    let isDrawing = false;
    let currentTool = 'move';

    function resizePaintCanvas() {
      const art = document.getElementById('artboard');
      paintCanvas.width = canvasScroll.scrollWidth;
      paintCanvas.height = art.offsetHeight + 120;
    }
    window.addEventListener('resize', resizePaintCanvas);
    setTimeout(resizePaintCanvas, 300);

    function setTool(tool, label, btn) {
      currentTool = tool;
      document.getElementById('activeToolName').textContent = label;
      document.querySelectorAll('.tool-btn').forEach(b => b.classList.remove('active'));
      if (btn) btn.classList.add('active');

      if (tool === 'brush') {
        canvasScroll.classList.add('brush-mode');
        document.getElementById('clearPaintBtn').style.display = 'inline-block';
        resizePaintCanvas();
        showToast('Brush Active! Draw anywhere on the canvas.');
      } else {
        canvasScroll.classList.remove('brush-mode');
        document.getElementById('clearPaintBtn').style.display = 'none';
      }
    }

    function clearPaint() {
      ctx.clearRect(0, 0, paintCanvas.width, paintCanvas.height);
      showToast('Canvas strokes cleared!');
    }

    paintCanvas.addEventListener('mousedown', (e) => {
      if (currentTool !== 'brush') return;
      isDrawing = true;
      const rect = paintCanvas.getBoundingClientRect();
      ctx.beginPath();
      ctx.moveTo(e.clientX - rect.left, e.clientY - rect.top);
    });

    paintCanvas.addEventListener('mousemove', (e) => {
      if (!isDrawing || currentTool !== 'brush') return;
      const rect = paintCanvas.getBoundingClientRect();
      ctx.strokeStyle = getComputedStyle(document.documentElement).getPropertyValue('--ps-accent').trim();
      ctx.lineWidth = 4;
      ctx.lineCap = 'round';
      ctx.lineTo(e.clientX - rect.left, e.clientY - rect.top);
      ctx.stroke();
    });

    window.addEventListener('mouseup', () => {
      isDrawing = false;
    });

    // Keyboard Shortcuts (V, B, M, T, Z, I)
    window.addEventListener('keydown', (e) => {
      if (e.target.tagName === 'INPUT') return;
      const k = e.key.toLowerCase();
      if (k === 'v') document.querySelector('[data-tool="move"]').click();
      if (k === 'b') document.querySelector('[data-tool="brush"]').click();
      if (k === 'm') document.querySelector('[data-tool="marquee"]').click();
      if (k === 't') document.querySelector('[data-tool="type"]').click();
      if (k === 'i') cycleAccent();
      if (k === 'z') toggleZoom();
    });
  </script>
</body>
</html>
