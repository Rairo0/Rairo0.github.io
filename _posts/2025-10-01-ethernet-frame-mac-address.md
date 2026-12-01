---
title: "CCNA: Ethernet Frame & MAC Address"
date: 2025-10-01
categories: [Networking, CCNA]
tags: [CCNA, Networking, Ethernet, Frame, MAC, OUI, FCS]
image: /assets/img/posts/ccna/ethernet-mac.jpeg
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
.ccna .cols{direction:ltr;display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .cols .box{direction:rtl;text-align:right;margin:0}
.ccna .t{direction:ltr;unicode-bidi:isolate;display:inline-block;padding:0 8px;margin:0 2px;border-radius:6px;font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:rgba(148,163,184,.18);border:1px solid rgba(148,163,184,.28)}
.ccna .big{direction:ltr;text-align:center;font-size:1.6em;font-weight:800;font-family:ui-monospace,Consolas,monospace;margin:4px 0}
.ccna .line{direction:ltr;text-align:left;unicode-bidi:isolate;padding:10px 16px;margin:8px 0;border-radius:10px;border:1px solid rgba(var(--c),.4);border-left:5px solid rgb(var(--c));background:rgba(var(--c),.08);font-family:ui-monospace,Consolas,monospace;font-weight:700}
.ccna .nd{flex:0 0 auto;min-width:84px;padding:8px 14px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .nd small{display:block;font-weight:400;font-size:.8em}
.ccna .nd.off{opacity:.3}
.ccna .wl{display:flex;flex-direction:column;align-items:center;flex:1 1 110px;min-width:110px;margin:0 8px;font-size:.8em;text-align:center}
.ccna .wire{position:relative;flex:1 1 60px;min-width:60px;height:2px;margin:0 8px;background:rgb(var(--c))}
.ccna .wl .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
.ccna .wire.r::after{content:"";position:absolute;right:-2px;top:-5px;border-left:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .wire.l::before{content:"";position:absolute;left:-2px;top:-5px;border-right:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .wire.off{opacity:.25}
.ccna .mini{margin-top:10px;padding:2px 10px;border-radius:6px;border:1px solid rgba(var(--c),.6);background:rgba(var(--c),.12);font-weight:700}
.ccna .rc{display:flex;flex-direction:column;gap:10px;margin-left:6px}
.ccna .rr{display:flex;align-items:center}
.ccna .rr .wire{flex:0 0 80px;min-width:80px}
.ccna .rr .nd{min-width:70px}
.ccna .frm{direction:ltr;margin:18px 0;overflow-x:auto}
.ccna .frm .fr1,.ccna .frm .fr2{display:flex;min-width:720px}
.ccna .frm .fr1>div{padding:12px 6px;text-align:center;font-weight:700;font-size:.85em;border:1px solid rgba(var(--c),.75);background:rgba(var(--c),.18)}
.ccna .frm .fr1>div small{display:block;font-weight:400}
.ccna .frm .fr2>div{margin-top:8px;padding-top:4px;text-align:center;font-weight:800;font-size:.85em;border-top:3px solid rgb(var(--c))}
.ccna .strip{direction:ltr;display:flex;flex-wrap:wrap;margin:18px 0;border-radius:10px;overflow:hidden;border:1px solid rgba(148,163,184,.5)}
.ccna .strip>div{flex:1 1 140px;padding:12px 10px;text-align:center;font-weight:700;border-left:1px solid rgba(148,163,184,.5);background:rgba(var(--c,96,165,250),.18)}
.ccna .strip>div small{display:block;font-weight:400;font-size:.8em}
.ccna .strip>div .mono{display:block;font-family:ui-monospace,Consolas,monospace;font-size:1.05em;margin-top:4px}
.ccna .tbl{overflow-x:auto;margin:16px 0}
.ccna table.osi{direction:ltr;width:100%;min-width:420px;border-collapse:collapse}
.ccna table.osi th,.ccna table.osi td{padding:10px 14px;border:1px solid rgba(148,163,184,.3);text-align:left}
.ccna table.osi th{background:rgba(96,165,250,.2)}
.ccna table.osi tr{background:rgba(var(--c,148,163,184),.1)}
.ccna table.osi td:first-child{background:rgba(var(--c,148,163,184),.3);font-weight:800}
.ccna table.osi td.mono{font-family:ui-monospace,Consolas,monospace;font-weight:700}
</style>
<div class="ccna" dir="rtl">
<div class="box blue">
<p>النهارده هننزل لـ <span class="t">Layer 2 (Data Link Layer)</span> في الشبكات المحلية (<span class="t">LANs</span>)، وهنتكلم عن موضوعين أساسيين كل شغل الـ <span class="t">Switching</span> مبني عليهم:</p>
<ul>
<li>1. مكونات وشكل الـ <span class="t">Ethernet Frame</span> (<span class="t">Header, Payload, FCS</span>).</li>
<li>2. بنية الـ <span class="t">MAC Address</span> (<span class="t">OUI, Unicast, Broadcast, Multicast</span>).</li>
</ul>
</div>
<p>يلا بينا نبدأ.</p>
<h2 class="sec">أولاً: ثبات الـ <span class="t">Ethernet Frame</span> رغم اختلاف الكابلات</h2>
<div class="box gray">
<p>في السيشنات اللي فاتت عرفنا إن الـ <span class="t">Ethernet</span> على مستوى <span class="t">Layer 1 (Physical)</span> ليه سرعات وكابلات مختلفة جدًا: كابلات نحاس <span class="t">UTP</span> بسرعة <span class="t">100 Mbps</span> أو <span class="t">1 Gbps</span>، وكابلات <span class="t">Fiber</span> بسرعة <span class="t">10 Gbps</span> وأكتر.</p>
<p>لكن الميزة العظيمة في الـ <span class="t">Ethernet (IEEE 802.3)</span> إن مهما اختلف نوع الكابل أو السرعة، شكل الـ <span class="t">Frame</span> في <span class="t">Layer 2</span> بيفضل واحد وثابت!</p>
</div>
<div class="box blue">
<p>يعني لو <span class="t">PC1</span> بعت <span class="t">Frame</span> على كابل <span class="t">UTP</span> بسرعة <span class="t">100 Mbps</span>، وراحت للسويتش، والسويتش بعتها للسويتش التاني على كابل <span class="t">Fiber</span> بسرعة <span class="t">10 Gbps</span>، شكل الـ <span class="t">Ethernet Header</span> والـ <span class="t">Trailer</span> مبيتغيرش.</p>
</div>
<div class="dg blue"><div class="nd">PC1</div><div class="wl"><span>UTP — 100 Mbps</span><div class="wire r"></div><div class="mini">Header | Data | Trailer</div></div><div class="nd">Switch</div><div class="wl"><span>Fiber — 10 Gbps</span><div class="wire r"></div><div class="mini">Header | Data | Trailer</div></div><div class="nd">Switch</div></div>
<h2 class="sec">ثانياً: مكونات الـ <span class="t">Ethernet Frame (IEEE 802.3)</span></h2>
<div class="box blue">
<p>لما البيانات بتنزل من <span class="t">Layer 3</span> (<span class="t">IP Packet</span>) لـ <span class="t">Layer 2</span>، الـ <span class="t">Ethernet</span> بيغلفها في <span class="t">Frame</span> بيتكون من 3 أجزاء رئيسية: <span class="t">Header</span> في الأول، <span class="t">Payload (Data)</span> في النص، و <span class="t">Trailer</span> في الآخر.</p>
</div>
<div class="frm"><div class="fr1"><div class="gray" style="flex:1.4">Preamble<small>7 Bytes</small></div><div class="gray" style="flex:1">SFD<small>1 Byte</small></div><div class="blue" style="flex:1.5">Destination MAC<small>6 Bytes</small></div><div class="blue" style="flex:1.5">Source MAC<small>6 Bytes</small></div><div class="blue" style="flex:1.2">Type<small>2 Bytes</small></div><div class="green" style="flex:3">Data &amp; Pad<small>46 - 1500 Bytes</small></div><div class="red" style="flex:1.2">FCS<small>4 Bytes</small></div></div><div class="fr2"><div class="gray" style="flex:2.4;border-top-color:transparent">&nbsp;</div><div class="blue" style="flex:4.2">Header</div><div class="green" style="flex:3">Payload (Data)</div><div class="red" style="flex:1.2">Trailer</div></div></div>
<p>خلينا ناخدهم خانة خانة بالترتيب:</p>
<div class="box gray">
<div class="ttl">1. <span class="t">Preamble (7 Bytes)</span>:</div>
<ul>
<li>عبارة عن نمط ثابت من الأصفار والوحايد (<span class="t">10101010...</span>).</li>
<li>فايدته إنه ينبّه كارت الشبكة المستقبل (<span class="t">NIC</span>) إن فيه <span class="t">Frame</span> جاية في الطريق، ويظبط التزامن (<span class="t">Synchronization</span>) بين المرسل والمستقبل.</li>
</ul>
</div>
<div class="box gray">
<div class="ttl">2. <span class="t">SFD — Start Frame Delimiter (1 Byte)</span>:</div>
<ul>
<li>بايت واحد بيقول للمستقبل: "خلاص التزامن خلص، والبايت اللي جاي بعدي مباشرة هو بداية الـ <span class="t">Destination MAC Address</span>".</li>
</ul>
</div>
<div class="box blue">
<div class="ttl">3. <span class="t">Destination MAC Address (6 Bytes)</span>:</div>
<ul>
<li>عنوان الجهاز المستهدف اللي المفروض يستلم الـ <span class="t">Frame</span> دي.</li>
</ul>
</div>
<div class="box blue">
<div class="ttl">4. <span class="t">Source MAC Address (6 Bytes)</span>:</div>
<ul>
<li>عنوان الجهاز المرسل اللي بعت الـ <span class="t">Frame</span>.</li>
</ul>
</div>
<div class="box blue">
<div class="ttl">5. <span class="t">Type</span> أو <span class="t">EtherType (2 Bytes)</span>:</div>
<ul>
<li>خانة مهمة جدًا! بتقول للجهاز المستقبل إيه نوع البروتوكول اللي مستخبي جوه الـ <span class="t">Data</span> (في <span class="t">Layer 3</span>).</li>
<li>أشهر القيم اللي لازم نعرفها:</li>
</ul>
<ul>
<li><span class="t">0x0800</span> → معناها إن جوه الـ <span class="t">Frame</span> فيه <span class="t">IPv4 Packet</span>.</li>
<li><span class="t">0x86DD</span> → معناها إن جوه الـ <span class="t">Frame</span> فيه <span class="t">IPv6 Packet</span>.</li>
<li><span class="t">0x0806</span> → معناها إن الرسالة دي <span class="t">ARP</span>.</li>
</ul>
</div>
<div class="box green">
<div class="ttl">6. <span class="t">Data &amp; Pad — Payload</span> (من 46 إلى 1500 <span class="t">Bytes</span>):</div>
<ul>
<li>دي البيانات الفعلية اللي جاية من <span class="t">Layer 3</span> (غالبًا <span class="t">IP Packet</span>).</li>
<li>أقل حجم مسموح بيه هنا هو <span class="t">46 Byte</span>؛ لو البيانات أصغر من كده، المرسل بيزود أصفار اسمها <span class="t">Padding</span> عشان يكمل الـ 46 بايت.</li>
<li>وأكبر حجم مسموح بيه هو <span class="t">1500 Byte</span>، وده اللي بنسميه <span class="t">MTU (Maximum Transmission Unit)</span>.</li>
</ul>
</div>
<div class="grid">
<div class="box green">
<div class="ttl">Minimum</div>
<div class="strip green"><div>Data</div><div class="gray">Padding</div></div>
<div class="big">46 Bytes</div>
</div>
<div class="box green">
<div class="ttl">Maximum</div>
<div class="strip green"><div>Data<small>MTU</small></div></div>
<div class="big">1500 Bytes</div>
</div>
</div>
<div class="box red">
<div class="ttl">7. <span class="t">FCS — Frame Check Sequence (4 Bytes)</span>:</div>
<ul>
<li>ده الـ <span class="t">Trailer</span> الوحيد في آخر الـ <span class="t">Frame</span>، ومسؤول عن <span class="t">Error Detection</span> (اكتشاف الأخطاء).</li>
<li>الجهاز المرسل بيعمل معادلة رياضية اسمها <span class="t">CRC-32</span> على محتوى الـ <span class="t">Frame</span> ويحط الناتج في الـ <span class="t">FCS</span>.</li>
<li>الجهاز المستقبل بيعيد نفس الحساب؛ لو الرقمين طلعوا زي بعض يبقى الـ <span class="t">Frame</span> سليمة، ولو اختلفوا يبقى حصل تلف أو تداخل في السلك، فالمستقبل بيرفض الـ <span class="t">Frame</span> ويمسحها فورًا (<span class="t">Discard</span>).</li>
</ul>
</div>
<div class="dg red"><div class="nd">Sender<small>CRC-32</small></div><div class="wl"><span>Frame + FCS</span><div class="wire r"></div></div><div class="nd">Receiver<small>CRC-32</small></div><div class="wire r"></div><div class="rc"><div class="rr"><div class="nd green">Same<small>Frame OK</small></div></div><div class="rr"><div class="nd red">Different<small>Discard</small></div></div></div></div>
<div class="box amber">
<p><b>ملحوظة امتحان مهمة:</b> الـ <span class="t">Ethernet</span> بيعمل <span class="t">Error Detection</span> فقط، مش <span class="t">Error Recovery</span>! يعني بيمسح الـ <span class="t">Frame</span> البايظة ومش بيطلب إعادة إرسالها؛ اللي بيعمل إعادة الإرسال هو بروتوكول <span class="t">TCP</span> في <span class="t">Layer 4</span>.</p>
</div>
<div class="cols">
<div class="box blue"><div class="ttl">Layer 2 — Ethernet</div><p><span class="t">Error Detection</span></p><p><span class="t">Discard</span></p></div>
<div class="box green"><div class="ttl">Layer 4 — TCP</div><p><span class="t">Error Recovery</span></p><p>إعادة الإرسال</p></div>
</div>
<h2 class="sec">ثالثاً: بنية الـ <span class="t">MAC Address</span></h2>
<div class="box blue">
<p>كلمة <span class="t">MAC</span> اختصار لـ <span class="t">Media Access Control</span>.</p>
<p>الـ <span class="t">MAC Address</span> هو عنوان فيزيائي (<span class="t">Physical / Hardware Address</span>) محروق جوه شريحة الـ <span class="t">ROM</span> في كل كارت شبكة (<span class="t">NIC</span>) وقت التصنيع، وعشان كده بنسميه <span class="t">BIA (Burned-In Address)</span>.</p>
</div>
<div class="box purple">
<ul>
<li><b>طوله:</b> <span class="t">48 Bit</span> (يعني <span class="t">6 Bytes</span>)، وبنكتبه بصيغة 12 رقم <span class="t">Hexadecimal</span>.</li>
<li><b>أشكال كتابته:</b></li>
</ul>
</div>
<div class="box gray">
<ul>
<li>في أجهزة <span class="t">Cisco</span> بيتكتب كل 4 أرقام بينهم نقطة: <span class="t">0000.0C12.3456</span></li>
<li>في <span class="t">Windows</span> بيتكتب بشرطة: <span class="t">00-00-0C-12-34-56</span></li>
<li>في <span class="t">Linux / macOS</span> بيتكتب بنقطتين: <span class="t">00:00:0C:12:34:56</span></li>
</ul>
</div>
<h3 class="s3">إزاي الـ <span class="t">MAC Address</span> بيكون فريد على مستوى العالم؟</h3>
<p>منظمة <span class="t">IEEE</span> قسمت الـ 48 <span class="t">Bit</span> لنصين (24 <span class="t">Bit</span> + 24 <span class="t">Bit</span>):</p>
<div class="strip"><div class="purple">OUI<small>24 Bit / 3 Bytes</small><span class="mono">00-00-0C</span></div><div class="green">Vendor Assigned<small>24 Bit / 3 Bytes</small><span class="mono">12-34-56</span></div></div>
<div class="grid">
<div class="box purple">
<div class="ttl">1. النص الأول (أول 24 <span class="t">Bit</span> / 3 <span class="t">Bytes</span>): الـ <span class="t">OUI</span></div>
<ul>
<li>اختصار <span class="t">Organizationally Unique Identifier</span>.</li>
<li>ده كود بتديه منظمة <span class="t">IEEE</span> لكل شركة مصنعة (زي <span class="t">Cisco</span> أو <span class="t">Intel</span> أو <span class="t">Dell</span>) عشان يميز منتجاتها.</li>
</ul>
</div>
<div class="box green">
<div class="ttl">2. النص التاني (آخر 24 <span class="t">Bit</span> / 3 <span class="t">Bytes</span>): <span class="t">Vendor Assigned</span></div>
<ul>
<li>ده رقم تسلسلي بتحطه الشركة المصنعة نفسها لكل كارت شبكة بتنتجه، بشرط متكرروش أبدًا مع نفس الـ <span class="t">OUI</span>.</li>
<li>النتيجة إن مستحيل تلاقي كارتين شبكة في العالم ليهم نفس الـ <span class="t">MAC Address</span> الأصلي.</li>
</ul>
</div>
</div>
<h2 class="sec">رابعاً: أنواع عناوين الـ <span class="t">MAC</span> (<span class="t">Unicast, Broadcast, Multicast</span>)</h2>
<p>في شبكات الـ <span class="t">Ethernet</span> عندنا 3 أنواع من عناوين الـ <span class="t">MAC</span>:</p>
<div class="box blue">
<div class="ttl">1. <span class="t">Unicast MAC Address (One-to-One)</span>:</div>
<ul>
<li>عنوان بيمثل كارت شبكة واحد محدد على الشبكة (الـ <span class="t">BIA</span> بتاعه).</li>
<li>لما تبعت لـ <span class="t">Unicast MAC</span>، السويتش بيوصل الـ <span class="t">Frame</span> للجهاز ده بس.</li>
</ul>
</div>
<div class="dg blue"><div class="nd">Sender</div><div class="rc"><div class="rr"><div class="wire r off"></div><div class="nd off">D1</div></div><div class="rr"><div class="wire r"></div><div class="nd">D2</div></div><div class="rr"><div class="wire r off"></div><div class="nd off">D3</div></div><div class="rr"><div class="wire r off"></div><div class="nd off">D4</div></div></div></div>
<div class="box amber">
<div class="ttl">2. <span class="t">Broadcast MAC Address (One-to-All)</span>:</div>
<ul>
<li>عنوان محجوز معناه "كل الأجهزة اللي معايا في نفس الشبكة المحلية (<span class="t">Broadcast Domain</span>)".</li>
<li>قيمته دايمًا كل الوحايد في الـ <span class="t">Binary</span>، يعني بالـ <span class="t">Hex</span> بيكون: <span class="t">FF:FF:FF:FF:FF:FF</span> (أو <span class="t">FFFF.FFFF.FFFF</span>).</li>
<li>بنشوفه كتير في رسائل <span class="t">ARP Request</span> و <span class="t">DHCP Discover</span>.</li>
</ul>
</div>
<div class="dg amber"><div class="nd">Sender</div><div class="rc"><div class="rr"><div class="wire r"></div><div class="nd">D1</div></div><div class="rr"><div class="wire r"></div><div class="nd">D2</div></div><div class="rr"><div class="wire r"></div><div class="nd">D3</div></div><div class="rr"><div class="wire r"></div><div class="nd">D4</div></div></div></div>
<div class="line amber">FF:FF:FF:FF:FF:FF</div>
<div class="box purple">
<div class="ttl">3. <span class="t">Multicast MAC Address (One-to-Many)</span>:</div>
<ul>
<li>عنوان بيستهدف مجموعة معينة من الأجهزة المشتركة في خدمة أو بروتوكول معين (مش جهاز واحد ومش الكل).</li>
<li>عناوين الـ <span class="t">IPv4 Multicast MAC</span> بتبدأ دايمًا بـ <span class="t">01:00:5E</span> (زي الراوترات اللي شغالة <span class="t">OSPF</span> بتكلم بعض على <span class="t">01:00:5E:00:00:05</span>).</li>
</ul>
</div>
<div class="dg purple"><div class="nd">Sender</div><div class="rc"><div class="rr"><div class="wire r"></div><div class="nd">D1</div></div><div class="rr"><div class="wire r off"></div><div class="nd off">D2</div></div><div class="rr"><div class="wire r"></div><div class="nd">D3</div></div><div class="rr"><div class="wire r"></div><div class="nd">D4</div></div><div class="rr"><div class="wire r off"></div><div class="nd off">D5</div></div></div></div>
<div class="line purple">01:00:5E:00:00:05</div>
<div class="tbl"><table class="osi">
<thead><tr><th>Type</th><th>Pattern</th><th>Example</th></tr></thead>
<tbody>
<tr class="blue"><td>Unicast</td><td>One-to-One</td><td class="mono">0000.0C12.3456</td></tr>
<tr class="amber"><td>Broadcast</td><td>One-to-All</td><td class="mono">FF:FF:FF:FF:FF:FF</td></tr>
<tr class="purple"><td>Multicast</td><td>One-to-Many</td><td class="mono">01:00:5E...</td></tr>
</tbody>
</table></div>
<h2 class="sec">الخلاصة</h2>
<div class="box green">
<p>في السيشن دي عرفنا:</p>
<ul>
<li>إن الـ <span class="t">Ethernet Frame</span> بيتكون من <span class="t">Preamble</span> و <span class="t">SFD</span>، وبعدهم <span class="t">Header (Dest MAC, Src MAC, Type)</span>، وبعدهم <span class="t">Payload</span> (من 46 لـ 1500 <span class="t">Byte</span>)، وفي الآخر <span class="t">FCS (4 Bytes)</span> لاكتشاف الأخطاء.</li>
<li>إن الـ <span class="t">MAC Address</span> طوله 48 <span class="t">Bit</span> (12 رقم <span class="t">Hex</span>)، مقسوم نصين: 24 <span class="t">Bit</span> للـ <span class="t">OUI</span> (الشركة المصنعة) و 24 <span class="t">Bit</span> للـ <span class="t">Vendor Assigned</span>.</li>
<li>والفرق بين <span class="t">Unicast</span> (1-to-1)، و <span class="t">Broadcast</span> (<span class="t">FF:FF:FF:FF:FF:FF</span>)، و <span class="t">Multicast</span> (<span class="t">01:00:5E...</span>).</li>
</ul>

</div>
<div class="box blue">
<p>في السيشن الجاية هنكمل أساسيات الـ <span class="t">LAN</span> وهنتكلم عن <span class="t">Duplex &amp; CSMA/CD</span>، وكمان هنشرح بروتوكولات <span class="t">ARP</span> و <span class="t">DNS</span> و <span class="t">ICMP (Ping)</span>.</p>
</div>
</div>
