---
title: "Web Foundations for Security"
date: 2026-11-01
categories: [Club]
tags: [Web Security]
---

<style>
.lx{--surface:#ffffff;--surface-2:#f3f4fb;--text:#1f2433;--muted:#667089;--border:#e1e4f0;--accent:#4338ca;--accent-2:#0d9488;--accent-soft:#eceafd;--warn:#b45309;--crit:#b91c1c;--code-bg:#0b0f1d;--code-bar:#121830;--code-border:#1d2540;--code-fg:#d6def0;--inline-bg:#ebecfb;--inline-fg:#3730a3;--shadow:0 1px 2px rgba(20,24,50,.06),0 8px 24px rgba(20,24,50,.06);--mono:ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;--sans:-apple-system,BlinkMacSystemFont,"Segoe UI",Inter,Roboto,"Helvetica Neue",Arial,sans-serif;position:relative;box-sizing:border-box;max-width:920px;margin:0 auto;padding:clamp(16px,4vw,40px);background:var(--surface);color:var(--text);font-family:var(--sans);font-size:1.02rem;line-height:1.75;border:1px solid var(--border);border-radius:16px;box-shadow:var(--shadow)}
.lx[data-theme="dark"]{--surface:#0e1322;--surface-2:#151b30;--text:#dde3f0;--muted:#8e99b5;--border:#222a45;--accent:#8b9cf8;--accent-2:#2dd4bf;--accent-soft:#1a2144;--warn:#e0a458;--crit:#f07178;--code-bg:#080b16;--code-bar:#0d1224;--code-border:#1d2540;--inline-bg:#1b2347;--inline-fg:#aab6fb;--shadow:0 1px 2px rgba(0,0,0,.35),0 8px 24px rgba(0,0,0,.3)}
.lx *,.lx *::before,.lx *::after{box-sizing:border-box}
.lx-hero{position:relative;overflow:hidden;margin:0 0 1.75rem;padding:1.1rem 1.4rem 1.6rem;border-radius:14px;background:linear-gradient(135deg,#0e1322,#1a1f4d);color:#e6eaf6}
.lx-hero .lx-term{display:flex;align-items:center;gap:7px;margin-bottom:1.3rem;padding-right:7rem}
.lx-hero .dot{flex:none;display:inline-block;width:10px;height:10px;border-radius:50%;background:#34406a}
.lx-hero .lx-addr{display:inline-flex;align-items:center;gap:7px;min-width:0;margin-left:8px;padding:.15rem .75rem;border-radius:999px;background:rgba(255,255,255,.07);font-family:var(--mono);font-size:.78rem;color:#a7b3d0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.lx-hero .lx-addr svg{flex:none;color:#2dd4bf}
.lx-hero .lx-kicker{position:relative;margin:0 0 .5rem;font-family:var(--mono);font-size:.85rem;color:#9aa8d6}
.lx-hero .lx-kicker::after{content:"";display:inline-block;width:.55em;height:1.05em;margin-left:5px;background:#8b9cf8;vertical-align:-.17em;animation:lx-blink 1.2s steps(1) infinite}
.lx-hero .lx-title{position:relative;margin:0;font-size:clamp(1.8rem,5vw,2.6rem);line-height:1.15;font-weight:700;letter-spacing:-.02em;color:#f8fafc}
.lx-hero .lx-sub{position:relative;margin:.7rem 0 0;max-width:52ch;font-size:1rem;line-height:1.6;color:#b9c3dc}
.lx-hero .lx-chips{position:relative;display:flex;flex-wrap:wrap;gap:8px;margin-top:1.2rem}
.lx-hero .lx-chips span{padding:.2rem .7rem;border:1px solid rgba(160,174,215,.35);border-radius:999px;font-size:.82rem;color:#cbd3e8}
.lx-hero .lx-wire{position:absolute;right:1.4rem;bottom:1rem;width:190px;height:auto;opacity:.9}
.lx-toggle{position:absolute;top:.9rem;right:1rem;z-index:2;padding:.25rem .75rem;border:1px solid rgba(160,174,215,.4);border-radius:999px;background:transparent;color:#cbd3e8;font:inherit;font-size:.8rem;line-height:1.5;cursor:pointer}
.lx-toggle:hover{background:rgba(160,174,215,.15)}
.lx-toc{margin:0 0 2rem;padding:1rem 1.25rem;border:1px solid var(--border);border-radius:12px;background:var(--surface-2)}
.lx-toc .toc-title{margin:0 0 .5rem;font-weight:650;color:var(--text)}
.lx-toc ul{display:grid;grid-template-columns:1fr 1fr;gap:.1rem 1.5rem;margin:0;padding:0;list-style:none}
.lx-toc li{margin:0;padding:0}
.lx-toc a{display:block;padding:.18rem 0;color:var(--muted);font-size:.93rem;line-height:1.5;text-decoration:none}
.lx-toc a:hover{color:var(--accent)}
.lx h2{margin:2.8rem 0 1rem;padding-bottom:.55rem;border-bottom:1px solid var(--border);font-size:1.55rem;line-height:1.3;font-weight:700;letter-spacing:-.01em;color:var(--text);scroll-margin-top:16px}
.lx h2::before{content:"";display:inline-block;width:5px;height:1.05em;margin-right:.65rem;border-radius:3px;background:var(--accent);vertical-align:-.15em}
.lx h3{margin:2rem 0 .6rem;font-size:1.18rem;line-height:1.4;font-weight:650;color:var(--text);scroll-margin-top:16px}
.lx h4{margin:1.6rem 0 .3rem;font-size:1.02rem;font-weight:650;color:var(--text)}
.lx p{margin:.8rem 0}
.lx a{color:var(--accent)}
.lx strong{font-weight:650}
.lx ul,.lx ol{margin:.8rem 0;padding-left:1.5rem}
.lx li{margin:.3rem 0}
.lx li::marker{color:var(--accent)}
.lx .hint{margin:.5rem 0 0;padding:.45rem .85rem;border-left:3px solid var(--accent-2);border-radius:0 6px 6px 0;background:var(--surface-2);font-size:.92rem;line-height:1.6}
.lx .src{margin:.6rem 0 0;font-size:.82rem;line-height:1.5;color:var(--muted)}
.lx blockquote{margin:1.2rem 0;padding:.6rem 1.1rem;border-left:4px solid var(--accent);border-radius:0 8px 8px 0;background:var(--accent-soft);color:var(--text)}
.lx blockquote p{margin:.3rem 0}
.lx :not(pre)>code{padding:.12em .42em;border-radius:5px;background:var(--inline-bg);color:var(--inline-fg);font-family:var(--mono);font-size:.88em;word-break:break-word}
.lx .code-card{margin:1.1rem 0;border:1px solid var(--code-border);border-radius:10px;overflow:hidden;background:var(--code-bg)}
.lx .code-bar{display:flex;align-items:center;justify-content:space-between;padding:.35rem .5rem .35rem .9rem;background:var(--code-bar);border-bottom:1px solid var(--code-border)}
.lx .code-lang{font-family:var(--mono);font-size:.76rem;color:#8f9bbd}
.lx .code-copy{padding:.15rem .65rem;border:1px solid #2b3560;border-radius:6px;background:transparent;color:#b9c3dc;font:inherit;font-size:.78rem;line-height:1.6;cursor:pointer}
.lx .code-copy:hover{background:#19213f}
.lx .code-card .highlighter-rouge,.lx .code-card .highlight,.lx .code-card pre{margin:0;border:0;border-radius:0;background:transparent;box-shadow:none}
.lx pre{margin:1.1rem 0;padding:.95rem 1.1rem;overflow-x:auto;background:var(--code-bg);color:var(--code-fg);font-family:var(--mono);font-size:.88rem;line-height:1.65;tab-size:4}
.lx pre code{padding:0;border:0;background:transparent;color:inherit;font-family:inherit;font-size:inherit;word-break:normal;white-space:pre}
.lx .table-wrap{margin:1.2rem 0;overflow-x:auto;border:1px solid var(--border);border-radius:10px}
.lx table{width:100%;margin:0;border-collapse:collapse;font-size:.92rem;line-height:1.55}
.lx .table-wrap table{border:0}
.lx th,.lx td{padding:.6rem .85rem;border-bottom:1px solid var(--border);text-align:left;vertical-align:top}
.lx th{background:var(--surface-2);font-weight:650;white-space:nowrap}
.lx tr:last-child td{border-bottom:0}
.lx tbody tr:hover{background:var(--surface-2)}
.lx .callout{margin:1.3rem 0;padding:.8rem 1.1rem;border:1px solid var(--border);border-left:4px solid var(--accent);border-radius:8px;background:var(--surface-2)}
.lx .callout.warn{border-left-color:var(--warn)}
.lx .callout.ok{border-left-color:var(--accent-2)}
.lx .callout>:first-child{margin-top:0}
.lx .callout>:last-child{margin-bottom:0}
.lx .callout p{margin:.4rem 0}
.lx .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:12px;margin:1.2rem 0}
.lx .card{padding:.8rem 1rem .9rem;border:1px solid var(--border);border-top:3px solid var(--accent);border-radius:10px;background:var(--surface-2)}
.lx .card.alt{border-top-color:var(--accent-2)}
.lx .card.warn{border-top-color:var(--warn)}
.lx .card h4{margin:0 0 .35rem;font-size:1rem}
.lx .card p{margin:.3rem 0 0;font-size:.92rem;line-height:1.6}
.lx .flow{display:flex;flex-wrap:wrap;gap:12px 28px;margin:1.1rem 0}
.lx .flow .step{position:relative;flex:1 1 120px;min-width:110px;padding:.6rem .7rem;border:1px solid var(--border);border-radius:10px;background:var(--surface-2);text-align:center}
.lx .flow .step b{display:block;font-size:.93rem;line-height:1.35;color:var(--text)}
.lx .flow .step span{display:block;margin-top:.15rem;font-size:.78rem;line-height:1.4;color:var(--muted)}
.lx .flow .step:not(:last-child)::after{content:"";position:absolute;top:50%;right:-21px;width:10px;height:10px;border-top:2px solid var(--accent-2);border-right:2px solid var(--accent-2);transform:translateY(-50%) rotate(45deg)}
.lx .chain{margin:1.2rem 0;padding:0;list-style:none}
.lx .chain li{position:relative;margin:0 0 .7rem;padding:.65rem 1rem .7rem 4rem;min-height:3rem;border:1px solid var(--border);border-radius:10px;background:var(--surface-2)}
.lx .chain li::before{content:attr(data-tag);position:absolute;left:.8rem;top:50%;transform:translateY(-50%);min-width:2.4rem;padding:.15rem .4rem;border:1px solid var(--accent);border-radius:6px;color:var(--accent);font-family:var(--mono);font-size:.78rem;font-weight:700;text-align:center}
.lx .chain li b{display:block}
.lx .diagram{margin:1.3rem 0;padding:.8rem;overflow-x:auto;border:1px solid var(--border);border-radius:10px;background:var(--surface-2)}
.lx .diagram svg{display:block;width:100%;min-width:560px;height:auto}
.lx .diagram .cap{margin:.5rem 0 0;font-size:.82rem;line-height:1.5;color:var(--muted);text-align:center}
.lx figure.ext{margin:1.3rem 0;padding:.8rem;border:1px solid var(--border);border-radius:10px;background:var(--surface-2);text-align:center}
.lx figure.ext img{display:inline-block;max-width:100%;height:auto;max-height:340px;padding:.5rem;border-radius:8px;background:#ffffff}
.lx figure.ext figcaption{margin-top:.5rem;font-size:.82rem;line-height:1.5;color:var(--muted)}
.lx svg .bx{fill:var(--surface);stroke:var(--border);stroke-width:1.3}
.lx svg .bx.hl{stroke:var(--accent);stroke-width:1.6}
.lx svg .bx.wn{stroke:var(--warn);stroke-width:1.6}
.lx svg .bx.ok{stroke:var(--accent-2);stroke-width:1.6}
.lx svg .tx{fill:var(--text);font-family:var(--sans);font-size:13px;font-weight:650}
.lx svg .sm{fill:var(--muted);font-family:var(--sans);font-size:11px;font-weight:500}
.lx svg .ln{stroke:var(--muted);stroke-width:1.2;fill:none}
.lx svg .ar{stroke:var(--accent-2);stroke-width:1.7;fill:none}
.lx svg .mk{fill:var(--accent-2)}
.lx svg .ct{fill:var(--accent);font-family:var(--sans);font-size:15px;font-weight:700}
.lx details{margin:1.2rem 0;border:1px solid var(--border);border-radius:10px;background:var(--surface-2)}
.lx summary{padding:.7rem 1rem;font-weight:650;cursor:pointer;color:var(--accent)}
.lx-progress{position:fixed;top:0;left:0;z-index:50;width:0;height:3px;background:var(--accent);transition:width .1s linear}
.lx-top{position:fixed;right:1.2rem;bottom:1.2rem;z-index:50;padding:.45rem .9rem;border:1px solid var(--border);border-radius:999px;background:var(--surface);color:var(--accent);font:inherit;font-size:.85rem;cursor:pointer;box-shadow:var(--shadow);opacity:0;pointer-events:none;transition:opacity .2s}
.lx-top.show{opacity:1;pointer-events:auto}
.lx a:focus-visible,.lx button:focus-visible,.lx summary:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
@keyframes lx-blink{50%{opacity:0}}
@media (max-width:760px){.lx .flow{flex-direction:column;gap:28px}.lx .flow .step{flex:none}.lx .flow .step:not(:last-child)::after{top:auto;bottom:-20px;right:50%;transform:translateX(50%) rotate(135deg)}.lx-hero .lx-wire{display:none}}
@media (max-width:640px){.lx{border-radius:0;font-size:1rem}.lx-toc ul{grid-template-columns:1fr}.lx-hero{padding:1rem 1rem 1.3rem}.lx-hero .lx-term{padding-right:0}.lx-toggle{position:static;margin-top:1rem}.lx h2{font-size:1.35rem}}
@media (prefers-reduced-motion:reduce){.lx-hero .lx-kicker::after{animation:none}.lx-progress{transition:none}}
@media print{.lx-progress,.lx-top,.lx-toggle,.code-copy{display:none}.lx{border:0;box-shadow:none}}
</style>

<script>
(function () {
  'use strict';
  function ready(fn) {
    if (document.readyState !== 'loading') { fn(); }
    else { document.addEventListener('DOMContentLoaded', fn); }
  }
  function each(list, fn) { Array.prototype.forEach.call(list, fn); }
  ready(function () {
    var root = document.querySelector('.lx');
    if (!root) { return; }
    var KEY = 'lx-theme';
    var saved = null;
    try { saved = window.localStorage.getItem(KEY); } catch (e) { saved = null; }
    var dark = saved ? saved === 'dark' : !!(window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches);
    var toggle = document.createElement('button');
    toggle.type = 'button';
    toggle.className = 'lx-toggle';
    function applyTheme() {
      root.setAttribute('data-theme', dark ? 'dark' : 'light');
      toggle.textContent = dark ? 'Light mode' : 'Dark mode';
    }
    toggle.addEventListener('click', function () {
      dark = !dark;
      applyTheme();
      try { window.localStorage.setItem(KEY, dark ? 'dark' : 'light'); } catch (e) { /* storage unavailable */ }
    });
    var hero = root.querySelector('.lx-hero');
    (hero || root).appendChild(toggle);
    applyTheme();
    var used = {};
    function slug(text) {
      var s = text.toLowerCase().replace(/[^a-z0-9\s-]/g, '').trim().replace(/\s+/g, '-');
      return s || 'section';
    }
    each(root.querySelectorAll('h2, h3'), function (h) {
      if (!h.id) {
        var base = slug(h.textContent);
        var id = base;
        var i = 2;
        while (used[id] || document.getElementById(id)) { id = base + '-' + i; i += 1; }
        h.id = id;
      }
      used[h.id] = true;
    });
    var tocHost = document.getElementById('lx-toc');
    var h2s = root.querySelectorAll('h2');
    if (tocHost && h2s.length) {
      tocHost.className = 'lx-toc';
      var title = document.createElement('div');
      title.className = 'toc-title';
      title.textContent = 'Contents';
      var ul = document.createElement('ul');
      each(h2s, function (h) {
        var li = document.createElement('li');
        var a = document.createElement('a');
        a.href = '#' + h.id;
        a.textContent = h.textContent;
        li.appendChild(a);
        ul.appendChild(li);
      });
      tocHost.appendChild(title);
      tocHost.appendChild(ul);
    }
    each(root.querySelectorAll('figure.ext img'), function (img) {
      function hideFigure() {
        var fig = img.closest('figure');
        if (fig) { fig.style.display = 'none'; }
      }
      if (img.complete && img.naturalWidth === 0) { hideFigure(); }
      img.addEventListener('error', hideFigure);
    });
    each(root.querySelectorAll('table'), function (t) {
      if (t.parentNode.classList.contains('table-wrap')) { return; }
      var wrap = document.createElement('div');
      wrap.className = 'table-wrap';
      t.parentNode.insertBefore(wrap, t);
      wrap.appendChild(t);
    });
    function copyText(text, done) {
      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text).then(done, function () { fallbackCopy(text, done); });
      } else {
        fallbackCopy(text, done);
      }
    }
    function fallbackCopy(text, done) {
      var ta = document.createElement('textarea');
      ta.value = text;
      ta.setAttribute('readonly', '');
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); done(); } catch (e) { /* copy not supported */ }
      document.body.removeChild(ta);
    }
    each(root.querySelectorAll('pre'), function (pre) {
      var host = pre.closest('.highlighter-rouge') || pre;
      if (host.getAttribute('data-lx') || !host.parentNode) { return; }
      host.setAttribute('data-lx', '1');
      var match = (host.className || '').match(/language-([\w-]+)/);
      var lang = match ? match[1] : 'text';
      var card = document.createElement('div');
      card.className = 'code-card';
      var bar = document.createElement('div');
      bar.className = 'code-bar';
      var label = document.createElement('span');
      label.className = 'code-lang';
      label.textContent = lang;
      var btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'code-copy';
      btn.textContent = 'Copy';
      btn.addEventListener('click', function () {
        copyText(pre.textContent, function () {
          btn.textContent = 'Copied';
          window.setTimeout(function () { btn.textContent = 'Copy'; }, 1500);
        });
      });
      bar.appendChild(label);
      bar.appendChild(btn);
      host.parentNode.insertBefore(card, host);
      card.appendChild(bar);
      card.appendChild(host);
    });
    var progress = document.createElement('div');
    progress.className = 'lx-progress';
    var topBtn = document.createElement('button');
    topBtn.type = 'button';
    topBtn.className = 'lx-top';
    topBtn.setAttribute('aria-label', 'Back to top');
    topBtn.textContent = 'Back to top';
    topBtn.addEventListener('click', function () { window.scrollTo({ top: 0, behavior: 'smooth' }); });
    root.appendChild(progress);
    root.appendChild(topBtn);
    function onScroll() {
      var de = document.documentElement;
      var y = window.pageYOffset || de.scrollTop || 0;
      var max = de.scrollHeight - de.clientHeight;
      var p = max > 0 ? y / max : 0;
      progress.style.width = (Math.min(1, Math.max(0, p)) * 100) + '%';
      if (y > 600) { topBtn.classList.add('show'); } else { topBtn.classList.remove('show'); }
    }
    window.addEventListener('scroll', onScroll, { passive: true });
    window.addEventListener('resize', onScroll);
    onScroll();
  });
})();
</script>

<div class="lx" markdown="1">

<div class="lx-hero">
<div class="lx-term"><span class="dot"></span><span class="dot"></span><span class="dot"></span><span class="lx-addr"><svg viewBox="0 0 16 16" width="12" height="12" aria-hidden="true" focusable="false"><rect x="3" y="7" width="10" height="7" rx="1.5" fill="currentColor"/><path d="M5 7V5a3 3 0 0 1 6 0v2" fill="none" stroke="currentColor" stroke-width="1.5"/></svg>https://app.example.com/login</span></div>
<p class="lx-kicker">Security Fundamentals 01</p>
<p class="lx-title">Web Foundations for Security</p>
<p class="lx-sub">Architecture, connectivity, web servers, and modern attack vectors.</p>
<div class="lx-chips"><span>Club</span><span>Web Security</span><span>Web Application</span><span>Web Server</span></div>
<svg class="lx-wire" viewBox="0 0 220 150" aria-hidden="true" focusable="false"><rect x="6" y="6" width="208" height="138" rx="10" fill="none" stroke="#8b9cf8" stroke-opacity=".45" stroke-width="1.4"/><path d="M6 32 H214" stroke="#8b9cf8" stroke-opacity=".45" stroke-width="1.4"/><circle cx="20" cy="19" r="3" fill="#8b9cf8" fill-opacity=".5"/><circle cx="32" cy="19" r="3" fill="#8b9cf8" fill-opacity=".5"/><rect x="24" y="48" width="84" height="12" rx="3" fill="#8b9cf8" fill-opacity=".25"/><rect x="24" y="68" width="120" height="8" rx="3" fill="#8b9cf8" fill-opacity=".18"/><rect x="24" y="84" width="104" height="8" rx="3" fill="#8b9cf8" fill-opacity=".18"/><rect x="24" y="106" width="64" height="22" rx="5" fill="#2dd4bf" fill-opacity=".3" stroke="#2dd4bf" stroke-opacity=".7"/><path d="M178 56 L198 64 V82 C198 96 190 104 178 110 C166 104 158 96 158 82 V64 Z" fill="none" stroke="#2dd4bf" stroke-opacity=".8" stroke-width="1.6"/></svg>
</div>

<div id="lx-toc"></div>

## Part 01: The Web Application

### What Is a Web Application?

Interactive software hosted remotely and accessed via browser.

<div class="cards">
<div class="card"><h4>Dynamic Logic</h4><p>Processes user input in real time.</p></div>
<div class="card alt"><h4>State &amp; Data</h4><p>Authenticates users and stores records.</p></div>
<div class="card warn"><h4>Zero Install</h4><p>Executes across any modern web client.</p></div>
</div>

<figure class="ext"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/Client-server-model.svg/640px-Client-server-model.svg.png" alt="Client-server model: several clients send requests to a server over a network" loading="lazy" decoding="async" referrerpolicy="no-referrer" onerror="this.closest('figure').style.display='none'"><figcaption>Figure: the client-server model. The browser is the client; the web application runs on a remote server. Image: <a href="https://commons.wikimedia.org/wiki/File:Client-server-model.svg">Wikimedia Commons</a>.</figcaption></figure>

### What a Web Application Contains

| Side | Component | Role |
|------|-----------|------|
| Frontend (Client-Side) | HTML | Page structure and semantic content. |
| Frontend (Client-Side) | CSS | Visual styling, layout, and colors. |
| Frontend (Client-Side) | JavaScript | Browser interactivity and dynamic updates. |
| Backend (Server-Side) | Application Logic | Python, Node.js, PHP, or Java code. |
| Backend (Server-Side) | Databases | MySQL, PostgreSQL, or MongoDB storage. |
| Backend (Server-Side) | APIs | Connectors bridging frontend and external services. |

<div class="diagram">
<svg viewBox="0 0 700 240" role="img" aria-label="Web application architecture: the frontend in the browser exchanges HTTP requests and responses with the backend on the server"><defs><marker id="arw1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="mk" d="M0 0 L10 5 L0 10 z"/></marker></defs><rect class="bx hl" x="20" y="14" width="230" height="212" rx="12"/><text class="tx" x="135" y="38" text-anchor="middle">Frontend (Client-Side)</text><rect class="bx" x="45" y="56" width="180" height="46" rx="8"/><text class="tx" x="135" y="75" text-anchor="middle">HTML</text><text class="sm" x="135" y="91" text-anchor="middle">page structure</text><rect class="bx" x="45" y="110" width="180" height="46" rx="8"/><text class="tx" x="135" y="129" text-anchor="middle">CSS</text><text class="sm" x="135" y="145" text-anchor="middle">styling and layout</text><rect class="bx" x="45" y="164" width="180" height="46" rx="8"/><text class="tx" x="135" y="183" text-anchor="middle">JavaScript</text><text class="sm" x="135" y="199" text-anchor="middle">interactivity</text><rect class="bx ok" x="450" y="14" width="230" height="212" rx="12"/><text class="tx" x="565" y="38" text-anchor="middle">Backend (Server-Side)</text><rect class="bx" x="475" y="56" width="180" height="46" rx="8"/><text class="tx" x="565" y="75" text-anchor="middle">Application Logic</text><text class="sm" x="565" y="91" text-anchor="middle">Python, Node.js, PHP, Java</text><rect class="bx" x="475" y="110" width="180" height="46" rx="8"/><text class="tx" x="565" y="129" text-anchor="middle">Databases</text><text class="sm" x="565" y="145" text-anchor="middle">MySQL, PostgreSQL, MongoDB</text><rect class="bx" x="475" y="164" width="180" height="46" rx="8"/><text class="tx" x="565" y="183" text-anchor="middle">APIs</text><text class="sm" x="565" y="199" text-anchor="middle">bridge to external services</text><path class="ar" d="M252 100 H446" marker-end="url(#arw1)"/><text class="sm" x="350" y="90" text-anchor="middle">HTTP request</text><path class="ar" d="M448 150 H254" marker-end="url(#arw1)"/><text class="sm" x="350" y="170" text-anchor="middle">HTTP response</text></svg>
<p class="cap">Figure: the two sides of a web application and the HTTP traffic between them.</p>
</div>

### How Users Connect

<ol class="chain">
<li data-tag="01"><b>DNS Lookup</b>Translates domain name into server IP address.</li>
<li data-tag="02"><b>TCP / TLS Handshake</b>Establishes encrypted HTTPS session tunnel.</li>
<li data-tag="03"><b>HTTP Request</b>Browser sends GET or POST action command.</li>
<li data-tag="04"><b>HTTP Response</b>Server returns rendered HTML or JSON payload.</li>
</ol>

<div class="diagram">
<svg viewBox="0 0 700 320" role="img" aria-label="Sequence of a web connection: DNS lookup, TCP and TLS handshake, HTTP request, HTTP response"><defs><marker id="arw2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="mk" d="M0 0 L10 5 L0 10 z"/></marker></defs><rect class="bx hl" x="40" y="10" width="120" height="34" rx="8"/><text class="tx" x="100" y="32" text-anchor="middle">Browser</text><rect class="bx" x="280" y="10" width="120" height="34" rx="8"/><text class="tx" x="340" y="32" text-anchor="middle">DNS server</text><rect class="bx ok" x="540" y="10" width="120" height="34" rx="8"/><text class="tx" x="600" y="32" text-anchor="middle">Web server</text><path class="ln" stroke-dasharray="4 4" d="M100 44 V312 M340 44 V312 M600 44 V312"/><text class="tx" x="220" y="80" text-anchor="middle">1  DNS lookup: example.com?</text><path class="ar" d="M102 88 H336" marker-end="url(#arw2)"/><text class="sm" x="220" y="116" text-anchor="middle">returns the server IP address</text><path class="ar" d="M338 124 H104" marker-end="url(#arw2)"/><text class="tx" x="350" y="158" text-anchor="middle">2  TCP / TLS handshake</text><path class="ar" d="M102 166 H596" marker-end="url(#arw2)"/><text class="sm" x="350" y="194" text-anchor="middle">encrypted HTTPS session established</text><path class="ar" d="M598 202 H104" marker-end="url(#arw2)"/><text class="tx" x="350" y="234" text-anchor="middle">3  HTTP request: GET or POST</text><path class="ar" d="M102 242 H596" marker-end="url(#arw2)"/><text class="tx" x="350" y="276" text-anchor="middle">4  HTTP response: HTML or JSON</text><path class="ar" d="M598 284 H104" marker-end="url(#arw2)"/></svg>
<p class="cap">Figure: the four connection steps as a sequence between the browser, DNS, and the web server.</p>
</div>

## Part 02: The Web Server

### What Is a Web Server?

Hardware and daemon software hosting files and routing traffic.

<div class="cards">
<div class="card"><h4>Core Engines</h4><p>Nginx, Apache, and Microsoft IIS.</p></div>
<div class="card alt"><h4>Network Ports</h4><p>Listens on Port 80 and Port 443.</p></div>
<div class="card warn"><h4>Traffic Gatekeeper</h4><p>Bridges internet clients to backend apps.</p></div>
</div>

### Core Web Server Responsibilities

<div class="cards">
<div class="card"><h4>Port Listening</h4><p>Monitors HTTP port 80 and HTTPS port 443.</p></div>
<div class="card"><h4>Static Delivery</h4><p>Serves images, stylesheets, and HTML from disk.</p></div>
<div class="card alt"><h4>Dynamic Routing</h4><p>Forwards logic requests to backend application code.</p></div>
<div class="card alt"><h4>TLS &amp; Auditing</h4><p>Encrypts traffic, caches assets, and logs connections.</p></div>
</div>

<div class="diagram">
<svg viewBox="0 0 700 280" role="img" aria-label="Web server role: internet clients connect on ports 80 and 443; the server delivers static files from disk and forwards dynamic requests to the backend application and its database"><defs><marker id="arw3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="mk" d="M0 0 L10 5 L0 10 z"/></marker></defs><rect class="bx" x="10" y="100" width="130" height="70" rx="10"/><text class="tx" x="75" y="132" text-anchor="middle">Internet</text><text class="tx" x="75" y="150" text-anchor="middle">clients</text><path class="ar" d="M142 135 H246" marker-end="url(#arw3)"/><text class="sm" x="194" y="126" text-anchor="middle">80 / 443</text><rect class="bx hl" x="250" y="40" width="200" height="200" rx="12"/><text class="tx" x="350" y="70" text-anchor="middle">Web server</text><text class="sm" x="350" y="88" text-anchor="middle">Nginx, Apache, Microsoft IIS</text><text class="sm" x="275" y="130">Port listening</text><text class="sm" x="275" y="152">Static delivery</text><text class="sm" x="275" y="174">Dynamic routing</text><text class="sm" x="275" y="196">TLS and auditing</text><rect class="bx" x="540" y="24" width="150" height="62" rx="10"/><text class="tx" x="615" y="50" text-anchor="middle">Static files</text><text class="sm" x="615" y="68" text-anchor="middle">images, CSS, HTML on disk</text><rect class="bx ok" x="540" y="109" width="150" height="62" rx="10"/><text class="tx" x="615" y="135" text-anchor="middle">Backend app</text><text class="sm" x="615" y="153" text-anchor="middle">application code</text><rect class="bx" x="540" y="214" width="150" height="50" rx="10"/><text class="tx" x="615" y="244" text-anchor="middle">Database</text><path class="ar" d="M452 60 H536" marker-end="url(#arw3)"/><text class="sm" x="494" y="52" text-anchor="middle">static</text><path class="ar" d="M452 140 H536" marker-end="url(#arw3)"/><text class="sm" x="494" y="132" text-anchor="middle">dynamic</text><path class="ar" d="M615 173 V210" marker-end="url(#arw3)"/></svg>
<p class="cap">Figure: the web server sits between internet clients and the backend.</p>
</div>

## Part 03: Attack Surface &amp; Threats

### Web App vs. Web Server Attacks

| Dimension | Web Application Attacks | Web Server Attacks |
|-----------|-------------------------|--------------------|
| Primary Target | Custom code, forms, APIs, databases | Server software, OS, open ports |
| Root Cause | Unvalidated user input and logic flaws | Unpatched daemons and misconfigurations |
| Attacker Goal | Steal user data or hijack accounts | Take over host or crash service |
| Classic Example | SQL Injection on login portal | Remote Code Execution on Nginx |

### Common Web Application Attacks

The examples below are simplified, for learning. Each shows how the attack works and, in one line, the usual defense.

#### SQL Injection

Malicious database queries injected via input fields.

<div class="flow">
<div class="step"><b>Crafted input</b><span>text typed into a form</span></div>
<div class="step"><b>Web app</b><span>builds the query from input</span></div>
<div class="step"><b>Database</b><span>runs the altered query</span></div>
<div class="step"><b>Result</b><span>unintended data returned</span></div>
</div>

```text
Query built by the application:
  SELECT * FROM products WHERE category = '<input>';

If the attacker types:   x' OR '1'='1
The database receives:   SELECT * FROM products WHERE category = 'x' OR '1'='1';

The condition is always true, so every row is returned.
```

**Defense hint:** use parameterized queries (prepared statements) so input is never treated as SQL.
{: .hint}

#### Cross-Site Scripting

Rogue JavaScript executed inside victim browsers.

<div class="flow">
<div class="step"><b>Attacker</b><span>plants a script in input</span></div>
<div class="step"><b>Website</b><span>returns it without escaping</span></div>
<div class="step"><b>Victim browser</b><span>runs the script</span></div>
<div class="step"><b>Impact</b><span>data or session exposed</span></div>
</div>

```text
Comment submitted:   <script>alert(1)</script>
Page prints it as-is, so the browser executes it instead of showing it as text.
```

**Defense hint:** encode output for the context where it appears, and add a Content Security Policy.
{: .hint}

#### CSRF

Forged requests exploiting active user sessions.

<div class="flow">
<div class="step"><b>Victim</b><span>is logged in to a site</span></div>
<div class="step"><b>Malicious page</b><span>triggers a hidden request</span></div>
<div class="step"><b>Browser</b><span>attaches the session cookie</span></div>
<div class="step"><b>Site</b><span>performs the action</span></div>
</div>

**Defense hint:** use anti-CSRF tokens and SameSite cookies.
{: .hint}

#### Session Hijacking

Stolen tokens used to impersonate users.

<div class="flow">
<div class="step"><b>Token stolen</b><span>session cookie or ID</span></div>
<div class="step"><b>Attacker</b><span>replays the token</span></div>
<div class="step"><b>Server</b><span>accepts it as valid</span></div>
<div class="step"><b>Result</b><span>user impersonated</span></div>
</div>

**Defense hint:** serve everything over HTTPS, set Secure and HttpOnly on session cookies, and expire sessions.
{: .hint}

#### IDOR

Modified URL identifiers exposing private records.

<div class="flow">
<div class="step"><b>Own record</b><span>id=1001</span></div>
<div class="step"><b>Edit the URL</b><span>id=1002</span></div>
<div class="step"><b>No check</b><span>ownership not verified</span></div>
<div class="step"><b>Result</b><span>private record exposed</span></div>
</div>

```text
GET /invoices?id=1001   ->  your invoice
GET /invoices?id=1002   ->  another customer's invoice, if the server does not check ownership
```

**Defense hint:** check on the server that the logged-in user is allowed to access each requested record.
{: .hint}

### Common Web Server Attacks

#### DoS / DDoS

Botnet traffic floods exhausting server bandwidth.

<div class="flow">
<div class="step"><b>Botnet</b><span>many infected hosts</span></div>
<div class="step"><b>Flood</b><span>traffic sent at one target</span></div>
<div class="step"><b>Server</b><span>bandwidth exhausted</span></div>
<div class="step"><b>Result</b><span>service unavailable</span></div>
</div>

<figure class="ext"><img src="https://commons.wikimedia.org/wiki/Special:FilePath/Stachledraht_DDos_Attack.svg?width=800" alt="DDoS diagram: an attacker controls handlers, which control many agent machines that flood a victim" loading="lazy" decoding="async" referrerpolicy="no-referrer" onerror="this.closest('figure').style.display='none'"><figcaption>Figure: a classic DDoS structure. The attacker controls many machines that all send traffic to one victim. Image: <a href="https://commons.wikimedia.org/wiki/File:Stachledraht_DDos_Attack.svg">Wikimedia Commons</a>.</figcaption></figure>

**Defense hint:** rate limiting, a CDN or DDoS protection service, and spare capacity.
{: .hint}

#### Directory Traversal

Dot-dot-slash paths reading restricted OS files.

<div class="flow">
<div class="step"><b>Request</b><span>path contains ../</span></div>
<div class="step"><b>Path escapes</b><span>leaves the web root</span></div>
<div class="step"><b>Result</b><span>restricted OS file returned</span></div>
</div>

```text
Intended:   GET /download?file=report.pdf
Abused:     GET /download?file=../../../../etc/passwd
```

**Defense hint:** resolve and validate file paths against an allowed folder, and run the server with least privilege.
{: .hint}

#### Remote Code Execution

Unpatched server bugs granting system shell access.

<div class="flow">
<div class="step"><b>Flaw</b><span>unpatched server bug</span></div>
<div class="step"><b>Crafted request</b><span>triggers the bug</span></div>
<div class="step"><b>Result</b><span>shell access to the host</span></div>
</div>

**Defense hint:** patch quickly and keep only the services you need exposed.
{: .hint}

#### Misconfiguration

Default passwords and exposed admin panels.

<div class="flow">
<div class="step"><b>Defaults</b><span>left unchanged</span></div>
<div class="step"><b>Admin panel</b><span>reachable from the internet</span></div>
<div class="step"><b>Login</b><span>with a known default password</span></div>
<div class="step"><b>Result</b><span>server controlled</span></div>
</div>

**Defense hint:** change default credentials, restrict admin panels to trusted networks, and follow a hardening baseline.
{: .hint}

## Defense in Depth

**Secure the Code. Harden the Server.**

Validate every input at the application layer and patch every service at the infrastructure layer.

<div class="diagram">
<svg viewBox="0 0 700 270" role="img" aria-label="Defense in depth: an infrastructure layer surrounds the application layer, which surrounds user data and records"><rect class="bx ok" x="10" y="10" width="680" height="252" rx="18"/><text class="tx" x="30" y="34">Infrastructure layer: patch every service</text><text class="sm" x="30" y="50">Server software, OS, open ports</text><rect class="bx hl" x="60" y="62" width="580" height="192" rx="14"/><text class="tx" x="80" y="86">Application layer: validate every input</text><text class="sm" x="80" y="102">Custom code, forms, APIs, databases</text><rect class="bx wn" x="130" y="114" width="440" height="128" rx="12"/><text class="ct" x="350" y="174" text-anchor="middle">User data and records</text></svg>
<p class="cap">Figure: layered protection. Each layer covers weaknesses the others may miss.</p>
</div>

<div class="cards">
<div class="card"><h4>Secure the Code</h4><p>Validate every input at the application layer.</p></div>
<div class="card alt"><h4>Harden the Server</h4><p>Patch every service at the infrastructure layer.</p></div>
</div>

## Image Credits

The two photographs-style stock images from the original slides are not embedded, because they are copyrighted stock images that often block hotlinking. The external images used in this page are:

* Client-server model diagram: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Client-server-model.svg)
* DDoS diagram: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Stachledraht_DDos_Attack.svg)

All other diagrams on this page are drawn inline with SVG.

</div>
