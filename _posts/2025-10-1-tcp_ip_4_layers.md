---
title: "CCNA: TCP/IP Model (4 Layers)"
date: 2025-10-1
categories: [Networking, CCNA]
tags: [CCNA]
---

<style>
.ccna{direction:rtl;text-align:right;line-height:1.95;font-size:1.02em}
.ccna *{box-sizing:border-box}
.ccna .sec{margin:42px 0 14px;padding:10px 18px;border-radius:12px;border-right:6px solid rgb(96,165,250);background:linear-gradient(270deg,rgba(96,165,250,.22),rgba(96,165,250,0));font-weight:800}
.ccna h3.s3{margin:28px 0 10px;padding-right:14px;font-size:1.2em;font-weight:800;border-right:4px solid rgb(168,85,247)}
.ccna .box{--c:148,163,184;padding:14px 20px;margin:16px 0;border-radius:12px;border:1px solid rgba(var(--c),.3);border-right:5px solid rgb(var(--c));background:rgba(var(--c),.08)}
.ccna .dg{--c:96,165,250;direction:ltr;display:flex;align-items:center;justify-content:center;margin:18px 0;padding:18px 14px;border-radius:12px;border:1px dashed rgba(148,163,184,.5);background:rgba(148,163,184,.05);overflow-x:auto}
.ccna .blue{--c:96,165,250}
.ccna .green{--c:34,197,94}
.ccna .red{--c:239,68,68}
.ccna .amber{--c:245,158,11}
.ccna .purple{--c:168,85,247}
.ccna .gray{--c:148,163,184}
.ccna .l4{--c:168,85,247}
.ccna .l3{--c:245,158,11}
.ccna .l2{--c:239,68,68}
.ccna .l1{--c:34,197,94}
.ccna .box .ttl{font-weight:800;font-size:1.12em;margin-bottom:6px}
.ccna .box p{margin:6px 0}
.ccna p{margin:8px 0}
.ccna ul{margin:6px 0;padding-right:22px;padding-left:0}
.ccna li{margin:4px 0}
.ccna .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .grid .box{margin:0}
.ccna .cols{direction:ltr;display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .t{direction:ltr;unicode-bidi:isolate;display:inline-block;padding:0 8px;margin:0 2px;border-radius:6px;font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:rgba(148,163,184,.18);border:1px solid rgba(148,163,184,.28)}
.ccna .line{direction:ltr;text-align:left;unicode-bidi:isolate;padding:10px 16px;margin:8px 0;border-radius:10px;border:1px solid rgba(var(--c),.4);border-left:5px solid rgb(var(--c));background:rgba(var(--c),.08);font-family:ui-monospace,Consolas,monospace;font-weight:700}
.ccna .nd{flex:0 0 auto;min-width:100px;padding:8px 14px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .nd small{display:block;font-weight:400;font-size:.8em;opacity:.9}
.ccna .nd.wide{min-width:150px}
.ccna .wl{display:flex;flex-direction:column;align-items:center;flex:1 1 90px;min-width:90px;margin:0 8px;font-size:.8em;text-align:center}
.ccna .wire{position:relative;flex:1 1 60px;min-width:60px;height:2px;margin:0 8px;background:rgb(var(--c))}
.ccna .wl .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
.ccna .wire.r::after{content:"";position:absolute;right:-2px;top:-5px;border-left:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .wire.l::before{content:"";position:absolute;left:-2px;top:-5px;border-right:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .fl{direction:ltr;display:flex;flex-direction:column;align-items:center;margin:14px 0}
.ccna .fb{min-width:240px;padding:8px 18px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .fa{opacity:.7;line-height:1.3;font-size:1.15em}
.ccna .tbl{overflow-x:auto;margin:16px 0}
.ccna table.osi{direction:ltr;width:100%;min-width:500px;border-collapse:collapse}
.ccna table.osi th,.ccna table.osi td{padding:10px 14px;border:1px solid rgba(148,163,184,.3);text-align:left}
.ccna table.osi th{background:rgba(96,165,250,.2)}
.ccna table.osi tr{background:rgba(var(--c,148,163,184),.1)}
.ccna table.osi td:first-child{background:rgba(var(--c,148,163,184),.35);font-weight:800;text-align:center;width:75px}
.ccna table.osi td.du{text-align:center;font-weight:800}
.ccna .nest{direction:ltr;max-width:650px;margin:18px auto}
.ccna .lv{padding:8px 10px 10px;border-radius:12px;border:2px solid rgba(var(--c),.85);background:rgba(var(--c),.1)}
.ccna .lv .lb{font-weight:800;font-size:.85em;margin-bottom:6px;text-align:left;opacity:.9}
.ccna .lv .row{display:flex;flex-wrap:wrap;gap:8px;align-items:stretch}
.ccna .lv .row>.lv{flex:1 1 200px}
.ccna .hd{flex:0 0 auto;display:flex;align-items:center;padding:8px 12px;border-radius:8px;font-weight:700;background:rgba(var(--c),.4)}
</style>

<div class="ccna" dir="rtl">

<h2 class="sec"><span class="t">TCP/IP Networking Model</span></h2>
<div class="box blue">
<p><span class="t">TCP/IP</span> هو اختصار لأشهر بروتوكولين في الشبكات:</p>
<p><span class="t">Transmission Control Protocol / Internet Protocol</span></p>
<p>وهو الـ <span class="t">Practical Networking Model</span> الفعلي اللي مبني عليه الإنترنت والشبكات الحديثة بالكامل.</p>
<p>الـ <span class="t">TCP/IP Model</span> الأصلي (<span class="t">RFC 1122</span>) بيقسم عملية الـ <span class="t">Network Communication</span> إلى <strong>4 <span class="t">Layers</span></strong> أساسية.</p>
</div>

<div class="box purple">
<div class="ttl">ليه بنحتاج <span class="t">Networking Model</span>؟</div>
<ul>
<li>توحيد القواعد (<span class="t">Open Standards</span>) عشان أجهزة من شركات وأنظمة مختلفة (<span class="t">Windows, Linux, Cisco</span>) تتواصل مع بعض.</li>
<li>تبسيط فهم الشبكات وتقسيمها لأجزاء واضحة.</li>
<li>تسهيل عملية الـ <span class="t">Troubleshooting</span> وتحديد مكان العطل بدقة.</li>
<li>إمكانية تطوير أي <span class="t">Layer</span> بشكل مستقل بدون التأثير على باقي الـ <span class="t">Layers</span>.</li>
</ul>
</div>

<div class="box blue">
<div class="ttl">الـ 4 <span class="t">Layers</span> من تحت لفوق:</div>
</div>

<div class="tbl"><table class="osi">
<thead><tr><th>Layer</th><th>Name</th><th>Main Function</th><th>Data Unit (PDU)</th></tr></thead>
<tbody>
<tr class="l4"><td>4</td><td>Application</td><td>Provides network services to user applications</td><td class="du">Data</td></tr>
<tr class="l3"><td>3</td><td>Transport</td><td>End-to-end communication, ports &amp; error recovery</td><td class="du">Segment / Datagram</td></tr>
<tr class="l2"><td>2</td><td>Internet</td><td>Logical addressing (IP) &amp; Routing across networks</td><td class="du">Packet</td></tr>
<tr class="l1"><td>1</td><td>Network Access</td><td>Physical transmission &amp; local link delivery (MAC)</td><td class="du">Frame / Bits</td></tr>
</tbody>
</table></div>

<p>هنبدأ نشرح كل <span class="t">Layer</span> بالتفصيل من تحت لفوق.</p>

<h2 class="sec"><span class="t">Layer 1 — Network Access Layer (Link Layer)</span></h2>
<div class="box l1">
<p>الـ <span class="t">Network Access Layer</span> هي أول طبقة من تحت في الـ <span class="t">TCP/IP Model</span>.</p>
<p>الطبقة دي بتجمع وظائف طبقتين من الـ <span class="t">OSI Model</span> مع بعض: <span class="t">Physical Layer</span> و <span class="t">Data Link Layer</span>.</p>
<p>وظيفتها الأساسية هي نقل البيانات فعليًا عبر الوسط المادي وتوصيلها داخل نفس الـ <span class="t">Local Network</span>.</p>
</div>

<div class="grid">
<div class="box blue">
<div class="ttl">الجزء الفيزيائي (<span class="t">Physical</span>):</div>
<ul>
<li>تحويل البيانات إلى <span class="t">Bits (0s &amp; 1s)</span>.</li>
<li>إرسال الإشارات عبر <span class="t">Copper Cables</span> أو <span class="t">Fiber Optic</span> أو <span class="t">Wireless</span>.</li>
<li>تحديد مواصفات الكابلات والـ <span class="t">Connectors</span> وسرعة النقل.</li>
</ul>
</div>
<div class="box purple">
<div class="ttl">الجزء المنطقي (<span class="t">Data Link</span>):</div>
<ul>
<li>العنونة المحلية باستخدام <span class="t">MAC Address</span>.</li>
<li>تغليف البيانات في شكل <span class="t">Frame</span>.</li>
<li>اكتشاف الأخطاء باستخدام <span class="t">FCS (Frame Check Sequence)</span>.</li>
<li>من أشهر معاييرها: <span class="t">Ethernet (802.3)</span> و <span class="t">Wi-Fi (802.11)</span>.</li>
</ul>
</div>
</div>

<h2 class="sec"><span class="t">Layer 2 — Internet Layer</span></h2>
<div class="box l2">
<p>الـ <span class="t">Internet Layer</span> بتقابل <span class="t">Network Layer</span> في الـ <span class="t">OSI Model</span>.</p>
<p>وظيفتها الأساسية هي توصيل البيانات من جهاز لجهاز عبر شبكات مختلفة (<span class="t">End-to-End across different networks</span>).</p>
</div>

<div class="box blue">
<div class="ttl">أهم وظائف وبروتوكولات <span class="t">Internet Layer</span>:</div>
<ul>
<li><span class="t">Logical Addressing</span>: إعطاء عنوان فريد لكل جهاز وهو الـ <span class="t">IP Address</span>.</li>
<li><span class="t">Routing</span>: اختيار أفضل مسار (<span class="t">Best Path</span>) للوصول للشبكة الهدف عن طريق الـ <span class="t">Router</span>.</li>
<li><span class="t">IP (IPv4 / IPv6)</span>: البروتوكول الرئيسي للعنونة والتوجيه.</li>
<li><span class="t">ICMP</span>: بروتوكول رسائل التحكم والاختبار مثل أمر <span class="t">ping</span>.</li>
<li><span class="t">ARP</span>: بروتوكول اكتشاف الـ <span class="t">MAC Address</span> المقابل للـ <span class="t">IP Address</span>.</li>
</ul>
</div>

<div class="dg l2">
<div class="nd wide">PC1<small>192.168.1.10</small></div>
<div class="wire r"></div>
<div class="nd">Router<small>Routing</small></div>
<div class="wire r"></div>
<div class="nd wide">Server<small>10.0.0.20</small></div>
</div>

<div class="line l2">Internet Layer Data Unit → Packet</div>

<h2 class="sec"><span class="t">Layer 3 — Transport Layer</span></h2>
<div class="box l3">
<p>الـ <span class="t">Transport Layer</span> مسؤولة عن التواصل بين التطبيقات (<span class="t">Application-to-Application Communication</span>) على الأجهزة.</p>
<p>وتقوم بتقسيم البيانات وتحديد الخدمة المطلوبة باستخدام الـ <span class="t">Port Numbers</span>.</p>
</div>

<div class="grid">
<div class="box green">
<div class="ttl"><span class="t">TCP (Transmission Control Protocol)</span></div>
<ul>
<li><span class="t">Connection-Oriented</span> &amp; <span class="t">Reliable</span>.</li>
<li>يضمن وصول البيانات بالترتيب الصحيح.</li>
<li>يقوم بعمل <span class="t">Error Recovery</span> وإعادة إرسال البيانات المفقودة.</li>
<li>مناسب لتصفح المواقع (<span class="t">HTTP/HTTPS</span>) ونقل الملفات (<span class="t">FTP</span>) والإيميل.</li>
<li>الـ <span class="t">Data Unit</span>: <span class="t">Segment</span>.</li>
</ul>
</div>
<div class="box amber">
<div class="ttl"><span class="t">UDP (User Datagram Protocol)</span></div>
<ul>
<li><span class="t">Connectionless</span> &amp; <span class="t">Fast</span>.</li>
<li>لا يوفر <span class="t">Error Recovery</span> أو إعادة إرسال (يعتمد على السرعة).</li>
<li><span class="t">Low Overhead</span> مقارنة بـ <span class="t">TCP</span>.</li>
<li>مناسب للـ <span class="t">Voice (VoIP)</span> والـ <span class="t">Video Streaming</span> والـ <span class="t">DNS</span>.</li>
<li>الـ <span class="t">Data Unit</span>: <span class="t">Datagram</span>.</li>
</ul>
</div>
</div>

<div class="box purple">
<div class="ttl">دور الـ <span class="t">Port Numbers</span>:</div>
<p>الـ <span class="t">IP Address</span> بيحدد الجهاز على الشبكة، بينما الـ <span class="t">Port Number</span> بيحدد التطبيق أو الخدمة داخل الجهاز.</p>
<div class="line">HTTP → 80 | HTTPS → 443 | DNS → 53 | SSH → 22 | FTP → 21</div>
</div>

<h2 class="sec"><span class="t">Layer 4 — Application Layer</span></h2>
<div class="box l4">
<p>الـ <span class="t">Application Layer</span> هي أعلى طبقة في الـ <span class="t">TCP/IP Model</span>.</p>
<p>وتدمج وظائف ثلاث طبقات من الـ <span class="t">OSI Model</span>: <span class="t">Application</span> و <span class="t">Presentation</span> و <span class="t">Session</span>.</p>
<p>وظيفتها توفير واجهة وخدمات الشبكة للتطبيقات التي يتعامل معها المستخدم (<span class="t">Browser, Email Client, etc.</span>).</p>
</div>

<div class="box blue">
<div class="ttl">أشهر بروتوكولات <span class="t">Application Layer</span>:</div>
<ul>
<li><span class="t">HTTP / HTTPS</span>: تصفح مواقع الويب.</li>
<li><span class="t">DNS</span>: ترجمة أسماء النطاقات (<span class="t">Domain Names</span>) إلى <span class="t">IP Addresses</span>.</li>
<li><span class="t">DHCP</span>: توزيع إعدادات الـ <span class="t">IP</span> تلقائيًا على الأجهزة.</li>
<li><span class="t">SSH / Telnet</span>: الإدارة والتحكم في الأجهزة عن بُعد.</li>
<li><span class="t">SMTP / POP3 / IMAP</span>: خدمات البريد الإلكتروني.</li>
<li><span class="t">FTP / TFTP</span>: نقل الملفات عبر الشبكة.</li>
</ul>
</div>

<h2 class="sec"><span class="t">TCP/IP (4 Layers) vs OSI (7 Layers)</span></h2>
<div class="box amber">
<p>الجدول التالي يوضح المقارنة الكاملة بين <span class="t">TCP/IP Model</span> (4 طبقات) و <span class="t">OSI Model</span> (7 طبقات):</p>
</div>

<div class="tbl"><table class="osi">
<thead><tr><th>OSI Layer</th><th>OSI Model (7 Layers)</th><th>TCP/IP Model (4 Layers)</th><th>TCP/IP Layer</th></tr></thead>
<tbody>
<tr class="l4"><td>7</td><td>Application</td><td rowspan="3" style="font-weight:800;text-align:center">Application Layer</td><td rowspan="3" class="du">4</td></tr>
<tr class="l4"><td>6</td><td>Presentation</td></tr>
<tr class="l4"><td>5</td><td>Session</td></tr>
<tr class="l3"><td>4</td><td>Transport</td><td style="font-weight:800;text-align:center">Transport Layer</td><td class="du">3</td></tr>
<tr class="l2"><td>3</td><td>Network</td><td style="font-weight:800;text-align:center">Internet Layer</td><td class="du">2</td></tr>
<tr class="l1"><td>2</td><td>Data Link</td><td rowspan="2" style="font-weight:800;text-align:center">Network Access Layer</td><td rowspan="2" class="du">1</td></tr>
<tr class="l1"><td>1</td><td>Physical</td></tr>
</tbody>
</table></div>

<h2 class="sec"><span class="t">Layer Interactions</span></h2>
<div class="grid">
<div class="box blue">
<div class="ttl"><span class="t">Same-Layer Interaction</span></div>
<p>التواصل المنطقي بين نفس الطبقة على الجهاز المرسل ونفس الطبقة على الجهاز المستقبل باستخدام الـ <span class="t">Headers</span>.</p>
<p>مثال: <span class="t">TCP</span> عند المرسل يضع <span class="t">Sequence Number</span> ليفهمه <span class="t">TCP</span> عند المستقبل.</p>
</div>
<div class="box green">
<div class="ttl"><span class="t">Adjacent-Layer Interaction</span></div>
<p>التعاون بين الطبقات المتجاورة على نفس الجهاز، حيث تقدم الطبقة السفلى خدمة للطبقة التي تعلوها.</p>
<p>مثال: <span class="t">HTTP</span> يعتمد على <span class="t">TCP</span> لضمان توصيل البيانات.</p>
</div>
</div>

<h2 class="sec"><span class="t">Encapsulation &amp; De-encapsulation</span></h2>
<div class="box purple">
<div class="ttl">1. <span class="t">Encapsulation</span> (عند المرسل — من أعلى لأسفل)</div>
<p>هي عملية إضافة كل طبقة للـ <span class="t">Header</span> الخاص بها (وأحيانًا <span class="t">Trailer</span>) على البيانات القادمة من الطبقة الأعلى.</p>
</div>

<div class="fl">
<div class="fb l4">Application Layer → Data + HTTP Header</div>
<div class="fa">↓</div>
<div class="fb l3">Transport Layer → TCP Header + Data (Segment)</div>
<div class="fa">↓</div>
<div class="fb l2">Internet Layer → IP Header + Segment (Packet)</div>
<div class="fa">↓</div>
<div class="fb l1">Network Access → Ethernet Header + Packet + FCS (Frame)</div>
<div class="fa">↓</div>
<div class="fb gray">Physical Transmission → Bits (010110...)</div>
</div>

<div class="nest">
<div class="lv l1">
<div class="lb">Frame (Network Access)</div>
<div class="row">
<div class="hd">Eth Header</div>
<div class="lv l2">
<div class="lb">Packet (Internet)</div>
<div class="row">
<div class="hd">IP Header</div>
<div class="lv l3">
<div class="lb">Segment (Transport)</div>
<div class="row">
<div class="hd">TCP Header</div>
<div class="hd l4">Application Data</div>
</div>
</div>
</div>
</div>
<div class="hd">FCS</div>
</div>
</div>
</div>

<div class="box green">
<div class="ttl">2. <span class="t">De-encapsulation</span> (عند المستقبل — من أسفل لأعلى)</div>
<p>عند وصول الـ <span class="t">Bits</span> للجهاز المستقبل، تقوم كل طبقة بقراءة وإزالة الـ <span class="t">Header</span> الخاص بها وتسليم البيانات للطبقة الأعلى حتى تصل للتطبيق.</p>
</div>

<h2 class="sec">ملخص سريع للـ <span class="t">TCP/IP Model</span></h2>
<div class="line l4">4 - Application    → HTTP, DNS, DHCP, SSH (Data)</div>
<div class="line l3">3 - Transport      → TCP / UDP, Ports (Segment / Datagram)</div>
<div class="line l2">2 - Internet       → IP, ICMP, ARP, Routing (Packet)</div>
<div class="line l1">1 - Network Access → Ethernet, Wi-Fi, MAC, Cables (Frame / Bits)</div>

</div>
