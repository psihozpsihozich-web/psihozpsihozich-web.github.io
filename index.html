<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090b0f">
  <meta name="description" content="RBXBESTCHEAT.ORG — product ratings">
  <title>RBXBESTCHEAT.ORG — Ratings</title>
  <link rel="icon" href="blueberry-logo.webp" type="image/webp">
  <style>
    :root {
      --bg: #090b0f;
      --panel: #111419;
      --head: #0d1014;
      --line: rgba(255,255,255,.085);
      --text: #e9edf4;
      --muted: #7f8795;
      --green: #24e66f;
      --gold: #ffd43b;
      --star-off: #343a44;
      --danger: #ff3c3c;
    }

    * { box-sizing: border-box; }
    html { color-scheme: dark; }

    body {
      margin: 0;
      min-height: 100vh;
      background:
        radial-gradient(circle at 50% -20%, rgba(36,230,111,.055), transparent 25rem),
        var(--bg);
      color: var(--text);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    .page {
      width: min(860px, calc(100% - 22px));
      margin: 0 auto;
      padding: 18px 0 34px;
    }

    header {
      height: 52px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 4px;
    }

    .brand {
      color: #fff;
      text-decoration: none;
      font-size: 15px;
      font-weight: 850;
      letter-spacing: -.035em;
    }

    .brand b { color: var(--green); }

    .header-note {
      color: var(--muted);
      font-size: 10px;
      font-weight: 750;
      letter-spacing: .14em;
      text-transform: uppercase;
    }

    .section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin: 19px 4px 8px;
      color: #b7bfcc;
      font-size: 10px;
      font-weight: 850;
      letter-spacing: .14em;
      text-transform: uppercase;
    }

    .section-title:first-of-type { margin-top: 0; }
    .section-title .count { color: var(--muted); font-size: 9px; }
    .section-title.danger { color: var(--danger); }
    .section-title.danger .count { color: #a96a6a; }

    .rating-list {
      overflow: hidden;
      border: 1px solid var(--line);
      border-radius: 7px;
      background: var(--panel);
      box-shadow: 0 18px 42px rgba(0,0,0,.28);
    }

    .list-head,
    .rating-row {
      display: grid;
      grid-template-columns: 36px minmax(0,1fr) 78px 132px 52px;
      align-items: center;
      gap: 10px;
    }

    .list-head {
      min-height: 38px;
      padding: 0 12px;
      color: var(--muted);
      background: var(--head);
      border-bottom: 1px solid var(--line);
      font-size: 9px;
      font-weight: 800;
      letter-spacing: .11em;
      text-transform: uppercase;
    }

    .rating-row {
      --name-color: #24e66f;
      --name-glow: rgba(36,230,111,.16);
      position: relative;
      min-height: 47px;
      padding: 0 12px;
      overflow: hidden;
      border-bottom: 1px solid var(--line);
      transition: background .16s ease;
    }

    .product-cell {
      position: static;
      min-width: 0;
      overflow: hidden;
    }

    /* Sliding side panel only for Trusted Products */
    .type-badge {
      position: absolute;
      top: 0;
      right: 0;
      bottom: 0;
      z-index: 4;
      width: 92px;
      display: grid;
      place-items: center;
      border-left: 2px solid var(--name-color);
      background: linear-gradient(90deg, #11161d 0%, #181e27 100%);
      color: #dbe2ec;
      font-size: 9px;
      font-weight: 850;
      letter-spacing: .12em;
      text-transform: uppercase;
      white-space: nowrap;
      opacity: 0;
      transform: translateX(100%);
      pointer-events: none;
      box-shadow: -12px 0 24px rgba(0,0,0,.34);
      transition: transform .2s ease, opacity .16s ease;
    }

    .rating-row:hover .type-badge,
    .rating-row:focus-within .type-badge {
      opacity: 1;
      transform: translateX(0);
    }

    .rating-row:nth-child(odd),
    .untrusted-row:nth-child(odd) { background: rgba(255,255,255,.018); }
    .rating-row:last-child,
    .untrusted-row:last-child { border-bottom: 0; }
    .rating-row:hover { background: color-mix(in srgb, var(--name-color) 7%, #111419); }

    .list-head > span:first-child,
    .rating-row > .rank {
      justify-self: center;
      width: 36px;
      display: flex;
      align-items: center;
      justify-content: center;
      line-height: 1;
      text-align: center;
    }

    .rank {
      color: #9aa3b2;
      font-size: 12px;
      font-variant-numeric: tabular-nums;
      text-align: center;
    }

    .product {
      min-width: 0;
      overflow: hidden;
      color: var(--name-color);
      font-size: 13px;
      font-weight: 730;
      text-overflow: ellipsis;
      white-space: nowrap;
      text-shadow: 0 0 14px var(--name-glow);
    }

    .release {
      color: #b8c2d1;
      font-size: 12px;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .release.unknown { color: #5f6774; }

    .stars {
      --fill: 100%;
      position: relative;
      display: inline-block;
      width: max-content;
      font-size: 17px;
      line-height: 1;
      letter-spacing: 2px;
      white-space: nowrap;
    }

    .stars::before { content: "★★★★★"; color: var(--star-off); }
    .stars::after {
      content: "★★★★★";
      position: absolute;
      inset: 0 auto 0 0;
      width: var(--fill);
      overflow: hidden;
      color: var(--gold);
      text-shadow: 0 0 12px rgba(255,212,59,.15);
    }

    .score {
      justify-self: end;
      color: #cbd2dc;
      font-size: 12px;
      font-weight: 780;
      font-variant-numeric: tabular-nums;
    }

    .score span { color: var(--muted); font-size: 10px; font-weight: 700; }

    /* Untrusted: standard dark background, only data is red */
    .untrusted { background: var(--panel); border-color: var(--line); }

    .untrusted-head,
    .untrusted-row {
      display: grid;
      grid-template-columns: 36px 140px minmax(0,1fr) 34px 52px;
      align-items: center;
      gap: 10px;
    }

    .untrusted-head {
      min-height: 38px;
      padding: 0 12px;
      color: var(--muted);
      background: var(--head);
      border-bottom: 1px solid var(--line);
      font-size: 9px;
      font-weight: 800;
      letter-spacing: .11em;
      text-transform: uppercase;
    }

    .untrusted-row {
      min-height: 45px;
      padding: 0 12px;
      border-bottom: 1px solid var(--line);
      transition: background .16s ease;
    }

    .untrusted-row:hover { background: rgba(255,255,255,.035); }

    .untrusted-name {
      color: var(--danger);
      text-shadow: 0 0 12px rgba(255,60,60,.14);
    }

    .reason {
      min-width: 0;
      overflow: hidden;
      color: #ff6d6d;
      font-size: 11px;
      font-weight: 650;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .one-star {
      justify-self: center;
      color: var(--danger);
      font-size: 18px;
      line-height: 1;
      text-shadow: 0 0 12px rgba(255,60,60,.22);
    }

    .danger-score { color: #ff6d6d; }
    .danger-score span { color: #9b6161; }



    .category-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2px;
      width: min(390px, 100%);
      margin: 0 auto 16px;
      padding: 2px;
      border: 1px solid var(--line);
      border-radius: 7px;
      background: var(--head);
    }
    .category-tab {
      appearance: none;
      border: 0;
      border-radius: 5px;
      padding: 9px 12px;
      background: transparent;
      color: var(--muted);
      font: 800 10px/1 Inter, ui-sans-serif, system-ui, sans-serif;
      letter-spacing: .14em;
      cursor: pointer;
      transition: background .16s ease, color .16s ease, box-shadow .16s ease;
    }
    .category-tab:hover { color: #cbd2dc; background: rgba(255,255,255,.025); }
    .category-tab.active {
      color: var(--green);
      background: rgba(36,230,111,.075);
      box-shadow: inset 0 0 0 1px rgba(36,230,111,.18);
    }
    .category-panel { display: none; }
    .category-panel.active { display: block; }
    .rating-note {
      position: relative;
      width: min(760px, 100%);
      margin: 4px auto 14px;
      padding: 10px 18px;
      border: 1px solid rgba(36,230,111,.28);
      border-radius: 999px;
      background: linear-gradient(90deg, rgba(36,230,111,.035), rgba(36,230,111,.12), rgba(36,230,111,.035));
      color: #dcebe2;
      font-size: 10px;
      font-weight: 800;
      line-height: 1.4;
      letter-spacing: .035em;
      text-align: center;
      text-transform: none;
      box-shadow: 0 8px 22px rgba(0,0,0,.16), inset 0 0 0 1px rgba(255,255,255,.025);
    }
    .rating-note::before,
    .rating-note::after {
      content: '';
      position: absolute;
      top: 50%;
      width: 18px;
      height: 1px;
      background: linear-gradient(90deg, transparent, rgba(36,230,111,.55));
      transform: translateY(-50%);
    }
    .rating-note::before { left: -10px; }
    .rating-note::after { right: -10px; transform: translateY(-50%) rotate(180deg); }
    .executor-head,
    .executor-row {
      display: grid;
      grid-template-columns: 34px minmax(0,1fr) 82px 105px 62px minmax(115px,1fr) 64px;
      align-items: center;
      gap: 9px;
    }
    .executor-head {
      min-height: 38px;
      padding: 0 12px;
      color: var(--muted);
      background: var(--head);
      border-bottom: 1px solid var(--line);
      font-size: 8px;
      font-weight: 800;
      letter-spacing: .08em;
      text-transform: uppercase;
      text-align: center;
      line-height: 1.2;
    }
    .executor-row {
      min-height: 45px;
      padding: 0 12px;
      border-bottom: 1px solid var(--line);
      transition: background .16s ease;
    }
    .executor-row:nth-child(odd) { background: rgba(255,255,255,.018); }
    .executor-row:hover { background: rgba(36,230,111,.045); }
    .executor-row:last-child { border-bottom: 0; }
    .executor-name {
      min-width: 0;
      overflow: hidden;
      color: var(--green);
      font-size: 13px;
      font-weight: 730;
      text-overflow: ellipsis;
      white-space: nowrap;
      text-shadow: 0 0 14px rgba(36,230,111,.16);
    }
    .executor-cell {
      color: #b8c2d1;
      font-size: 12px;
      white-space: nowrap;
      text-align: center;
    }
    .executor-trust {
      justify-self: center;
      min-width: 42px;
      padding: 3px 7px;
      border-radius: 3px;
      background: #168c17;
      color: #fff;
      font-size: 11px;
      font-weight: 850;
      line-height: 1;
      text-align: center;
      box-shadow: 0 0 10px rgba(36,230,111,.08);
    }
    .executor-type {
      color: #b8c2d1;
      font-size: 11px;
      text-align: center;
      white-space: nowrap;
    }
    .executor-unc {
      color: #cbd2dc;
      font-size: 12px;
      font-weight: 780;
      font-variant-numeric: tabular-nums;
      text-align: center;
    }
    .executor-unc::after {
      content: ' UNC';
      color: var(--muted);
      font-size: 8px;
      font-weight: 700;
    }
    .executor-warning .executor-name { color: #ffad18; text-shadow: 0 0 12px rgba(255,173,24,.14); }
    .executor-warning .executor-trust { background: #8d5708; }
    .executor-danger .executor-name { color: var(--danger); text-shadow: 0 0 12px rgba(255,60,60,.14); }
    .executor-status { font-size: 11px; color: #ff6d6d; text-align:center; }
    .unc-footer {
      margin: 9px 4px 0;
      color: #727b89;
      font-size: 8px;
      font-weight: 850;
      letter-spacing: .16em;
      text-align: right;
      text-transform: uppercase;
    }
    .unc-footer span { color: #aab3c0; }
    @media (max-width: 650px) {
      .category-tabs { width: 100%; margin-bottom: 11px; }
      .category-tab { padding: 8px 8px; font-size: 9px; }
      .executor-head { display:none; }
      .executor-row { grid-template-columns: 27px minmax(88px,.95fr) 66px 52px; gap: 7px; padding: 0 8px; }
      .executor-row .executor-type, .executor-row .executor-unc { display:none; }
      .executor-row::after { content: attr(data-unc); color:#aeb7c5; font-size:10px; text-align:right; }
      .unc-footer { font-size: 7px; }
    }

    @media (max-width: 650px) {
      .page { width: min(100% - 10px, 860px); padding-top: 7px; }
      header { height: 45px; padding: 0 6px; }
      .header-note { display: none; }

      .list-head,
      .rating-row {
        grid-template-columns: 27px minmax(0,1fr) 68px 45px;
        gap: 7px;
        padding-left: 8px;
        padding-right: 8px;
      }

      .list-head { font-size: 8px; }
      .list-head > span:first-child,
      .rating-row > .rank { width: 27px; }
      .list-head .rating-head { display: none; }
      .rating-row { min-height: 43px; }
      .type-badge {
        width: 76px;
        font-size: 8px;
      }
      .product { font-size: 12px; }
      .release { font-size: 11px; }
      .stars { display: none; }
      .score { font-size: 11px; }

      .untrusted-head { display: none; }
      .untrusted-row {
        grid-template-columns: 25px minmax(88px,.7fr) minmax(0,1.4fr) 20px 43px;
        gap: 6px;
        min-height: 48px;
        padding: 0 8px;
      }
      .reason { font-size: 10px; white-space: normal; line-height: 1.15; }
      .one-star { font-size: 16px; }
      .danger-score { font-size: 10px; }
    }
  
    /* Executors: use the exact visual language of the Externals tab */
    .executor-head, .executor-row {
      grid-template-columns: 36px minmax(0,1fr) 78px 118px 86px 132px 64px;
      gap: 10px;
    }
    .executor-head {
      min-height: 38px;
      padding: 0 12px;
      color: var(--muted);
      background: var(--head);
      border-bottom: 1px solid var(--line);
      font-size: 9px;
      font-weight: 800;
      letter-spacing: .11em;
      text-transform: uppercase;
      text-align: center;
      line-height: 1.15;
    }
    .executor-row {
      min-height: 47px;
      padding: 0 12px;
      border-bottom: 1px solid var(--line);
      background: var(--panel);
      transition: background .16s ease;
    }
    .executor-row:nth-child(odd) { background: rgba(255,255,255,.018); }
    .executor-row:hover { background: color-mix(in srgb, var(--executor-accent, var(--green)) 7%, #111419); }
    .executor-row:last-child { border-bottom: 0; }
    .executor-name {
      min-width: 0;
      overflow: hidden;
      color: var(--executor-accent, var(--green));
      font-size: 13px;
      font-weight: 730;
      text-overflow: ellipsis;
      white-space: nowrap;
      text-shadow: 0 0 14px color-mix(in srgb, var(--executor-accent, var(--green)) 35%, transparent);
    }
    .executor-cell, .executor-type, .executor-unc {
      color: #b8c2d1;
      font-size: 12px;
      font-variant-numeric: tabular-nums;
      text-align: center;
      white-space: nowrap;
    }
    .executor-trust {
      justify-self: center;
      min-width: 48px;
      padding: 4px 7px;
      border-radius: 3px;
      background: #168c17;
      color: #fff;
      font-size: 11px;
      font-weight: 850;
      line-height: 1;
      text-align: center;
    }
    .executor-trust::before { content: '♥ '; font-size: 9px; }
    .executor-trust::after { content: ''; }
    .executor-type { font-size: 12px; }
    .executor-unc { color: #cbd2dc; font-weight: 780; }
    .executor-unc::after { content: ''; }
    .executor-warning { --executor-accent: #ffad18; }
    .executor-warning .executor-name { color: #ffad18; text-shadow: 0 0 12px rgba(255,173,24,.14); }
    .executor-warning .executor-trust { background: #8d5708; }
    .executor-danger { --executor-accent: var(--danger); }
    .executor-danger .executor-name { color: var(--danger); text-shadow: 0 0 12px rgba(255,60,60,.14); }
    .executor-danger .executor-trust { background: #8d2222; }
    .executor-status { font-size: 11px; color: #ff6d6d; text-align: center; }
    .unc-footer { margin: 10px 4px 0; color: #737c89; font-size: 9px; font-weight: 850; letter-spacing: .14em; text-align: right; text-transform: uppercase; }
    .unc-footer span { color: #aab3c0; }
    @media (max-width: 650px) {
      .executor-head { display: none; }
      .executor-row { grid-template-columns: 27px minmax(0,1fr) 68px 58px; gap: 7px; padding: 0 8px; }
      .executor-row .executor-type, .executor-row .executor-unc { display:none; }
      .executor-row::after { content: attr(data-unc); color:#aeb7c5; font-size:10px; text-align:right; }
    }

  
    /* Executor rating: same star visual as Externals */
    .executor-list .executor-head,
    .executor-list .executor-row {
      grid-template-columns: 36px 1fr 78px 100px 92px 150px 62px;
    }

    .executor-list .executor-head span:nth-child(2) {
      justify-self: start;
      text-align: left;
      padding-left: 0;
    }

    .executor-list .executor-row .product-cell,
    .executor-list .executor-row .product {
      justify-self: start;
      text-align: left;
    }

    .executor-list .executor-stars {
      display: inline-block;
      position: relative;
      width: max-content;
      font-size: 17px;
      line-height: 1;
      letter-spacing: 2px;
      white-space: nowrap;
    }

    .executor-list .executor-stars::before {
      content: "★★★★★";
      color: var(--star-off);
    }

    .executor-list .executor-stars::after {
      content: "★★★★★";
      position: absolute;
      inset: 0 auto 0 0;
      width: var(--fill);
      overflow: hidden;
      color: var(--gold);
      text-shadow: 0 0 12px rgba(255,212,59,.15);
    }

    @media (max-width: 650px) {
      .executor-list .executor-head,
      .executor-list .executor-row {
        grid-template-columns: 27px minmax(95px,1fr) 58px 50px 45px;
      }

      .executor-list .executor-stars {
        font-size: 14px;
        letter-spacing: 1px;
      }
    }

  
    /* EXECUTORS: intentionally mirror the EXTERNALS table */
    .executor-head, .executor-row {
      display:grid;
      grid-template-columns: 36px minmax(0,1fr) 78px 118px 92px 132px 64px;
      align-items:center;
      gap:10px;
    }
    .executor-head span:nth-child(2) { justify-self:start; text-align:left; }
    .executor-row .executor-name { justify-self:start; text-align:left; }
    .executor-row .executor-stars { justify-self:center; }
    .executor-stars {
      --fill:100%; position:relative; display:inline-block; width:max-content;
      font-size:17px; line-height:1; letter-spacing:2px; white-space:nowrap;
    }
    .executor-stars::before { content:"★★★★★"; color:var(--star-off); }
    .executor-stars::after {
      content:"★★★★★"; position:absolute; inset:0 auto 0 0; width:var(--fill);
      overflow:hidden; color:var(--gold); text-shadow:0 0 12px rgba(255,212,59,.15);
    }
    .executor-trust { background:transparent !important; padding:0 !important; min-width:0 !important; }
    .executor-warning .executor-stars::after { color:var(--gold); }
    .executor-danger .executor-stars::after { color:var(--danger); }
    @media (max-width:650px){
      .executor-head{display:none;}
      .executor-row{grid-template-columns:27px minmax(0,1fr) 68px 58px;gap:7px;padding:0 8px;}
      .executor-row .executor-type,.executor-row .executor-unc{display:none;}
      .executor-row::after{content:attr(data-unc);color:#aeb7c5;font-size:10px;text-align:right;}
      .executor-stars{font-size:14px;letter-spacing:1px;}
    }

  


    /* Trusted executor names: green at the top, gradually shifting to yellow at the bottom. */
    .trusted-executors-list .executor-row { --executor-accent: var(--green); }
    .trusted-executors-list .executor-name {
      color: var(--executor-accent);
      text-shadow: 0 0 14px color-mix(in srgb, var(--executor-accent) 35%, transparent);
    }
    .trusted-executors-list .executor-row:hover {
      background: color-mix(in srgb, var(--executor-accent) 7%, #111419);
    }
    .trusted-executors-list .executor-stars::after { color: var(--gold) !important; }

    /* Executors: remove Scammer / Contact / Status columns from the final untrusted table */
    .executor-danger-list .executor-head,
    .executor-danger-list .executor-row {
      grid-template-columns: 36px minmax(0,1fr) minmax(115px,1fr) 92px 64px;
    }

    .executor-danger-list .executor-stars::after { color: var(--danger) !important; }

    @media (max-width: 650px) {
      .executor-danger-list .executor-row {
        grid-template-columns: 27px minmax(88px,.95fr) 1fr 45px 58px;
      }
    }

    /* EXECUTORS: Untrusted Products */
    .executors-panel .executor-danger .executor-name {
      color: var(--danger);
      text-shadow: 0 0 12px rgba(255,60,60,.14);
    }

    .executors-panel .executor-danger:hover {
      background: rgba(255,60,60,.045);
    }

    .executors-panel .executor-danger .executor-unc {
      color: #ff6d6d;
      font-weight: 780;
      font-variant-numeric: tabular-nums;
    }

    .executors-panel .executor-danger .executor-status {
      color: #ff6d6d;
    }

    .executors-panel .section-title.danger {
      color: var(--danger);
    }

  </style>
</head>
<body>
  <div class="page">
    <header>
      <a class="brand" href="/">RBXBESTCHEAT<b>.</b>ORG</a>
      <span class="header-note">Product ratings</span>
    </header>

    <div class="rating-note">Rating was created by 100+ people based on all factors, and reviews.</div>

    <nav class="category-tabs" aria-label="Category">
      <button class="category-tab active" type="button" data-category="externals">EXTERNALS</button>
      <button class="category-tab" type="button" data-category="executors">EXECUTORS</button>
    </nav>

    <section id="externals" class="category-panel active" aria-label="Externals">
    <div class="section-title">
      <span>Trusted Products</span>
      <span class="count">12 products</span>
    </div>

    <main class="rating-list" aria-label="Trusted Products rating">
      <div class="list-head" aria-hidden="true">
        <span>#</span><span>Product</span><span>Release</span><span class="rating-head">Rating</span><span>Score</span>
      </div>

      <div class="rating-row" data-score="4.72">
        <span class="rank">1</span>
        <span class="product-cell"><span class="product">Serotonin</span><span class="type-badge">External</span></span>
        <span class="release">07/2025</span>
        <span class="stars" style="--fill:94.4%" aria-label="4.72 out of 5 stars"></span>
        <span class="score">4.72 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="4.52">
        <span class="rank">2</span>
        <span class="product-cell"><span class="product">Blueberry</span><span class="type-badge">External</span></span>
        <span class="release">06/2025</span>
        <span class="stars" style="--fill:90.4%" aria-label="4.52 out of 5 stars"></span>
        <span class="score">4.52 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="4.65">
        <span class="rank">3</span>
        <span class="product-cell"><span class="product">Matcha</span><span class="type-badge">External</span></span>
        <span class="release">08/2024</span>
        <span class="stars" style="--fill:93.0%" aria-label="4.65 out of 5 stars"></span>
        <span class="score">4.65 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="4.58">
        <span class="rank">4</span>
        <span class="product-cell"><span class="product">Severe</span><span class="type-badge">External</span></span>
        <span class="release">06/2023</span>
        <span class="stars" style="--fill:91.6%" aria-label="4.58 out of 5 stars"></span>
        <span class="score">4.58 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="4.33">
        <span class="rank">5</span>
        <span class="product-cell"><span class="product">Photon</span><span class="type-badge">External</span></span>
        <span class="release">07/2024</span>
        <span class="stars" style="--fill:86.6%" aria-label="4.33 out of 5 stars"></span>
        <span class="score">4.33 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="4.18">
        <span class="rank">6</span>
        <span class="product-cell"><span class="product">Dx9ware</span><span class="type-badge">External</span></span>
        <span class="release">06/2020</span>
        <span class="stars" style="--fill:83.6%" aria-label="4.18 out of 5 stars"></span>
        <span class="score">4.18 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="4.08">
        <span class="rank">7</span>
        <span class="product-cell"><span class="product">Matrix Hub</span><span class="type-badge">External</span></span>
        <span class="release">01/2024</span>
        <span class="stars" style="--fill:81.6%" aria-label="4.08 out of 5 stars"></span>
        <span class="score">4.08 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="4.01">
        <span class="rank">8</span>
        <span class="product-cell"><span class="product">Melatonin</span><span class="type-badge">External</span></span>
        <span class="release">07/2024</span>
        <span class="stars" style="--fill:80.2%" aria-label="4.01 out of 5 stars"></span>
        <span class="score">4.01 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="3.92">
        <span class="rank">9</span>
        <span class="product-cell"><span class="product">Isabelle</span><span class="type-badge">External</span></span>
        <span class="release">02/2025</span>
        <span class="stars" style="--fill:78.4%" aria-label="3.92 out of 5 stars"></span>
        <span class="score">3.92 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="3.77">
        <span class="rank">10</span>
        <span class="product-cell"><span class="product">Vector</span><span class="type-badge">External</span></span>
        <span class="release">10/2024</span>
        <span class="stars" style="--fill:75.4%" aria-label="3.77 out of 5 stars"></span>
        <span class="score">3.77 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="3.69">
        <span class="rank">11</span>
        <span class="product-cell"><span class="product">Valex</span><span class="type-badge">External</span></span>
        <span class="release">06/2025</span>
        <span class="stars" style="--fill:73.8%" aria-label="3.69 out of 5 stars"></span>
        <span class="score">3.69 <span>/5</span></span>
      </div>
      <div class="rating-row" data-score="3.50">
        <span class="rank">12</span>
        <span class="product-cell"><span class="product">Aimmy</span><span class="type-badge">AI</span></span>
        <span class="release">09/2024</span>
        <span class="stars" style="--fill:70%" aria-label="3.50 out of 5 stars"></span>
        <span class="score">3.50 <span>/5</span></span>
      </div>
</main>

    


    <div class="section-title danger">
      <span>Untrusted Products</span>
      <span class="count">25 products</span>
    </div>

    <section class="rating-list untrusted" aria-label="Untrusted Products">
      <div class="untrusted-head" aria-hidden="true">
        <span>#</span><span>Product</span><span>Reported issue</span><span>Rating</span><span>Score</span>
      </div>
      <div class="untrusted-row">
        <span class="rank">1</span>
        <span class="product untrusted-name">Yerba</span>
        <span class="reason">Multiple Exit Scams + Scammers</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">2</span>
        <span class="product untrusted-name">Haze/Myst</span>
        <span class="reason">Exit Scam + Multiple Scams</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">3</span>
        <span class="product untrusted-name">Horizon</span>
        <span class="reason">Multiple Scams</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">4</span>
        <span class="product untrusted-name">Havoc</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">5</span>
        <span class="product untrusted-name">Antagonist</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">6</span>
        <span class="product untrusted-name">Alysum</span>
        <span class="reason">Multiple Exit Scams</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">7</span>
        <span class="product untrusted-name">Intelect</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">8</span>
        <span class="product untrusted-name">Mirage</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">9</span>
        <span class="product untrusted-name">Charm</span>
        <span class="reason">Malware + Fake Software</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">10</span>
        <span class="product untrusted-name">Thrax</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">11</span>
        <span class="product untrusted-name">Trident</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">12</span>
        <span class="product untrusted-name">Auxia</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">13</span>
        <span class="product untrusted-name">Linora</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">14</span>
        <span class="product untrusted-name">Intellect</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">15</span>
        <span class="product untrusted-name">Yuki</span>
        <span class="reason">Exit Scam + Malware</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">16</span>
        <span class="product untrusted-name">Quiet/Hoax</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">17</span>
        <span class="product untrusted-name">Trace</span>
        <span class="reason">Exit Scam + Pedophile report</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">18</span>
        <span class="product untrusted-name">Stellar</span>
        <span class="reason">Exit Scam + Malware</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">19</span>
        <span class="product untrusted-name">Deposit</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">20</span>
        <span class="product untrusted-name">Tsurugi</span>
        <span class="reason">Exit Scam + Malware</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">21</span>
        <span class="product untrusted-name">XVI</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">22</span>
        <span class="product untrusted-name">Orthodox</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">23</span>
        <span class="product untrusted-name">Embolism</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">24</span>
        <span class="product untrusted-name">Aurora/Detour</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
      <div class="untrusted-row">
        <span class="rank">25</span>
        <span class="product untrusted-name">Prynce</span>
        <span class="reason">Exit Scam</span>
        <span class="one-star" aria-label="1 out of 5 stars">★</span>
        <span class="score danger-score">1.00 <span>/5</span></span>
      </div>
    </section>

    </section>

    <section id="executors" class="category-panel" aria-label="Executors">
      <div class="section-title">
        <span>Trusted Products</span>
        <span class="count">29 products</span>
      </div>
      <section class="rating-list trusted-executors-list" aria-label="Trusted Executors">
        <div class="executor-head" aria-hidden="true"><span>#</span><span>Product</span><span>Release</span><span>Last Detection</span><span>Rating</span><span>Type</span><span>UNC Level</span></div>
        <div class="executor-row" data-unc="99%"><span class="rank">1</span><span class="executor-name">Zenith</span><span class="executor-cell">12/2024</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:90%" aria-label="90 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">99%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">2</span><span class="executor-name">Delta</span><span class="executor-cell">02/2022</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:85%" aria-label="85 rating"></span><span class="executor-type">Android/iOS</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="98%"><span class="rank">3</span><span class="executor-name">Codex</span><span class="executor-cell">10/2023</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:85%" aria-label="85 rating"></span><span class="executor-type">Windows/Android/iOS</span><span class="executor-unc">98%</span></div>
        <div class="executor-row" data-unc="98%"><span class="rank">4</span><span class="executor-name">Macsploit</span><span class="executor-cell">12/2023</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:85%" aria-label="85 rating"></span><span class="executor-type">Macintosh</span><span class="executor-unc">98%</span></div>
        <div class="executor-row" data-unc="66%"><span class="rank">5</span><span class="executor-name">Solara</span><span class="executor-cell">04/2024</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:85%" aria-label="85 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">66%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">6</span><span class="executor-name">Wave</span><span class="executor-cell">05/2024</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:85%" aria-label="85 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="97%"><span class="rank">7</span><span class="executor-name">Hydrogen</span><span class="executor-cell">07/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:85%" aria-label="85 rating"></span><span class="executor-type">Macintosh</span><span class="executor-unc">97%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">8</span><span class="executor-name">Sirhurt</span><span class="executor-cell">12/2015</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">9</span><span class="executor-name">Nihon</span><span class="executor-cell">01/2021</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="99%"><span class="rank">10</span><span class="executor-name">Cryptic</span><span class="executor-cell">07/2024</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows/Android/iOS</span><span class="executor-unc">99%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">11</span><span class="executor-name">Seliware</span><span class="executor-cell">09/2024</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">12</span><span class="executor-name">Swift</span><span class="executor-cell">10/2024</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">13</span><span class="executor-name">Velocity</span><span class="executor-cell">01/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="99%"><span class="rank">14</span><span class="executor-name">Potassium</span><span class="executor-cell">02/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">99%</span></div>
        <div class="executor-row" data-unc="99%"><span class="rank">15</span><span class="executor-name">Volcano</span><span class="executor-cell">04/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">99%</span></div>
        <div class="executor-row" data-unc="99%"><span class="rank">16</span><span class="executor-name">Valex</span><span class="executor-cell">06/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:80%" aria-label="80 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">99%</span></div>

        <div class="executor-row" data-unc="88%"><span class="rank">17</span><span class="executor-name">KRNL</span><span class="executor-cell">12/2020</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:75%" aria-label="75 rating"></span><span class="executor-type">Android</span><span class="executor-unc">88%</span></div>
        <div class="executor-row" data-unc="98%"><span class="rank">18</span><span class="executor-name">Arceus X</span><span class="executor-cell">02/2023</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:70%" aria-label="70 rating"></span><span class="executor-type">Android/iOS</span><span class="executor-unc">98%</span></div>
        <div class="executor-row" data-unc="100%"><span class="rank">19</span><span class="executor-name">Apple-Ware</span><span class="executor-cell">04/2024</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:70%" aria-label="70 rating"></span><span class="executor-type">iOS</span><span class="executor-unc">100%</span></div>
        <div class="executor-row" data-unc="82%"><span class="rank">20</span><span class="executor-name">Xeno</span><span class="executor-cell">09/2024</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:70%" aria-label="70 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">82%</span></div>
        <div class="executor-row" data-unc="98%"><span class="rank">21</span><span class="executor-name">Ronix</span><span class="executor-cell">01/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:70%" aria-label="70 rating"></span><span class="executor-type">Windows/Android</span><span class="executor-unc">98%</span></div>
        <div class="executor-row" data-unc="84%"><span class="rank">22</span><span class="executor-name">Nezur</span><span class="executor-cell">10/2023</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:65%" aria-label="65 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">84%</span></div>
        <div class="executor-row" data-unc="98%"><span class="rank">23</span><span class="executor-name">JJSploit</span><span class="executor-cell">12/2017</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:60%" aria-label="60 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">98%</span></div>
        <div class="executor-row" data-unc="98%"><span class="rank">24</span><span class="executor-name">Vega X</span><span class="executor-cell">09/2021</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:60%" aria-label="60 rating"></span><span class="executor-type">Windows/Android</span><span class="executor-unc">98%</span></div>
        <div class="executor-row" data-unc="89%"><span class="rank">25</span><span class="executor-name">Zorara</span><span class="executor-cell">07/2024</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:60%" aria-label="60 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">89%</span></div>
        <div class="executor-row" data-unc="77%"><span class="rank">26</span><span class="executor-name">MantiWPF</span><span class="executor-cell">07/2024</span><span class="executor-cell">03/2025</span><span class="stars executor-stars" style="--fill:55%" aria-label="55 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">77%</span></div>
        <div class="executor-row" data-unc="97%"><span class="rank">27</span><span class="executor-name">Salad</span><span class="executor-cell">07/2024</span><span class="executor-cell">12/2024</span><span class="stars executor-stars" style="--fill:55%" aria-label="55 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">97%</span></div>
        <div class="executor-row" data-unc="84%"><span class="rank">28</span><span class="executor-name">Bytebreaker</span><span class="executor-cell">02/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:55%" aria-label="55 rating"></span><span class="executor-type">Windows</span><span class="executor-unc">84%</span></div>
        <div class="executor-row" data-unc="99%"><span class="rank">29</span><span class="executor-name">ReveliX</span><span class="executor-cell">01/2025</span><span class="executor-cell">Never</span><span class="stars executor-stars" style="--fill:50%" aria-label="50 rating"></span><span class="executor-type">Android</span><span class="executor-unc">99%</span></div>
      </section>

      <div class="section-title danger">
        <span>Untrusted Products</span>
        <span class="count">4 products</span>
      </div>
      <section class="rating-list untrusted executor-danger-list" aria-label="Untrusted Executors">
        <div class="executor-head" aria-hidden="true"><span>#</span><span>Product</span><span>Summary</span><span>Rating</span><span>UNC Level</span></div>
        <div class="executor-row executor-danger" data-unc="100%"><span class="rank">1</span><span class="executor-name">Patchmade</span><span class="executor-cell">Exit scam</span><span class="stars executor-stars" style="--fill:20%" aria-label="1 out of 5 stars"></span><span class="executor-unc">100%</span></div>
        <div class="executor-row executor-danger" data-unc="100%"><span class="rank">2</span><span class="executor-name">Mooze</span><span class="executor-cell">Malware</span><span class="stars executor-stars" style="--fill:20%" aria-label="1 out of 5 stars"></span><span class="executor-unc">100%</span></div>
        <div class="executor-row executor-danger" data-unc="100%"><span class="rank">3</span><span class="executor-name">Atlantis</span><span class="executor-cell">Exit Scam + Malware</span><span class="stars executor-stars" style="--fill:20%" aria-label="1 out of 5 stars"></span><span class="executor-unc">100%</span></div>
        <div class="executor-row executor-danger" data-unc="100%"><span class="rank">4</span><span class="executor-name">Evon</span><span class="executor-cell">Malware</span><span class="stars executor-stars" style="--fill:20%" aria-label="1 out of 5 stars"></span><span class="executor-unc">100%</span></div>
      </section>
    </section>
  </div>

  <script>
    document.querySelectorAll('.category-tab').forEach((tab) => {
      tab.addEventListener('click', () => {
        document.querySelectorAll('.category-tab').forEach((t) => t.classList.remove('active'));
        document.querySelectorAll('.category-panel').forEach((p) => p.classList.remove('active'));
        tab.classList.add('active');
        const panel = document.getElementById(tab.dataset.category);
        if (panel) panel.classList.add('active');
      });
    });


    // Apply green -> yellow from the first trusted executor to the last.
    const trustedRows = document.querySelectorAll('#executors .trusted-executors-list .executor-row');
    trustedRows.forEach((row, index) => {
      const t = trustedRows.length <= 1 ? 0 : index / (trustedRows.length - 1);
      const hue = 140 - (95 * t);
      row.style.setProperty('--executor-accent', `hsl(${hue} 90% 55%)`);
    });

    document.querySelectorAll('.rating-row[data-score]').forEach((row) => {
      const score = Number(row.dataset.score);
      const hue = Math.max(24, Math.min(132, 24 + (score - 3) * 54));
      row.style.setProperty('--name-color', `hsl(${hue} 90% 55%)`);
      row.style.setProperty('--name-glow', `hsl(${hue} 90% 55% / .17)`);
    });
  </script>
</body>
</html>
