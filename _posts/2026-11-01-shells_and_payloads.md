---
title: "Shells Types & Payloads: Reverse, Bind, and Web Shells"
date: 2026-11-01
categories: [club]
tags: [club]
---


<style>
.shx{direction:ltr;text-align:left;line-height:1.95;font-size:1.02em}
.shx *{box-sizing:border-box}
.shx .sec{margin:42px 0 14px;padding:10px 18px;border-radius:12px;border-left:6px solid rgb(96,165,250);background:linear-gradient(90deg,rgba(96,165,250,.22),rgba(96,165,250,0));font-weight:800}
.shx h3.s3{margin:28px 0 10px;padding-left:14px;font-size:1.2em;font-weight:800;border-left:4px solid rgb(168,85,247)}
.shx .box{--c:148,163,184;padding:14px 20px;margin:16px 0;border-radius:12px;border:1px solid rgba(var(--c),.3);border-left:5px solid rgb(var(--c));background:rgba(var(--c),.08)}
.shx .box .ttl{font-weight:800;font-size:1.12em;margin-bottom:6px}
.shx .box p{margin:6px 0}
.shx p{margin:8px 0}
.shx ul{margin:6px 0;padding-left:22px;padding-right:0}
.shx li{margin:4px 0}
.shx .blue{--c:96,165,250}
.shx .green{--c:34,197,94}
.shx .red{--c:239,68,68}
.shx .amber{--c:245,158,11}
.shx .purple{--c:168,85,247}
.shx .gray{--c:148,163,184}
.shx .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.shx .grid .box{margin:0}
.shx .cols{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px;margin:16px 0}
.shx .cl{padding:12px;border-radius:12px;border:1px dashed rgba(148,163,184,.5);background:rgba(148,163,184,.05)}
.shx .cl .ct{text-align:center;font-weight:800;margin-bottom:8px}
.shx .t{unicode-bidi:isolate;display:inline-block;padding:0 8px;margin:0 2px;border-radius:6px;font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:rgba(148,163,184,.18);border:1px solid rgba(148,163,184,.28)}
.shx .line{text-align:left;padding:10px 16px;margin:8px 0;border-radius:10px;border:1px solid rgba(var(--c),.4);border-left:5px solid rgb(var(--c));background:rgba(var(--c),.08);font-family:ui-monospace,Consolas,monospace;font-weight:700;overflow-x:auto}
.shx .dg{--c:96,165,250;display:flex;flex-wrap:wrap;align-items:center;justify-content:center;margin:18px 0;padding:18px 14px;border-radius:12px;border:1px dashed rgba(148,163,184,.5);background:rgba(148,163,184,.05);overflow-x:auto}
.shx .nd{flex:0 0 auto;min-width:110px;padding:10px 16px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.shx .nd small{display:block;font-weight:400;font-size:.78em;opacity:.85}
.shx .wl{display:flex;flex-direction:column;align-items:center;flex:1 1 150px;min-width:150px;margin:0 10px;font-size:.8em;text-align:center}
.shx .wire{position:relative;flex:1 1 60px;min-width:60px;height:2px;margin:0 8px;background:rgb(var(--c))}
.shx .wl .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
.shx .wire.r::after{content:"";position:absolute;right:-2px;top:-5px;border-left:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.shx .wire.l::before{content:"";position:absolute;left:-2px;top:-5px;border-right:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.shx .fl{display:flex;flex-direction:column;align-items:center;margin:14px 0}
.shx .fb{min-width:230px;padding:9px 18px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.shx .fb small{display:block;font-weight:400;font-size:.8em;opacity:.85}
.shx .fa{opacity:.75;line-height:1.3;font-size:1.15em}
.shx .tbl{overflow-x:auto;margin:16px 0}
.shx table.dt{width:100%;min-width:460px;border-collapse:collapse}
.shx table.dt th,.shx table.dt td{padding:10px 14px;border:1px solid rgba(148,163,184,.3);text-align:left}
.shx table.dt th{background:rgba(96,165,250,.2)}
.shx table.dt tr{background:rgba(148,163,184,.08)}
.shx table.dt td:first-child{background:rgba(148,163,184,.2);font-weight:800}
.shx table.dt td.mono{font-family:ui-monospace,Consolas,monospace;font-weight:700}
.shx .tabsWrap{margin:18px 0}
.shx .tabs{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-bottom:4px}
.shx .tabBtn{cursor:pointer;padding:8px 18px;border-radius:999px;font-weight:700;border:1px solid rgba(148,163,184,.5);background:rgba(148,163,184,.08);color:inherit;font-size:.95em}
.shx .tabBtn.active{border-color:rgb(96,165,250);background:rgba(96,165,250,.22)}
.shx .cmd{margin:18px 0}
.shx .cmdLine{text-align:left;padding:14px 16px;border-radius:10px;background:rgba(148,163,184,.1);border:1px solid rgba(148,163,184,.35);font-family:ui-monospace,Consolas,monospace;font-size:.95em;overflow-x:auto}
.shx .flag{cursor:pointer;padding:2px 6px;border-radius:6px;border:1px solid transparent}
.shx .flag:hover,.shx .flag.active{border-color:rgb(96,165,250);background:rgba(96,165,250,.22)}
.shx .cmdMeaning{margin-top:10px;padding:12px 16px;border-radius:10px;border-left:5px solid rgb(96,165,250);background:rgba(96,165,250,.1)}
.shx .cmdHint{text-align:center;font-size:.85em;opacity:.7;margin-top:6px}
.shx .chk{display:flex;align-items:center;gap:10px;margin:6px 0;font-weight:700}
.shx .chk .dot{flex:0 0 20px;height:20px;border-radius:50%;background:rgb(34,197,94);color:#fff;display:flex;align-items:center;justify-content:center;font-size:.8em}
.shx details{margin:10px 0;padding:10px 16px;border-radius:10px;border:1px solid rgba(148,163,184,.3);background:rgba(148,163,184,.06)}
.shx summary{cursor:pointer;font-weight:700}
.shx details p,.shx details ul{margin:8px 0 2px}
.shx .warn{--c:239,68,68}
</style>
<div class="shx" dir="ltr">
<div class="box amber">
<div class="ttl">Session Goal</div>
<p>Understand how a connection is established between the <span class="t">Attacker</span> and the <span class="t">Target</span>, and tell apart <span class="t">Reverse Shell</span>, <span class="t">Bind Shell</span>, and <span class="t">Web Shell</span>. Then get familiar with <span class="t">Payloads</span>, the <span class="t">MSFVenom</span> tool, and the difference between <span class="t">Staged</span> and <span class="t">Stageless</span>.</p>
</div>
<div class="box red warn">
<div class="ttl">Lab Scope</div>
<p><span class="t">HTB</span> only, and only inside authorized <span class="t">Machines / Academy</span> labs. Do not run any of these commands against a machine outside the lab.</p>
</div>
<h2 class="sec">A Note on Free HTB Labs</h2>
<div class="box gray">
<p><span class="t">HTB</span> does offer free content, but there is no guarantee that six separate free <span class="t">Targets</span> will exactly map to: two Reverse labs + two Bind labs + two Web Shell labs. <span class="t">Machines</span> are designed to teach complete exploitation paths, not to each be dedicated to a single <span class="t">Shell</span> type.</p>
<p>The closest resource to this session's topic is <span class="t">HTB Academy – Shells &amp; Payloads</span>, which is rated <span class="t">Medium</span>; so check your account's access status before the session.</p>
</div>
<div class="box blue">
<div class="ttl">Resources</div>
<ul>
<li><a href="https://academy.hackthebox.com/course/preview/shells--payloads">HTB Academy – Shells &amp; Payloads</a></li>
<li><a href="https://www.hackthebox.com/starting-point">HTB Starting Point</a></li>
<li><a href="https://help.hackthebox.com/en/articles/7257535-htb-labs-subscriptions">HTB Labs subscription / Free plan</a></li>
<li><a href="https://academy.hackthebox.com/faq">HTB Academy FAQ – Free Tier 0 modules</a></li>
</ul>
</div>
<h2 class="sec">1. Learning Outcomes</h2>
<div class="box green">
<p>By the end of this session, the student will be able to:</p>
<div class="chk"><span class="dot">1</span><span>Explain the difference between <span class="t">Shell</span>, <span class="t">Payload</span>, and <span class="t">Listener</span>.</span></div>
<div class="chk"><span class="dot">2</span><span>Identify who initiates the connection in a <span class="t">Reverse</span> vs. a <span class="t">Bind Shell</span>.</span></div>
<div class="chk"><span class="dot">3</span><span>Explain why a <span class="t">Web Shell</span> is different from a <span class="t">TCP interactive shell</span>.</span></div>
<div class="chk"><span class="dot">4</span><span>Read an <span class="t">MSFVenom</span> command and understand its main options.</span></div>
<div class="chk"><span class="dot">5</span><span>Tell <span class="t">Staged</span> apart from <span class="t">Stageless</span> from the payload's name and behavior.</span></div>
<div class="chk"><span class="dot">6</span><span>Explain the meaning of <span class="t">Interactive Shell</span> and <span class="t">TTY</span>, and when <span class="t">Stabilization</span> is needed.</span></div>
</div>
<h2 class="sec">2. Core Concepts</h2>
<div class="grid">
<div class="box blue">
<div class="ttl"><span class="t">Shell</span></div>
<p>A program that provides an <span class="t">Interface</span> for executing operating system commands, such as <span class="t">Bash</span>, <span class="t">PowerShell</span>, or <span class="t">CMD</span>.</p>
<p>"Got a shell" means we have a way to execute commands — it does <b>not</b> necessarily mean we have <span class="t">Administrator</span> or <span class="t">Root</span> privileges.</p>
</div>
<div class="box purple">
<div class="ttl"><span class="t">Payload</span></div>
<p>The part that executes the intended function. In a security context, it can be code that runs after a vulnerability is exploited, such as opening a <span class="t">Shell</span> session or executing a command.</p>
</div>
<div class="box amber">
<div class="ttl"><span class="t">Listener</span></div>
<p>A program or service that waits for an incoming connection on a specific <span class="t">IP</span> address and port. A common teaching example is <span class="t">Netcat</span>.</p>
</div>
</div>
<div class="box gray">
<div class="ttl"><span class="t">Interactive</span> vs. <span class="t">Non-interactive Shell</span></div>
<ul>
<li><b>Non-interactive:</b> executes one or more specific commands and returns the result, without a full interactive session.</li>
<li><b>Interactive:</b> you can type successive commands and receive each result within a single session.</li>
<li><b>TTY:</b> a <span class="t">Terminal interface</span> that provides better interactive behavior, needed by some programs that expect a real <span class="t">Terminal</span>.</li>
</ul>
<p>Don't confuse getting a <span class="t">Shell</span> with getting a full <span class="t">TTY</span>.</p>
</div>
<h2 class="sec">3. Shell Types</h2>
<div class="tabsWrap" id="shellTabs">
<div class="tabs">
<button type="button" class="tabBtn active" data-tab="reverse">Reverse Shell</button>
<button type="button" class="tabBtn" data-tab="bind">Bind Shell</button>
<button type="button" class="tabBtn" data-tab="web">Web Shell</button>
</div>
<div class="tabPanel" data-panel="reverse">
<h3 class="s3"><span class="t">3.1 Reverse Shell</span></h3>
<div class="box blue">
<p><b>The idea:</b> the target machine is the one that initiates the connection toward the <span class="t">Listener</span> machine.</p>
</div>
<div class="dg blue"><div class="nd">Target</div><div class="wl"><span>outbound connection</span><div class="wire r"></div></div><div class="nd">Attacker<small>Listener</small></div></div>
<div class="box purple">
<div class="ttl">Conceptual steps</div>
<ul>
<li>The <span class="t">Attacker</span> starts a <span class="t">Listener</span>.</li>
<li>The <span class="t">Payload</span> is run on the <span class="t">Target</span> inside the lab.</li>
<li>The <span class="t">Target</span> initiates a connection to the <span class="t">Listener</span>'s <span class="t">IP</span> and port.</li>
<li>Once the connection succeeds, a <span class="t">Shell</span> session appears on the <span class="t">Attacker</span>'s side.</li>
</ul>
</div>
<div class="box amber">
<p><b>When do we see it?</b> When outbound connections from the <span class="t">Target</span> are allowed, while inbound connections to it are harder due to a <span class="t">Firewall</span> or <span class="t">NAT</span>.</p>
</div>
<div class="box red">
<p><b>A point worth discussing:</b> Does "Reverse Shell" mean the connection is safe or encrypted? No. The direction of the connection alone says nothing about encryption.</p>
</div>
</div>
<div class="tabPanel" data-panel="bind" hidden>
<h3 class="s3"><span class="t">3.2 Bind Shell</span></h3>
<div class="box blue">
<p><b>The idea:</b> the target machine opens a <span class="t">Port</span> and waits for a connection, and the <span class="t">Attacker</span> connects to it.</p>
</div>
<div class="dg green"><div class="nd">Attacker</div><div class="wl"><span>connection</span><div class="wire r"></div></div><div class="nd">Target<small>Listening Port</small></div></div>
<div class="box purple">
<div class="ttl">Conceptual steps</div>
<ul>
<li>A service / <span class="t">Listener</span> is started on the <span class="t">Target</span> inside the lab.</li>
<li>The <span class="t">Target</span> waits for a connection on a specific <span class="t">Port</span>.</li>
<li>The <span class="t">Attacker</span> connects to the <span class="t">Target</span>'s address and <span class="t">Port</span>.</li>
<li>Once the connection succeeds, the attacker gets a <span class="t">Shell</span> interface.</li>
</ul>
</div>
<div class="box amber">
<p><b>When do we see it?</b> When reaching a port on the <span class="t">Target</span> is possible, and no <span class="t">Firewall</span> or <span class="t">NAT</span> rule blocks it.</p>
</div>
</div>
<div class="tabPanel" data-panel="web" hidden>
<h3 class="s3"><span class="t">3.3 Web Shell</span></h3>
<div class="box blue">
<p><b>The idea:</b> a <span class="t">Script</span> sitting on a <span class="t">Web Server</span>, called through an <span class="t">HTTP Request</span> to execute a function on the server.</p>
</div>
<div class="fl purple"><div class="fb">Attacker Browser / Client</div><div class="fa">&#8595;</div><div class="fb">HTTP Request</div><div class="fa">&#8595;</div><div class="fb">Web Server</div><div class="fa">&#8595;</div><div class="fb">Web Shell Script</div><div class="fa">&#8595;</div><div class="fb">Command Execution</div><div class="fa">&#8595;</div><div class="fb">HTTP Response</div></div>
<div class="box purple">
<p>Example languages / environments: <span class="t">PHP</span>, <span class="t">ASP.NET</span>, and <span class="t">JSP</span>.</p>
</div>
<div class="box red">
<p><b>Important:</b> a <span class="t">Web Shell</span> is not necessarily a continuous interactive <span class="t">TCP connection</span>. Usually each <span class="t">Request</span> triggers one execution, and the result comes back in the <span class="t">HTTP Response</span>. A Web Shell may also be used as a starting point to get another type of access, depending on the lab environment.</p>
</div>
</div>
</div>
<h2 class="sec">4. Comparing the Three Types</h2>
<div class="tbl"><table class="dt">
<thead><tr><th>Feature</th><th>Reverse Shell</th><th>Bind Shell</th><th>Web Shell</th></tr></thead>
<tbody>
<tr><td>Who starts the connection?</td><td>Target</td><td>Attacker</td><td>HTTP Client</td></tr>
<tr><td>Where does it listen?</td><td>Attacker</td><td>Target</td><td>Web Server</td></tr>
<tr><td>Usual protocol</td><td>TCP</td><td>TCP</td><td>HTTP/HTTPS</td></tr>
<tr><td>Needs an open port?</td><td>Listener on Attacker</td><td>Port on Target</td><td>Web Service</td></tr>
<tr><td>Interactive session?</td><td>Usually yes</td><td>Usually yes</td><td>Usually no</td></tr>
<tr><td>Depends on a Web Server</td><td>No</td><td>No</td><td>Yes</td></tr>
</tbody>
</table></div>
<details><summary>Quick Check — ask the students</summary>
<ul>
<li>In a <span class="t">Reverse Shell</span>, who does the <span class="t">Listen</span>ing?</li>
<li>In a <span class="t">Bind Shell</span>, who opens the <span class="t">Port</span> and waits?</li>
<li>Does a <span class="t">Web Shell</span> need to open a <span class="t">TCP Listener</span>?</li>
<li>Does having a <span class="t">Shell</span> mean you have <span class="t">Root</span> or <span class="t">Administrator</span>?</li>
</ul>
</details>
<h2 class="sec">5. Manual Payloads vs. Automated Payload Generation</h2>
<div class="grid">
<div class="box blue">
<div class="ttl">5.1 <span class="t">Manual</span></div>
<p>We write or set up the connection method ourselves, using tools or capabilities already on the system, such as: <span class="t">Netcat</span>, <span class="t">Bash</span>, <span class="t">Python</span>, <span class="t">PowerShell</span>, <span class="t">PHP</span>.</p>
<p><b>Teaching point:</b> we understand the connection's building blocks instead of relying on a tool that generates everything for us.</p>
</div>
<div class="box green">
<div class="ttl">5.2 Automated — <span class="t">MSFVenom</span></div>
<p><span class="t">MSFVenom</span> is a tool within the <span class="t">Metasploit Framework</span> used to generate <span class="t">Payloads</span> in different formats.</p>
<div class="line">msfvenom --help
msfvenom -l payloads</div>
</div>
</div>
<div class="cmd" id="msfCmd">
<div class="ttl">General command syntax</div>
<div class="cmdLine">msfvenom <span class="flag blue active" data-flag="p">-p &lt;PAYLOAD&gt;</span> <span class="flag green" data-flag="lhost">LHOST=&lt;LAB_IP&gt;</span> <span class="flag amber" data-flag="lport">LPORT=&lt;LAB_PORT&gt;</span> <span class="flag purple" data-flag="f">-f &lt;FORMAT&gt;</span> <span class="flag red" data-flag="o">-o &lt;OUTPUT_FILE&gt;</span></div>
<div class="cmdHint">Click or hover any part of the command to see what it means</div>
<div class="cmdMeaning" data-flag="p"><b>-p</b>: specifies the desired payload.</div>
<div class="cmdMeaning" data-flag="lhost" hidden><b>LHOST</b>: the listener address that the payload will connect back to.</div>
<div class="cmdMeaning" data-flag="lport" hidden><b>LPORT</b>: the connection's listener port.</div>
<div class="cmdMeaning" data-flag="f" hidden><b>-f</b>: the output file's format.</div>
<div class="cmdMeaning" data-flag="o" hidden><b>-o</b>: the output file's name and path.</div>
</div>
<div class="box amber">
<div class="ttl">Notes for the explanation</div>
<ul>
<li>Pick the right <span class="t">Architecture</span> for the target, such as <span class="t">x86</span> or <span class="t">x64</span>.</li>
<li>Pick the right <span class="t">Platform</span>, such as <span class="t">Linux</span> or <span class="t">Windows</span>.</li>
<li>The file format (<span class="t">-f</span>) must suit the payload and the environment.</li>
<li><span class="t">LHOST</span> isn't necessarily a <span class="t">Public IP</span>; inside HTB, use the <span class="t">VPN</span> interface address that connects you to the lab.</li>
<li>Never use a payload against a machine outside the lab's scope or without authorization.</li>
</ul>
</div>
<h2 class="sec">6. Staged vs. Stageless Payloads</h2>
<div class="cols">
<div class="cl"><div class="ct">6.1 Staged</div><div class="fl purple"><div class="fb">Initial small stage</div><div class="fa">&#8595;</div><div class="fb">Establish / prepare session</div><div class="fa">&#8595;</div><div class="fb">Receive larger stage</div><div class="fa">&#8595;</div><div class="fb">Session functionality</div></div></div>
<div class="cl"><div class="ct">6.2 Stageless</div><div class="fl green"><div class="fb">Single complete payload</div><div class="fa">&#8595;</div><div class="fb">Establish session</div><div class="fa">&nbsp;</div><div class="fb">&nbsp;</div><div class="fa">&#8595;</div><div class="fb">Session functionality</div></div></div>
</div>
<div class="tbl"><table class="dt">
<thead><tr><th>Staged</th><th>Stageless</th></tr></thead>
<tbody>
<tr><td>Made of more than one stage</td><td>A single, complete payload</td></tr>
<tr><td>Starts with a smaller initial part</td><td>Contains the required functionality from the start</td></tr>
<tr><td>Needs to transfer/load an extra stage</td><td>Doesn't need an extra, separate stage</td></tr>
<tr><td>Can be affected by a failed stage transfer</td><td>Doesn't depend on loading a second stage</td></tr>
</tbody>
</table></div>
<div class="box amber">
<p><b>Important note:</b> don't assume <span class="t">Stageless</span> is always better, or that <span class="t">Staged</span> is always smaller in every situation. The choice depends on the environment, constraints, and the goal.</p>
</div>
<h2 class="sec">7. Metasploit Handler — The Concept</h2>
<div class="box blue">
<p>When using a <span class="t">Payload</span> from <span class="t">Metasploit</span>, there must be a matching <span class="t">Listener</span> to receive the session.</p>
</div>
<div class="dg purple"><div class="nd">Payload<small>Platform / Arch<br>LHOST / LPORT</small></div><div class="wl"><span>must match</span><div class="wire r"></div><div class="wire l" style="margin-top:8px"></div></div><div class="nd">Handler<small>exploit/multi/handler</small></div></div>
<div class="box purple">
<div class="chk"><span class="dot"></span><span>The same payload type used during generation must match the handler's settings.</span></div>
<div class="chk"><span class="dot"></span><span>Connection settings must match exactly, especially the address and the <span class="t">Port</span>.</span></div>
<div class="chk"><span class="dot"></span><span>A network path between both sides must be available.</span></div>
</div>
<div class="box gray">
<p>A failed connection doesn't always mean the payload itself is wrong; check the <span class="t">IP</span>, the <span class="t">Port</span>, the <span class="t">VPN</span>, the <span class="t">Firewall</span>, and the <span class="t">Architecture</span>.</p>
<p>In the session, explain what <span class="t">exploit/multi/handler</span> does conceptually, and only run it against a dedicated, authorized <span class="t">Target</span> in the lab.</p>
</div>
<h2 class="sec">8. Shell Stabilization &amp; TTY</h2>
<div class="box blue">
<p>After getting a <span class="t">Shell</span>, you may notice that some interactions don't work normally, such as programs that need a real <span class="t">Terminal</span> or full control of the session.</p>
</div>
<div class="box purple">
<ul>
<li>The difference between a plain <span class="t">Shell</span> and a full <span class="t">TTY</span>.</li>
<li>Why some programs need a <span class="t">Terminal</span>.</li>
<li>Why the experience differs between <span class="t">Bash</span>, <span class="t">CMD</span>, and <span class="t">PowerShell</span>.</li>
<li><span class="t">Stabilization</span> methods depend on the operating system and the tools available.</li>
</ul>
</div>
<div class="box red">
<p>Don't confuse this part with payload generation; it's a step that comes after you already have access.</p>
</div>
<h2 class="sec">9. Suggested Practical Exercises</h2>
<div class="box gray">
<p>The following exercises are a teaching breakdown of the <span class="t">HTB Academy – Shells &amp; Payloads</span> topics. Check the access/Cube indicator on your account before the session; don't assume the whole module is free just because a preview exists.</p>
</div>
<details><summary>Lab 1 — Bind Shell: Understand the Listening Side</summary>
<p><b>Goal:</b> the student identifies which side waits for the connection in a Bind Shell.</p>
<p><b>Task:</b> open the Bind Shells section, identify which machine hosts the listening port, explain the connection direction on the diagram, name two reasons that could block access to the port.</p>
</details>
<details><summary>Lab 2 — Bind Shell: Troubleshooting</summary>
<p><b>Goal:</b> understand why a connection can fail.</p>
<p><b>Task:</b> review the connection settings shown, verify the target's address and port, check whether the service is actually listening and whether the network path is reachable, explain the difference between a closed port and a port blocked by a firewall.</p>
</details>
<details><summary>Lab 3 — Reverse Shell: Understand the Callback</summary>
<p><b>Goal:</b> understand the Target's connection to the Attacker.</p>
<p><b>Task:</b> identify the listener's address and port, draw the connection direction from Target to Attacker, explain why knowing the correct VPN interface address matters in HTB.</p>
</details>
<details><summary>Lab 4 — Reverse Shell: Payload and Session</summary>
<p><b>Goal:</b> connect the dots between the Payload, the Listener, and the session.</p>
<p><b>Task:</b> identify the Platform and Architecture and the required connection settings, explain how we know a session succeeded, and the difference between a plain shell and an interactive shell.</p>
</details>
<details><summary>Lab 5 — Web Shell: HTTP Request and Response</summary>
<p><b>Goal:</b> understand a Web Shell as part of a web application.</p>
<p><b>Task:</b> identify the Web Server's role and the script's role, trace Request, then Execution, then Response, explain why a persistent TCP Listener isn't required for every use.</p>
</details>
<details><summary>Lab 6 — Web Shell: Identify the Web Shell Type</summary>
<p><b>Goal:</b> recognize how Web Shells differ by server environment.</p>
<p><b>Task:</b> review PHP and ASP.NET/Antak examples, identify each example's language/environment, explain why a PHP script can't run directly on a server that doesn't support PHP, discuss the risks of uploading executable files and how to mitigate them.</p>
</details>
<h2 class="sec">10. Suggested Live Session Timing</h2>
<div class="tbl"><table class="dt">
<thead><tr><th>Time</th><th>Topic</th></tr></thead>
<tbody>
<tr><td>0–5 min</td><td>Introduction: Shell, Payload, Listener</td></tr>
<tr><td>5–15 min</td><td>Reverse Shell</td></tr>
<tr><td>15–25 min</td><td>Bind Shell</td></tr>
<tr><td>25–35 min</td><td>Web Shell</td></tr>
<tr><td>35–45 min</td><td>MSFVenom + Staged/Stageless</td></tr>
<tr><td>45–55 min</td><td>Six exercise walkthrough / selected live tasks</td></tr>
<tr><td>55–60 min</td><td>Recap + Questions</td></tr>
</tbody>
</table></div>
<div class="box gray">
<p><b>If the session is only one hour:</b> don't try to finish all six exercises in detail. Show one practical example of each type, and leave the rest as guided practice or homework.</p>
</div>
<h2 class="sec">11. Common Mistakes to Avoid</h2>
<div class="box red">
<ul>
<li>Mixing up Reverse and Bind because of where Netcat is run.</li>
<li>Using the wrong IP instead of the HTB VPN interface address.</li>
<li>Picking a payload that doesn't match the OS or Architecture.</li>
<li>Forgetting that the Listener must be ready and compatible beforehand.</li>
<li>Assuming a Web Shell is the same as a Reverse Shell.</li>
<li>Assuming any shell grants Root/Administrator privileges.</li>
<li>Mixing up Staged and Stageless.</li>
<li>Confusing getting a Shell with getting a fully interactive TTY.</li>
</ul>
</div>
<h2 class="sec">12. Detection &amp; Prevention</h2>
<div class="tbl"><table class="dt">
<thead><tr><th>Technique</th><th>Defensive Control</th></tr></thead>
<tbody>
<tr><td>Reverse Shell</td><td>Monitor unusual outbound connections, and apply Egress Filtering</td></tr>
<tr><td>Bind Shell</td><td>Monitor listening ports and restrict inbound traffic</td></tr>
<tr><td>Web Shell</td><td>File Integrity Monitoring, review uploads, and monitor web server behavior</td></tr>
<tr><td>Suspicious Payload</td><td>EDR/Antivirus, Application Control, and monitor process behavior</td></tr>
<tr><td>Abuse of Web Server</td><td>Least privilege for the web service account, and keep applications updated</td></tr>
</tbody>
</table></div>
<details><summary>Final Quiz</summary>
<ul>
<li>Who initiates the connection in a Reverse Shell?</li>
<li>Who waits for the connection in a Bind Shell?</li>
<li>Does a Web Shell need a persistent Listener?</li>
<li>State the core difference between Staged and Stageless.</li>
<li>What is LHOST for?</li>
<li>Why must you pick the right Architecture?</li>
<li>What's the difference between an Interactive Shell and a TTY?</li>
<li>Name two defensive controls to detect or prevent a Web Shell.</li>
</ul>
</details>
<h2 class="sec">References</h2>
<div class="box blue">
<ul>
<li><a href="https://academy.hackthebox.com/course/preview/shells--payloads">HTB Academy – Shells &amp; Payloads</a></li>
<li><a href="https://www.hackthebox.com/starting-point">HTB Starting Point</a></li>
<li><a href="https://help.hackthebox.com/en/articles/7257535-htb-labs-subscriptions">HTB Labs Subscriptions</a></li>
<li><a href="https://academy.hackthebox.com/faq">HTB Academy FAQ</a></li>
<li><a href="https://www.hackthebox.com/files/cheatsheet-getting-started.pdf">HTB Getting Started Cheat Sheet – Shells</a></li>
</ul>
</div>
</div>
<script>
(function(){
  var tabsWrap = document.getElementById('shellTabs');
  if (tabsWrap) {
    var buttons = tabsWrap.querySelectorAll('.tabBtn');
    var panels = tabsWrap.querySelectorAll('.tabPanel');
    buttons.forEach(function(btn){
      btn.addEventListener('click', function(){
        var target = btn.getAttribute('data-tab');
        buttons.forEach(function(b){ b.classList.remove('active'); });
        btn.classList.add('active');
        panels.forEach(function(p){
          if (p.getAttribute('data-panel') === target) {
            p.removeAttribute('hidden');
          } else {
            p.setAttribute('hidden', '');
          }
        });
      });
    });
  }
  var cmdBox = document.getElementById('msfCmd');
  if (cmdBox) {
    var flags = cmdBox.querySelectorAll('.flag');
    var meanings = cmdBox.querySelectorAll('.cmdMeaning');
    var showFlag = function(name){
      flags.forEach(function(f){
        if (f.getAttribute('data-flag') === name) { f.classList.add('active'); } else { f.classList.remove('active'); }
      });
      meanings.forEach(function(m){
        if (m.getAttribute('data-flag') === name) { m.removeAttribute('hidden'); } else { m.setAttribute('hidden', ''); }
      });
    };
    flags.forEach(function(f){
      f.addEventListener('click', function(){ showFlag(f.getAttribute('data-flag')); });
      f.addEventListener('mouseenter', function(){ showFlag(f.getAttribute('data-flag')); });
    });
  }
})();
</script>
