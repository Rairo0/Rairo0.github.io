---
title: "008-CCNA: Duplex, CSMA/CD, DNS, ARP & ICMP"
date: 2025-10-01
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
.ccna .box .ttl{font-weight:800;font-size:1.12em;margin-bottom:6px}
.ccna .box p{margin:6px 0}
.ccna p{margin:8px 0}
.ccna ul{margin:6px 0;padding-right:22px;padding-left:0}
.ccna li{margin:4px 0}
.ccna .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .grid .box{margin:0}
.ccna .t{direction:ltr;unicode-bidi:isolate;display:inline-block;padding:0 8px;margin:0 2px;border-radius:6px;font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:rgba(148,163,184,.18);border:1px solid rgba(148,163,184,.28)}
.ccna .no{direction:ltr;display:inline-block;padding:2px 16px;margin:0 0 8px;border-radius:999px;font-weight:800;letter-spacing:.12em;border:1px solid rgba(96,165,250,.6);background:rgba(96,165,250,.15)}
.ccna .line{direction:ltr;text-align:left;unicode-bidi:isolate;padding:10px 16px;margin:8px 0;border-radius:10px;border:1px solid rgba(var(--c),.4);border-left:5px solid rgb(var(--c));background:rgba(var(--c),.08);font-family:ui-monospace,Consolas,monospace;font-weight:700}
.ccna .step{display:flex;gap:12px;align-items:flex-start;margin:12px 0}
.ccna .step>div:last-child{flex:1}
.ccna .num{flex:0 0 34px;height:34px;line-height:34px;text-align:center;border-radius:50%;font-weight:800;color:#fff;background:rgb(var(--c))}
.ccna .nd{flex:0 0 auto;min-width:84px;padding:8px 14px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .nd small{display:block;font-weight:400;font-size:.8em}
.ccna .nd.off{opacity:.3}
.ccna .wl{display:flex;flex-direction:column;align-items:center;flex:1 1 110px;min-width:110px;margin:0 8px;font-size:.8em;text-align:center}
.ccna .wire{position:relative;flex:1 1 60px;min-width:60px;height:2px;margin:0 8px;background:rgb(var(--c))}
.ccna .wl .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
.ccna .wire.r::after{content:"";position:absolute;right:-2px;top:-5px;border-left:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .wire.l::before{content:"";position:absolute;left:-2px;top:-5px;border-right:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .wire.off{opacity:.25}
.ccna .rc{display:flex;flex-direction:column;gap:10px;margin:0 6px}
.ccna .rr{display:flex;align-items:center}
.ccna .rr .wire{flex:0 0 70px;min-width:70px}
.ccna .rr .nd{min-width:70px}
.ccna .dom{position:relative;display:flex;align-items:center;padding:30px 16px 14px;border:2px dashed rgba(var(--c),.7);border-radius:14px}
.ccna .dom .dl{position:absolute;top:6px;left:14px;font-size:.8em;font-weight:800;color:rgb(var(--c))}
.ccna .fl{direction:ltr;display:flex;flex-direction:column;align-items:center;margin:14px 0}
.ccna .fb{min-width:240px;padding:8px 18px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .fa{opacity:.75;line-height:1.3;font-size:1.15em}
.ccna .seq{direction:ltr;max-width:540px;margin:18px auto;padding:14px;border-radius:12px;border:1px dashed rgba(148,163,184,.5);background:rgba(148,163,184,.05)}
.ccna .seq .who{display:flex;justify-content:space-between}
.ccna .seq .who .nd{width:120px;min-width:0}
.ccna .seq .lines{margin:0 60px;border-left:2px dashed rgba(148,163,184,.6);border-right:2px dashed rgba(148,163,184,.6)}
.ccna .seq .msg{display:flex;flex-direction:column;align-items:center;padding:14px 0 6px;font-weight:700;font-size:.9em;text-align:center}
.ccna .seq .msg .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
</style>
<div class="ccna" dir="rtl">
<div class="no">008</div>
<div class="box blue">
<p>سيشن النهارده هنقفل بيها <span class="t">Module 1 (Network Fundamentals)</span> بموضوعين في غاية الأهمية:</p>
<ul>
<li>1. الفرق بين <span class="t">Half-Duplex</span> و <span class="t">Full-Duplex</span> في شبكات الـ <span class="t">Ethernet</span>، وإزاي خوارزمية <span class="t">CSMA/CD</span> بتتعامل مع التصادم (<span class="t">Collisions</span>).</li>
<li>2. أهم 3 بروتوكولات أساسية بتشتغل في الخلفية عشان الشبكة تشتغل بسلاسة: <span class="t">DNS</span> و <span class="t">ARP</span> و <span class="t">ICMP (Ping)</span>.</li>
</ul>
</div>
<p>يلا بينا نبدأ.</p>
<h2 class="sec">أولاً: <span class="t">Half-Duplex vs. Full-Duplex</span> في شبكات الـ <span class="t">Ethernet</span></h2>
<div class="box gray">
<p>في سيشن رقم 4 عرفنا معنى <span class="t">Half-Duplex</span> و <span class="t">Full-Duplex</span> بشكل عام. النهارده هنطبقهم على أجهزة الشبكة الحقيقية:</p>
</div>
<h3 class="s3">1. <span class="t">Half-Duplex</span> (مع الـ <span class="t">LAN Hubs</span> — <span class="t">Ethernet Shared Media</span>)</h3>
<div class="box red">
<ul>
<li>زمان قبل اختراع الـ <span class="t">Switches</span>، الشبكات كانت بتستخدم جهاز اسمه <span class="t">Hub</span>.</li>
<li>الـ <span class="t">Hub</span> بيشتغل في <span class="t">Layer 1</span>؛ لما بتجيله إشارة كهربائية على بورت، بيكررها ويبعتها لكل البورتات التانية في نفس الوقت.</li>
<li>المشكلة هنا: لو جهازين بعتوا بيانات في نفس اللحظة، الإشارات بتخبط في بعض ويحصل <span class="t">Collision</span> (تصادم) والبيانات بتبوظ.</li>
<li>عشان كده، أي بورت متوصل بـ <span class="t">Hub</span> لازم يشتغل <span class="t">Half-Duplex</span> (يعني يبعت أو يستقبل، مينفعش الاتنين في نفس اللحظة)، وكل الأجهزة المتوصلة على الـ <span class="t">Hub</span> بتكون في <span class="t">Collision Domain</span> واحد مشترك.</li>
</ul>
</div>
<div class="dg red"><div class="dom"><span class="dl">Collision Domain</span><div class="rc"><div class="rr"><div class="nd">PC1</div><div class="wire r"></div></div><div class="rr"><div class="nd">PC2</div><div class="wire r"></div></div></div><div class="nd amber">Hub<small>Layer 1</small></div><div class="rc"><div class="rr green"><div class="wire r"></div><div class="nd">PC3</div></div><div class="rr green"><div class="wire r"></div><div class="nd">PC4</div></div></div></div></div>
<h3 class="s3">2. <span class="t">Full-Duplex</span> (مع الـ <span class="t">Switches</span> — <span class="t">Ethernet Point-to-Point</span>)</h3>
<div class="box green">
<ul>
<li>في الشبكات الحديثة بنستخدم <span class="t">Switches</span> (<span class="t">Layer 2</span>).</li>
<li>السويتش ذكي، بيبعت الـ <span class="t">Frame</span> لبورت الجهاز المستهدف بس، وكمان كابل الـ <span class="t">UTP</span> فيه أسلاك منفصلة للإرسال وأسلاك منفصلة للاستقبال.</li>
<li>النتيجة إن الجهاز والسويتش يقدروا يبعتوا ويستقبلوا في نفس اللحظة (<span class="t">Full-Duplex</span>)، ومفيش أي احتمالية لحدوث <span class="t">Collisions</span> نهائيًا!</li>
</ul>
</div>
<div class="dg green"><div class="nd">PC1</div><div class="wl"><span>Full-Duplex</span><div class="wire r"></div><div class="wire l"></div></div><div class="nd amber">Switch<small>Layer 2</small></div><div class="wl"><span>Full-Duplex</span><div class="wire r"></div><div class="wire l"></div></div><div class="nd">PC2</div></div>
<h2 class="sec">ثانياً: خوارزمية <span class="t">CSMA/CD</span></h2>
<div class="box blue">
<p>طب لو عندنا شبكة قديمة شغالة <span class="t">Half-Duplex</span>، إزاي الأجهزة بتنظم الدور بينها وتحل مشكلة الـ <span class="t">Collisions</span>؟</p>
<p>بتستخدم خوارزمية اسمها <span class="t">CSMA/CD</span> — اختصار لـ:</p>
<p><span class="t">Carrier Sense Multiple Access with Collision Detection</span></p>
</div>
<p>بتشتغل في 4 خطوات بسيطة:</p>
<div class="box blue">
<div class="step"><div class="num">1</div><div><span class="t">Carrier Sense (الاستماع):</span> الجهاز اللي عايز يبعت يتصنّت على السلك الأول؛ لو لقى حد بيبعت يستنى.</div></div>
</div>
<div class="box green">
<div class="step"><div class="num">2</div><div><span class="t">Transmit (الإرسال):</span> أول ما السلك يفضى، الجهاز يبدأ يبعت الـ <span class="t">Frame</span>.</div></div>
</div>
<div class="box red">
<div class="step"><div class="num">3</div><div><span class="t">Collision Detection (اكتشاف التصادم):</span> أثناء الإرسال الجهاز بيفضل مراقب السلك؛ لو حصل تصادم (مثلاً جهازين بدأوا في نفس اللحظة بالظبط)، الأجهزة المتصادمة بتبعت إشارة تحذير اسمها <span class="t">Jam Signal</span> عشان الكل يعرف إن حصل تصادم.</div></div>
</div>
<div class="box amber">
<div class="step"><div class="num">4</div><div><span class="t">Random Backoff (الانتظار العشوائي):</span> كل جهاز بيختار وقت عشوائي (<span class="t">Random Timer</span>) يستناه قبل ما يحاول يبعت من أول وجديد، عشان ميخبطوش في بعض تاني!</div></div>
</div>
<div class="fl"><div class="fb blue">Carrier Sense</div><div class="fa">↓</div><div class="fb green">Transmit</div><div class="fa">↓</div><div class="fb red">Collision Detection</div><div class="fa">↓</div><div class="fb red">Jam Signal</div><div class="fa">↓</div><div class="fb amber">Random Backoff</div><div class="fa">↺ من أول وجديد</div></div>
<h2 class="sec">ثالثاً: البروتوكولات الأساسية في الشبكة (<span class="t">DNS, ARP, ICMP</span>)</h2>
<div class="box gray">
<p>تخيل إنك فتحت المتصفح على جهازك وكتبت <span class="t">www.google.com</span>. إيه اللي بيحصل في الخلفية قبل ما الصفحة تفتح؟</p>
</div>
<div class="dg purple"><div class="nd">Hostname<small>www.google.com</small></div><div class="wl"><span>DNS</span><div class="wire r"></div></div><div class="nd">IP Address</div><div class="wl"><span>ARP</span><div class="wire r"></div></div><div class="nd">MAC Address</div></div>
<h3 class="s3">1. بروتوكول <span class="t">DNS (Domain Name System)</span></h3>
<div class="box blue">
<ul>
<li>البشر بيحفظوا الأسماء (<span class="t">google.com</span>)، لكن الأجهزة والراوترات مبتفهمش غير <span class="t">IP Addresses</span>.</li>
<li>وظيفة الـ <span class="t">DNS</span> هي ترجمة اسم الموقع (<span class="t">Hostname</span>) إلى الـ <span class="t">IP Address</span> المقابل ليه.</li>
<li>جهازك بيبعت <span class="t">DNS Query</span> (على <span class="t">Port 53</span>) لـ <span class="t">DNS Server</span>، والسيرفر يرد عليه بـ <span class="t">DNS Reply</span> فيه الـ <span class="t">IP</span> بتاع الموقع.</li>
</ul>
</div>
<div class="seq"><div class="who"><div class="nd">PC</div><div class="nd">DNS Server</div></div><div class="lines"><div class="msg blue"><span>DNS Query (Port 53)</span><div class="wire r"></div></div><div class="msg green"><span>DNS Reply (IP)</span><div class="wire l"></div></div></div></div>
<h3 class="s3">2. بروتوكول <span class="t">ARP (Address Resolution Protocol)</span></h3>
<div class="box blue">
<ul>
<li>دلوقتي جهازك عرف الـ <span class="t">IP</span>، وعايز يبعت الـ <span class="t">Packet</span> جوه شبكة <span class="t">Ethernet</span> محلية (مثلاً للـ <span class="t">Default Gateway / Router</span>).</li>
<li>عشان يبني الـ <span class="t">Ethernet Frame</span>، محتاج الـ <span class="t">Destination MAC Address</span> بتاع الراوتر، لكنه ميعرفش غير الـ <span class="t">IP</span> بتاعه!</li>
<li>هنا بيجي دور <span class="t">ARP</span> اللي بيحول <span class="t">IP Address</span> إلى <span class="t">MAC Address</span>:</li>
</ul>
</div>
<div class="box amber">
<div class="step"><div class="num">1</div><div>جهازك بيبعت رسالة <span class="t">ARP Request</span> كـ <span class="t">Broadcast</span> (<span class="t">FF:FF:FF:FF:FF:FF</span>) لكل الشبكة: <i>"يا جماعة، مين معاه الـ IP ده؟ يبعتلي الـ MAC بتاعه"</i>.</div></div>
</div>
<div class="dg amber"><div class="nd">PC</div><div class="rc"><div class="rr"><div class="wire r"></div><div class="nd">D1</div></div><div class="rr"><div class="wire r"></div><div class="nd">D2</div></div><div class="rr"><div class="wire r"></div><div class="nd green">IP Owner</div></div><div class="rr"><div class="wire r"></div><div class="nd">D4</div></div></div></div>
<div class="line amber">ARP Request → Broadcast → FF:FF:FF:FF:FF:FF</div>
<div class="box green">
<div class="step"><div class="num">2</div><div>الجهاز صاحب الـ <span class="t">IP</span> ده بس هو اللي بيرد برسالة <span class="t">ARP Reply</span> كـ <span class="t">Unicast</span> فيها الـ <span class="t">MAC Address</span> بتاعه.</div></div>
</div>
<div class="dg green"><div class="nd">PC</div><div class="rc"><div class="rr"><div class="wire l off"></div><div class="nd off">D1</div></div><div class="rr"><div class="wire l off"></div><div class="nd off">D2</div></div><div class="rr"><div class="wire l"></div><div class="nd">IP Owner</div></div><div class="rr"><div class="wire l off"></div><div class="nd off">D4</div></div></div></div>
<div class="line green">ARP Reply → Unicast</div>
<div class="box purple">
<div class="step"><div class="num">3</div><div>جهازك بيحفظ النتيجة في جدول عنده اسمه <span class="t">ARP Cache</span> (وتقدر تشوفه بأمر <span class="t">arp -a</span>) عشان ميعملش <span class="t">Broadcast</span> كل شوية.</div></div>
</div>
<div class="seq"><div class="who"><div class="nd">PC</div><div class="nd">IP Owner</div></div><div class="lines"><div class="msg amber"><span>ARP Request (Broadcast)</span><div class="wire r"></div></div><div class="msg green"><span>ARP Reply (Unicast)</span><div class="wire l"></div></div></div></div>
<h3 class="s3">3. بروتوكول <span class="t">ICMP</span> وأمر <span class="t">Ping</span></h3>
<div class="box blue">
<ul>
<li>بعد ما تبني الشبكة، إزاي تتأكد إن جهازين قادرين يوصلوا لبعض على مستوى <span class="t">Layer 1 و Layer 2 و Layer 3</span> من غير ما تعتمد على أي برنامج؟</li>
<li>بنستخدم أمر <span class="t">ping</span>، واللي بيشتغل ببروتوكول اسمه <span class="t">ICMP (Internet Control Message Protocol)</span>:</li>
</ul>
</div>
<div class="box purple">
<ul>
<li>جهازك بيبعت رسالة <span class="t">ICMP Echo Request</span> للـ <span class="t">IP</span> المستهدف.</li>
<li>لو المسار سليم والجهاز شغال، بيرد عليك برسالة <span class="t">ICMP Echo Reply</span>.</li>
<li>وده أول أمر بنستخدمه في الـ <span class="t">Troubleshooting</span> عشان نختبر الاتصال.</li>
</ul>
</div>
<div class="seq"><div class="who"><div class="nd">PC</div><div class="nd">Target</div></div><div class="lines"><div class="msg blue"><span>ICMP Echo Request</span><div class="wire r"></div></div><div class="msg green"><span>ICMP Echo Reply</span><div class="wire l"></div></div></div></div>
<h2 class="sec">الخلاصة</h2>
<div class="box green">
<p>في السيشن دي عرفنا:</p>
<ul>
<li>الفرق بين <span class="t">Half-Duplex</span> (مع <span class="t">Hubs</span> و <span class="t">Shared Media</span>) و <span class="t">Full-Duplex</span> (مع <span class="t">Switches</span> و <span class="t">Point-to-Point</span>).</li>
<li>خطوات عمل <span class="t">CSMA/CD</span> لتفادي وحل التصادمات.</li>
<li>دور <span class="t">DNS</span> (تحويل الاسم لـ <span class="t">IP</span>)، و <span class="t">ARP</span> (تحويل الـ <span class="t">IP</span> لـ <span class="t">MAC</span> عبر <span class="t">Broadcast Request</span> و <span class="t">Unicast Reply</span>)، و <span class="t">ICMP / Ping</span> لاختبار الاتصال.</li>
</ul>
</div>
<div class="box blue">
<p>وبكده نكون خلصنا <span class="t">Module 1 (Network Fundamentals)</span> بالكامل!</p>
<p>من السيشن الجاية هنبدأ <span class="t">Module 2</span> وندخل على الـ <span class="t">Cisco IOS CLI</span> ونبدأ نشتغل عملي على الـ <span class="t">Switches</span>.</p>
</div>
<p>شكرًا ليكم، وأشوفكم على خير في السيشن الجاية.</p>
</div>
