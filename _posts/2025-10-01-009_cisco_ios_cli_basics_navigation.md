---
title: "009-CCNA: Cisco IOS CLI Basics & Navigation"
date: 2025-10-01
categories: [CCNA]
tags: [CCNA]
---
	
<div class="ccna">

<div class="box blue">
  <div class="title">Session 009 Overview</div>
  <p>في السيشن ده هنبدأ الجزء العملي الحقيقي في CCNA: إزاي توصل للسويتش (Console, Telnet, SSH)، تتنقل بين Modes الـ IOS CLI، وتفهم أنواع الذاكرة (RAM, NVRAM, Flash, ROM) وازاي تتحكم في الكونفيجريشن.</p>
</div>

<h2>1. Access Methods: Console, Telnet, SSH</h2>
<ul>
  <li><strong>Console Port:</strong> وصول مباشر (Out-of-Band) بكابل Console؛ يشتغل حتى لو السويتش ملهوش IP أو الشبكة واقعة.</li>
  <li><strong>Telnet:</strong> وصول عن بُعد (In-Band) عبر الشبكة، لكنه <strong>غير مشفر</strong> (Plain-text) ومرفوض في الإنتاج.</li>
  <li><strong>SSH:</strong> وصول عن بُعد <strong>مشفر</strong> (Encrypted) وده المعيار الآمن لإدارة أجهزة Cisco.</li>
</ul>

<div class="diagram">
  <div class="node">Admin PC</div>
  <div class="arrow">── Console (RJ-45/USB) ──▶</div>
  <div class="node">Switch</div>
</div>

<h2>2. IOS CLI Modes & Navigation</h2>
<table class="tbl">
  <thead>
    <tr><th>Mode</th><th>Prompt</th><th>Purpose</th><th>Enter / Exit</th></tr>
  </thead>
  <tbody>
    <tr><td>User EXEC</td><td><code>Switch&gt;</code></td><td>عرض معلومات محدودة جداً</td><td>الوضع الافتراضي / <code>exit</code></td></tr>
    <tr><td>Privileged EXEC</td><td><code>Switch#</code></td><td>عرض كل الحالة، <code>show</code>، <code>debug</code>، حفظ الكونفيج</td><td><code>enable</code> / <code>disable</code></td></tr>
    <tr><td>Global Config</td><td><code>Switch(config)#</code></td><td>تعديل إعدادات الجهاز العامة</td><td><code>configure terminal</code> / <code>end</code></td></tr>
    <tr><td>Interface / Line Config</td><td><code>Switch(config-if)#</code></td><td>تعديل بورت أو خط اتصال معين</td><td><code>interface gig0/1</code> / <code>exit</code></td></tr>
  </tbody>
</table>

<pre><code>Switch&gt; enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# interface range gig0/1 - 24
SW1(config-if-range)# description Access-Ports
SW1(config-if-range)# end
SW1# show running-config
SW1# copy running-config startup-config
</code></pre>

<h2>3. Switch Memory Types</h2>
<div class="grid-2">
  <div class="box">
    <div class="title">RAM (Volatile)</div>
    <p>يحمل <strong>Running-Config</strong>، الـ MAC Address Table، وBuffers. يتفرغ لو الجهاز فصل كهرباء.</p>
  </div>
  <div class="box">
    <div class="title">NVRAM (Non-Volatile)</div>
    <p>يحفظ <strong>Startup-Config</strong> بعد عمل <code>write memory</code> أو <code>copy running-config startup-config</code>.</p>
  </div>
  <div class="box">
    <div class="title">Flash</div>
    <p>يخزن صورة نظام التشغيل <strong>IOS Image (.bin)</strong> وملفات إضافية مثل HTML/VLAN database.</p>
  </div>
  <div class="box">
    <div class="title">ROM</div>
    <p>يحمل <strong>Bootstrap</strong>، و<strong>POST</strong>، و<strong>Mini-IOS (ROMmon)</strong> للطوارئ واسترجاع النظام.</p>
  </div>
</div>

<div class="box green">
  <div class="title">Key Takeaways</div>
  <ul>
    <li>استخدم <code>?</code> و <code>Tab</code> واختصارات الأوامر لتسريع الشغل، و<code>do</code> لتنفيذ أوامر <code>show</code> من داخل Config Mode.</li>
    <li>أي تعديل في <code>running-config</code> مش هيفضل بعد الـ reload إلا لو اتسجل في <code>startup-config</code>.</li>
  </ul>
</div>

</div>
