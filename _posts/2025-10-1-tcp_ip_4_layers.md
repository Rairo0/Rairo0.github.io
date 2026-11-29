---
title: "006-CCNA: TCP/IP Model (4 Layers)"
date: 2025-10-1
categories: [CCNA]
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
.ccna .l7{--c:168,85,247}
.ccna .l6{--c:96,165,250}
.ccna .l5{--c:34,197,94}
.ccna .l4{--c:245,158,11}
.ccna .l3{--c:239,68,68}
.ccna .l2{--c:236,72,153}
.ccna .l1{--c:148,163,184}
.ccna .box .ttl{font-weight:800;font-size:1.12em;margin-bottom:6px}
.ccna .box p{margin:6px 0}
.ccna p{margin:8px 0}
.ccna ul{margin:6px 0;padding-right:22px;padding-left:0}
.ccna li{margin:4px 0}
.ccna .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .grid .box{margin:0}
.ccna .cols{direction:ltr;display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .cl{padding:12px;border-radius:12px;border:1px dashed rgba(148,163,184,.5);background:rgba(148,163,184,.05)}
.ccna .cl .ct{text-align:center;font-weight:800;margin-bottom:8px}
.ccna .t{direction:ltr;unicode-bidi:isolate;display:inline-block;padding:0 8px;margin:0 2px;border-radius:6px;font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:rgba(148,163,184,.18);border:1px solid rgba(148,163,184,.28)}
.ccna .big{direction:ltr;text-align:center;font-size:1.7em;font-weight:800;margin:4px 0}
.ccna .nd{flex:0 0 auto;min-width:84px;padding:8px 14px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .wl{display:flex;flex-direction:column;align-items:center;flex:1 1 90px;min-width:90px;margin:0 8px;font-size:.8em;text-align:center}
.ccna .wire{position:relative;flex:1 1 60px;min-width:60px;height:2px;margin:0 8px;background:rgb(var(--c))}
.ccna .wl .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
.ccna .wire.r::after{content:"";position:absolute;right:-2px;top:-5px;border-left:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .wire.l::before{content:"";position:absolute;left:-2px;top:-5px;border-right:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .fl{direction:ltr;display:flex;flex-direction:column;align-items:center;margin:14px 0}
.ccna .fb{min-width:220px;padding:8px 18px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .fa{opacity:.7;line-height:1.3;font-size:1.15em}
.ccna .fl.stk .fb{width:280px;margin:3px 0}
.ccna .tbl{overflow-x:auto;margin:16px 0}
.ccna table.osi{direction:ltr;width:100%;min-width:480px;border-collapse:collapse}
.ccna table.osi th,.ccna table.osi td{padding:10px 14px;border:1px solid rgba(148,163,184,.3);text-align:left}
.ccna table.osi th{background:rgba(96,165,250,.2)}
.ccna table.osi tr{background:rgba(var(--c,148,163,184),.1)}
.ccna table.osi td:first-child{background:rgba(var(--c,148,163,184),.35);font-weight:800}
.ccna .strip{direction:ltr;display:flex;flex-wrap:wrap;margin:18px 0;border-radius:10px;overflow:hidden;border:1px solid rgba(148,163,184,.5)}
.ccna .strip>div{flex:1 1 100px;padding:12px 10px;text-align:center;font-weight:700;font-family:ui-monospace,Consolas,monospace;border-left:1px solid rgba(148,163,184,.5);background:rgba(var(--c,96,165,250),.18)}
.ccna .strip>div small{display:block;font-weight:400;font-size:.8em;font-family:inherit}
.ccna .nest{direction:ltr;max-width:640px;margin:18px auto}
.ccna .lv{padding:8px 10px 10px;border-radius:12px;border:2px solid rgba(var(--c),.85);background:rgba(var(--c),.1)}
.ccna .lv .lb{font-weight:800;font-size:.85em;margin-bottom:6px;text-align:left;opacity:.9}
.ccna .lv .row{display:flex;flex-wrap:wrap;gap:8px;align-items:stretch}
.ccna .lv .row>.lv{flex:1 1 200px}
.ccna .hd{flex:0 0 auto;display:flex;align-items:center;padding:8px 12px;border-radius:8px;font-weight:700;background:rgba(var(--c),.4)}
.ccna .map{direction:ltr;display:grid;grid-template-columns:1fr 1fr;gap:6px;max-width:520px;margin:18px auto}
.ccna .mh{text-align:center;font-weight:800;padding:4px}
.ccna .mc{display:flex;align-items:center;justify-content:center;text-align:center;padding:8px;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.18)}
.ccna .pair{direction:ltr;max-width:560px;margin:18px auto;padding:14px;border-radius:12px;border:1px dashed rgba(148,163,184,.5);background:rgba(148,163,184,.05)}
.ccna .pair .pr{display:flex;align-items:center;margin:8px 0}
.ccna .pair .pr .nd{flex:0 0 150px}
.ccna .pair .pr .wl{flex:1 1 auto}
.ccna .pair .ph{flex:0 0 150px;text-align:center;font-weight:800}
.ccna .pair .sp{flex:1 1 auto}
.ccna .seq{direction:ltr;max-width:520px;margin:18px auto;padding:14px;border-radius:12px;border:1px dashed rgba(148,163,184,.5);background:rgba(148,163,184,.05)}
.ccna .seq .who{display:flex;justify-content:space-between}
.ccna .seq .who .nd{width:100px;min-width:0}
.ccna .seq .lines{margin:0 50px;border-left:2px dashed rgba(148,163,184,.6);border-right:2px dashed rgba(148,163,184,.6)}
.ccna .seq .msg{display:flex;flex-direction:column;align-items:center;padding:14px 0 6px;font-weight:700;font-size:.9em}
.ccna .seq .msg .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
</style>
<div class="ccna" dir="rtl">
<h2 class="sec">سكريبت تسجيل <span class="t">CCNA</span> – <span class="t">Session 006: TCP/IP Model (4 Layers)</span></h2>
<div class="box blue">
<p>النهارده هنتكلم عن واحد من أهم المواضيع اللي بتربط كل اللي فات واللي جاي في الشبكات، وهو الـ <span class="t">TCP/IP Model</span>.</p>
<p>في السيشن اللي فاتت اتكلمنا بالتفصيل عن الـ <span class="t">OSI Model</span> وعرفنا إنه بيتكون من 7 <span class="t">Layers</span>، وإنه <span class="t">Reference Model</span> بنستخدمه عشان نفهم الشبكات ونعمل <span class="t">Troubleshooting</span>.</p>
<p>النهارده بقى هنتكلم عن الموديل العملي والحقيقي اللي الإنترنت والشبكات كلها شغالة بيه فعليًا النهارده، وهو الـ <span class="t">TCP/IP Model</span> بنسخته الأساسية المكونة من 4 <span class="t">Layers</span>.</p>
</div>
<div class="box purple">
<div class="ttl">في السيشن دي هنعرف:</div>
<ul>
<li>إيه هو الـ <span class="t">TCP/IP Model</span> وليه هو المستخدم فعليًا؟</li>
<li>إيه هما الـ 4 <span class="t">Layers</span> بتوعه ووظيفة كل واحدة؟</li>
<li>الفرق بين الـ <span class="t">TCP/IP</span> (4 Layers) والـ <span class="t">OSI</span> (7 Layers)؟</li>
<li>إزاي بيحصل تفاعل بين الطبقات (<span class="t">Same-Layer &amp; Adjacent-Layer Interaction</span>)؟</li>
<li>وإزاي بتتم عملية الـ <span class="t">Encapsulation</span> والـ <span class="t">De-encapsulation</span> جواه؟</li>
</ul>
</div>
<h2 class="sec">يعني إيه <span class="t">TCP/IP Model</span>؟</h2>
<div class="box blue">
<p>كلمة <span class="t">TCP/IP</span> هي اختصار لأشهر بروتوكولين في الموديل ده:</p>
<ul>
<li><span class="t">TCP</span>: <span class="t">Transmission Control Protocol</span></li>
<li><span class="t">IP</span>: <span class="t">Internet Protocol</span></li>
</ul>
</div>
<div class="box gray">
<p>تاريخيًا، زمان في السبعينات والثمانينات، كل شركة كانت بتعمل قواعد اتصال (<span class="t">Protocols</span>) خاصة بيها، فلو اشتريت أجهزة من <span class="t">IBM</span> وأجهزة من شركة تانية مكانوش بيعرفوا يكلموا بعض.</p>
<p>هنا ظهرت الحاجة لـ <span class="t">Open Standard</span> (معيار مفتوح) يخلي أي جهاز في العالم يكلم أي جهاز تاني بغض النظر عن نوعه أو نظام تشغيله.</p>
<p>المشروع ده بدأ بدعم من وزارة الدفاع الأمريكية (<span class="t">DoD</span>) ومجموعة باحثين في الجامعات، ونتج عنه الـ <span class="t">TCP/IP Model</span> (المعروف بـ <span class="t">RFC 1122</span>)، واللي بقى هو الأساس اللي مبني عليه الإنترنت بالكامل النهارده.</p>
</div>
<h2 class="sec">الـ 4 <span class="t">Layers</span> بتوع الـ <span class="t">TCP/IP Model</span></h2>
<p>عكس الـ <span class="t">OSI</span> اللي فيه 7 <span class="t">Layers</span>، الـ <span class="t">TCP/IP Model</span> بيختصر الدنيا ويقسم عملية الاتصال إلى 4 <span class="t">Layers</span> فقط من تحت لفوق:</p>
<div class="box purple">
<ul>
<li><span class="t">Network Access Layer</span> (أو <span class="t">Link Layer</span>)</li>
<li><span class="t">Internet Layer</span></li>
<li><span class="t">Transport Layer</span></li>
<li><span class="t">Application Layer</span></li>
</ul>
</div>
<div class="fl stk"><div class="fb l7">Application</div><div class="fb l4">Transport</div><div class="fb l3">Internet</div><div class="fb l2">Network Access</div></div>
<p>خلينا ناخدهم واحدة واحدة من تحت لفوق زي ما اتعودنا.</p>
<h3 class="s3">1) <span class="t">Layer 1 — Network Access Layer (Link Layer)</span></h3>
<div class="box l2">
<p>دي أول وأقل <span class="t">Layer</span> في الـ <span class="t">TCP/IP Model</span>، وبتقابل في الـ <span class="t">OSI Model</span> طبقتين مع بعض: <span class="t">Physical Layer (Layer 1)</span> و <span class="t">Data Link Layer (Layer 2)</span>.</p>
<p>وظيفتها ببساطة هي كل ما يخص نقل البيانات داخل الشبكة المحلية (<span class="t">Local Link</span>):</p>
<ul>
<li>التعامل مع الكابلات والإشارات (<span class="t">Bits</span>: كهرباء، ضوء، موجات لاسلكية).</li>
<li>التعامل مع الـ <span class="t">MAC Address</span> والـ <span class="t">Switch</span>.</li>
<li>تغليف البيانات في شكل <span class="t">Frame</span> وفحص الأخطاء عن طريق الـ <span class="t">FCS</span>.</li>
<li>أشهر البروتوكولات والمعايير هنا: <span class="t">Ethernet (802.3)</span> و <span class="t">Wi-Fi (802.11)</span>.</li>
</ul>
</div>
<h3 class="s3">2) <span class="t">Layer 2 — Internet Layer</span></h3>
<div class="box l3">
<p>نطلع للطبقة التانية، ودي بتقابل <span class="t">Network Layer (Layer 3)</span> في الـ <span class="t">OSI Model</span>.</p>
<p>وظيفتها الأساسية هي توصيل البيانات من شبكة لشبكة تانية (<span class="t">End-to-End across networks</span>)، وده بيتم عن طريق حاجتين:</p>
<ul>
<li><span class="t">Logical Addressing</span>: إعطاء عنوان منطقي لكل جهاز وهو الـ <span class="t">IP Address</span>.</li>
<li><span class="t">Routing</span>: اختيار أفضل مسار (<span class="t">Best Path</span>) للبيانات عبر الـ <span class="t">Routers</span>.</li>
</ul>
</div>
<div class="box blue">
<div class="ttl">أشهر البروتوكولات الموجودة هنا:</div>
<ul>
<li><span class="t">IP (IPv4 / IPv6)</span>: البروتوكول الرئيسي المسؤول عن العنونة والتوجيه.</li>
<li><span class="t">ICMP</span>: المسؤول عن رسائل الاختبار والأخطاء، واللي بيشتغل بيه أمر الـ <span class="t">ping</span>.</li>
<li><span class="t">ARP</span>: المسؤول عن ربط الـ <span class="t">IP</span> بالـ <span class="t">MAC Address</span> داخل الشبكة المحلية.</li>
</ul>
</div>
<p>والـ <span class="t">Data Unit</span> في الطبقة دي اسمها <span class="t">Packet</span>.</p>
<div class="grid">
<div class="box green">
<div class="ttl"><span class="t">IPv4</span></div>
<ul>
<li>بيتكون من 4 أجزاء (<span class="t">Octets</span>).</li>
<li>كل جزء 8 <span class="t">Bits</span>.</li>
<li>كل جزء قيمته من 0 إلى 255.</li>
<li>بيُكتب بالنظام العشري (<span class="t">Decimal</span>).</li>
</ul>
<div class="big">2³²</div>
<p><span class="t">4,294,967,296</span> عنوان</p>
<p>حوالي 4.3 مليار عنوان نظريًا</p>
</div>
<div class="box purple">
<div class="ttl"><span class="t">IPv6</span></div>
<ul>
<li>بيتكون من 8 مجموعات.</li>
<li>كل مجموعة 16 <span class="t">Bits</span>.</li>
<li>بيُكتب بالنظام السادس عشر (<span class="t">Hexadecimal</span>).</li>
<li>بيسمح باختصار مجموعات الأصفار.</li>
</ul>
<div class="big">2¹²⁸</div>
<p><span class="t">340,282,366,920,938,463,463,374,607,431,768,211,456</span></p>
<p>حوالي 3.4 × 10³⁸ عنوان نظريًا</p>
</div>
</div>
<div class="strip green"><div>Octet<small>8 Bits</small></div><div>Octet<small>8 Bits</small></div><div>Octet<small>8 Bits</small></div><div>Octet<small>8 Bits</small></div></div>
<div class="box purple">
<p><span class="t">2001:0db8:85a3:0000:0000:8a2e:0370:7334</span></p>
</div>
<div class="strip purple"><div>2001<small>16 Bits</small></div><div>0db8<small>16 Bits</small></div><div>85a3<small>16 Bits</small></div><div>0000<small>16 Bits</small></div><div>0000<small>16 Bits</small></div><div>8a2e<small>16 Bits</small></div><div>0370<small>16 Bits</small></div><div>7334<small>16 Bits</small></div></div>
<h3 class="s3">3) <span class="t">Layer 3 — Transport Layer</span></h3>
<div class="box l4">
<p>نطلع للطبقة التالتة، ودي بتقابل <span class="t">Transport Layer (Layer 4)</span> في الـ <span class="t">OSI Model</span> بنفس الاسم ونفس الوظيفة بالظبط.</p>
<p>وظيفتها توصيل البيانات بين التطبيقات (<span class="t">Application-to-Application</span>) على الأجهزة، وبتعتمد على مفهوم الـ <span class="t">Port Numbers</span> لتحديد الخدمة.</p>
</div>
<div class="box blue">
<p>وفيها البروتوكولين المشهورين:</p>
</div>
<div class="box green">
<p><span class="t">TCP</span>: بروتوكول موثوق (<span class="t">Reliable</span>)، بيعمل اتصال الأول (<span class="t">3-Way Handshake</span>)، بيتأكد إن البيانات وصلت بالترتيب، ولو حاجة ضاعت بيعملها <span class="t">Error Recovery</span> ويبعتها تاني. والـ <span class="t">Data Unit</span> معاه اسمها <span class="t">Segment</span>.</p>
</div>
<div class="seq"><div class="who"><div class="nd">Client</div><div class="nd">Server</div></div><div class="lines"><div class="msg green"><span>SYN</span><div class="wire r"></div></div><div class="msg amber"><span>SYN-ACK</span><div class="wire l"></div></div><div class="msg blue"><span>ACK</span><div class="wire r"></div></div></div></div>
<div class="grid">
<div class="box green">
<p><span class="t">SYN (Synchronize)</span>:</p>
<p>الـ <span class="t">Client</span> بيبعت <span class="t">SYN</span> للـ <span class="t">Server</span>.</p>
<p>معناه: أنا عايز أبدأ <span class="t">Connection</span>.</p>
</div>
<div class="box amber">
<p><span class="t">SYN-ACK (Synchronize + Acknowledgment)</span>:</p>
<p>الـ <span class="t">Server</span> بيرد بـ <span class="t">SYN-ACK</span>.</p>
<p>معناه: استلمت طلبك، وأنا جاهز للاتصال.</p>
</div>
<div class="box blue">
<p><span class="t">ACK (Acknowledgment)</span>:</p>
<p>الـ <span class="t">Client</span> بيرد بـ <span class="t">ACK</span>.</p>
<p>معناه: استلمت ردك، ونقدر نبدأ تبادل البيانات.</p>
</div>
</div>
<div class="box amber">
<p><span class="t">UDP</span>: بروتوكول سريع وخفيف (<span class="t">Connectionless</span>)، بيبعت البيانات من غير ما يستنى تأكيد وصول (<span class="t">Best Effort</span>)، وممتاز في الصوت والفيديو والـ <span class="t">Live Streaming</span> والـ <span class="t">DNS</span>. والـ <span class="t">Data Unit</span> معاه اسمها <span class="t">Datagram</span>.</p>
</div>
<h3 class="s3">4) <span class="t">Layer 4 — Application Layer</span></h3>
<div class="box l7">
<p>وصلنا لأعلى طبقة في الـ <span class="t">TCP/IP Model</span>، ودي بتجمع وظائف 3 طبقات من الـ <span class="t">OSI Model</span> مع بعض:</p>
<ul>
<li><span class="t">Application (Layer 7)</span></li>
<li><span class="t">Presentation (Layer 6)</span></li>
<li><span class="t">Session (Layer 5)</span></li>
</ul>
<p>الطبقة دي هي اللي بتقدم خدمات الشبكة للبرامج والتطبيقات اللي بيستخدمها الإنسان (زي المتصفح أو برنامج الإيميل)، وكمان بتهتم بتنسيق البيانات وتشفيرها وإدارة الجلسة داخل البروتوكول نفسه.</p>
</div>
<div class="box blue">
<div class="ttl">أشهر البروتوكولات الموجودة هنا:</div>
<ul>
<li><span class="t">HTTP / HTTPS</span>: لتصفح المواقع (<span class="t">Ports 80 / 443</span>).</li>
<li><span class="t">DNS</span>: لتحويل أسماء المواقع لـ <span class="t">IP Addresses</span> (<span class="t">Port 53</span>).</li>
<li><span class="t">DHCP</span>: لتوزيع الـ <span class="t">IP Addresses</span> أوتوماتيك (<span class="t">Ports 67 / 68</span>).</li>
<li><span class="t">SSH / Telnet</span>: للتحكم في الأجهزة عن بُعد (<span class="t">Ports 22 / 23</span>).</li>
<li><span class="t">SMTP / POP3 / IMAP</span>: لإرسال واستقبال الإيميلات.</li>
<li><span class="t">FTP / TFTP</span>: لنقل الملفات.</li>
</ul>
</div>
<h2 class="sec">مقارنة سريعة: <span class="t">TCP/IP (4 Layers) vs OSI (7 Layers)</span></h2>
<p>عشان متتلخبطش بينهم أبدًا:</p>
<div class="map"><div class="mh" style="grid-column:1;grid-row:1">TCP/IP (4 Layers)</div><div class="mh" style="grid-column:2;grid-row:1">OSI (7 Layers)</div><div class="mc l7" style="grid-column:1;grid-row:2 / 5">Application</div><div class="mc l4" style="grid-column:1;grid-row:5 / 6">Transport</div><div class="mc l3" style="grid-column:1;grid-row:6 / 7">Internet</div><div class="mc l2" style="grid-column:1;grid-row:7 / 9">Network Access</div><div class="mc l7" style="grid-column:2;grid-row:2 / 3">Application (7)</div><div class="mc l6" style="grid-column:2;grid-row:3 / 4">Presentation (6)</div><div class="mc l5" style="grid-column:2;grid-row:4 / 5">Session (5)</div><div class="mc l4" style="grid-column:2;grid-row:5 / 6">Transport (4)</div><div class="mc l3" style="grid-column:2;grid-row:6 / 7">Network (3)</div><div class="mc l2" style="grid-column:2;grid-row:7 / 8">Data Link (2)</div><div class="mc l1" style="grid-column:2;grid-row:8 / 9">Physical (1)</div></div>
<div class="box blue">
<ul>
<li><span class="t">Application</span> في <span class="t">TCP/IP</span> = <span class="t">Application + Presentation + Session</span> في <span class="t">OSI</span>.</li>
<li><span class="t">Transport</span> في <span class="t">TCP/IP</span> = <span class="t">Transport</span> في <span class="t">OSI</span>.</li>
<li><span class="t">Internet</span> في <span class="t">TCP/IP</span> = <span class="t">Network</span> في <span class="t">OSI</span>.</li>
<li><span class="t">Network Access</span> في <span class="t">TCP/IP</span> = <span class="t">Data Link + Physical</span> في <span class="t">OSI</span>.</li>
</ul>
</div>
<div class="box amber">
<p>والسؤال المشهور: ليه بندرس الاتنين؟</p>
<p>لأن الـ <span class="t">TCP/IP</span> هو الموديل الفعلي اللي شغال في الواقع والإنترنت، أما الـ <span class="t">OSI</span> فبنستخدمه كمرجع للشرح والـ <span class="t">Troubleshooting</span> (مثلاً لما مهندس يقولك "المشكلة في <span class="t">Layer 2</span>" أو "ده <span class="t">Layer 3 Switch</span>"، هو هنا بيستخدم ترقيم الـ <span class="t">OSI</span>).</p>
</div>
<h2 class="sec">التفاعل بين الطبقات (<span class="t">Layer Interactions</span>)</h2>
<p>عندنا نوعين من التفاعل لازم نكون فاهمينهم:</p>
<div class="box green">
<div class="ttl">1. <span class="t">Same-Layer Interaction</span></div>
<p>كل طبقة في الجهاز المرسل بتتفاهم مع نفس الطبقة في الجهاز المستقبل. مثلاً بروتوكول <span class="t">HTTP</span> على جهازك بيبعت <span class="t">GET Request</span> لبروتوكول <span class="t">HTTP</span> على السيرفر، وبروتوكول <span class="t">TCP</span> عندك بيحط <span class="t">Sequence Number</span> عشان <span class="t">TCP</span> عند السيرفر يرتب البيانات.</p>
</div>
<div class="pair"><div class="pr"><div class="ph">Sender</div><div class="sp"></div><div class="ph">Receiver</div></div><div class="pr"><div class="nd l7">Application</div><div class="wl l7"><span>HTTP</span><div class="wire r l"></div></div><div class="nd l7">Application</div></div><div class="pr"><div class="nd l4">Transport</div><div class="wl l4"><span>TCP</span><div class="wire r l"></div></div><div class="nd l4">Transport</div></div><div class="pr"><div class="nd l3">Internet</div><div class="wl l3"><span>&nbsp;</span><div class="wire r l"></div></div><div class="nd l3">Internet</div></div><div class="pr"><div class="nd l2">Network Access</div><div class="wl l2"><span>&nbsp;</span><div class="wire r l"></div></div><div class="nd l2">Network Access</div></div></div>
<div class="box blue">
<div class="ttl">2. <span class="t">Adjacent-Layer Interaction</span></div>
<p>كل طبقة بتقدم خدمة للطبقة اللي فوقها، وبتطلب خدمة من الطبقة اللي تحتها على نفس الجهاز. مثلاً <span class="t">HTTP</span> بيطلب من <span class="t">TCP</span> إنه يضمن وصول البيانات.</p>
</div>
<div class="fl"><div class="fb l7">Application</div><div class="fa">↕</div><div class="fb l4">Transport</div><div class="fa">↕</div><div class="fb l3">Internet</div><div class="fa">↕</div><div class="fb l2">Network Access</div></div>
<h2 class="sec">عملية الـ <span class="t">Encapsulation</span> والـ <span class="t">De-encapsulation</span></h2>
<p>لما تيجي تبعت بيانات (مثلاً بتفتح موقع)، البيانات بتنزل من فوق لتحت في الـ 4 <span class="t">Layers</span>:</p>
<div class="box l7">
<p>1. <span class="t">Application Layer</span>: بتجهز البيانات (<span class="t">Data + HTTP Header</span>).</p>
</div>
<div class="box l4">
<p>2. <span class="t">Transport Layer</span>: بتضيف <span class="t">TCP Header</span> ← الناتج اسمه <span class="t">Segment</span>.</p>
</div>
<div class="box l3">
<p>3. <span class="t">Internet Layer</span>: بتضيف <span class="t">IP Header</span> (<span class="t">Source IP &amp; Destination IP</span>) ← الناتج اسمه <span class="t">Packet</span>.</p>
</div>
<div class="box l2">
<p>4. <span class="t">Network Access Layer</span>: بتضيف <span class="t">Ethernet Header</span> (<span class="t">Source MAC &amp; Destination MAC</span>) و <span class="t">Trailer (FCS)</span> ← الناتج اسمه <span class="t">Frame</span>، وبعدين يتحول لـ <span class="t">Bits</span> ويمشي في السلك أو الهواء.</p>
</div>
<div class="tbl"><table class="osi">
<thead><tr><th>Layer</th><th>Adds</th><th>Result</th></tr></thead>
<tbody>
<tr class="l7"><td>Application</td><td>Data + HTTP Header</td><td>Data</td></tr>
<tr class="l4"><td>Transport</td><td>TCP Header</td><td>Segment</td></tr>
<tr class="l3"><td>Internet</td><td>IP Header (Source IP &amp; Destination IP)</td><td>Packet</td></tr>
<tr class="l2"><td>Network Access</td><td>Ethernet Header (Source MAC &amp; Destination MAC) + Trailer (FCS)</td><td>Frame → Bits</td></tr>
</tbody>
</table></div>
<div class="nest"><div class="lv l2"><div class="lb">Frame</div><div class="row"><div class="hd">Ethernet Header</div><div class="lv l3"><div class="lb">Packet</div><div class="row"><div class="hd">IP Header</div><div class="lv l4"><div class="lb">Segment</div><div class="row"><div class="hd">TCP Header</div><div class="hd l7">Data + HTTP Header</div></div></div></div></div><div class="hd">FCS</div></div></div></div>
<div class="box purple">
<p>العملية دي اسمها <span class="t">Encapsulation</span> (التغليف).</p>
</div>
<div class="box blue">
<p>ولما البيانات توصل للجهاز المستقبل، بتطلع من تحت لفوق وكل طبقة تفك الغلاف (<span class="t">Header</span>) الخاص بيها لحد ما توصل للبرنامج، ودي اسمها <span class="t">De-encapsulation</span>.</p>
</div>
<div class="cols">
<div class="cl"><div class="ct">Encapsulation</div><div class="fl"><div class="fb l7">Application</div><div class="fa">↓</div><div class="fb l4">Transport</div><div class="fa">↓</div><div class="fb l3">Internet</div><div class="fa">↓</div><div class="fb l2">Network Access</div></div></div>
<div class="cl"><div class="ct">De-encapsulation</div><div class="fl"><div class="fb l7">Application</div><div class="fa">↑</div><div class="fb l4">Transport</div><div class="fa">↑</div><div class="fb l3">Internet</div><div class="fa">↑</div><div class="fb l2">Network Access</div></div></div>
</div>
<h2 class="sec">الخلاصة</h2>
<div class="box green">
<p>في السيشن دي فهمنا:</p>
<ul>
<li>يعني إيه <span class="t">TCP/IP Model</span> وليه هو المعيار الأساسي للإنترنت.</li>
<li>مكونات الـ 4 <span class="t">Layers</span>: <span class="t">Application, Transport, Internet, Network Access</span>.</li>
<li>المقارنة الدقيقة بينه وبين الـ <span class="t">OSI Model</span>.</li>
<li>الفرق بين <span class="t">Same-Layer</span> و <span class="t">Adjacent-Layer Interaction</span>.</li>
<li>خطوات الـ <span class="t">Encapsulation</span> والـ <span class="t">De-encapsulation</span> والـ <span class="t">PDUs</span> في كل طبقة.</li>
</ul>
</div>
<div class="box blue">
<p>بكده نكون قفلنا أساسيات الـ <span class="t">Networking Models</span> بالكامل، وجاهزين ندخل في تفاصيل الـ <span class="t">Ethernet</span> والـ <span class="t">Switching</span> في السيشنز الجاية.</p>
</div>
</div>
