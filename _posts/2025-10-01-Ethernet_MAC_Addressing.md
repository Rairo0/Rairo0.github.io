---
title: "007-CCNA: Ethernet Frame Structure & MAC Addressing"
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
.ccna .pink{--c:236,72,153}
.ccna .cyan{--c:6,182,212}
.ccna .gray{--c:148,163,184}
.ccna .box .ttl{font-weight:800;font-size:1.12em;margin-bottom:6px}
.ccna .box p{margin:6px 0}
.ccna p{margin:8px 0}
.ccna ul{margin:6px 0;padding-right:22px;padding-left:0}
.ccna li{margin:4px 0}
.ccna .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .grid .box{margin:0}
.ccna .t{direction:ltr;unicode-bidi:isolate;display:inline-block;padding:0 8px;margin:0 2px;border-radius:6px;font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:rgba(148,163,184,.18);border:1px solid rgba(148,163,184,.28)}
.ccna .line{direction:ltr;text-align:left;unicode-bidi:isolate;padding:10px 16px;margin:8px 0;border-radius:10px;border:1px solid rgba(var(--c),.4);border-left:5px solid rgb(var(--c));background:rgba(var(--c),.08);font-family:ui-monospace,Consolas,monospace;font-weight:700}
.ccna .nd{flex:0 0 auto;min-width:96px;padding:8px 14px;text-align:center;border-radius:10px;font-weight:700;border:1px solid rgba(var(--c),.65);background:rgba(var(--c),.15)}
.ccna .nd small{display:block;font-weight:400;font-size:.8em;opacity:.9}
.ccna .nd.wide{min-width:155px}
.ccna .wl{display:flex;flex-direction:column;align-items:center;flex:1 1 90px;min-width:90px;margin:0 8px;font-size:.8em;text-align:center}
.ccna .wire{position:relative;flex:1 1 60px;min-width:60px;height:2px;margin:0 8px;background:rgb(var(--c))}
.ccna .wl .wire{flex:0 0 2px;width:100%;min-width:0;margin:8px 0 0}
.ccna .wire.r::after{content:"";position:absolute;right:-2px;top:-5px;border-left:9px solid rgb(var(--c));border-top:6px solid transparent;border-bottom:6px solid transparent}
.ccna .tbl{overflow-x:auto;margin:16px 0}
.ccna table.osi{direction:ltr;width:100%;min-width:500px;border-collapse:collapse}
.ccna table.osi th,.ccna table.osi td{padding:10px 14px;border:1px solid rgba(148,163,184,.3);text-align:left}
.ccna table.osi th{background:rgba(96,165,250,.2)}
.ccna table.osi tr{background:rgba(var(--c,148,163,184),.08)}
.ccna .strip{direction:ltr;display:flex;flex-wrap:wrap;margin:18px 0;border-radius:10px;overflow:hidden;border:1px solid rgba(148,163,184,.5)}
.ccna .strip>div{flex:1 1 95px;padding:12px 8px;text-align:center;font-weight:700;border-left:1px solid rgba(148,163,184,.5);background:rgba(var(--c),.22)}
.ccna .strip>div:first-child{border-left:none}
.ccna .strip>div small{display:block;font-weight:600;font-size:.8em;margin-top:4px;opacity:.9}
.ccna .mac-split{direction:ltr;display:flex;flex-wrap:wrap;margin:18px 0;border-radius:12px;overflow:hidden;border:2px solid rgba(96,165,250,.5)}
.ccna .mac-split>div{flex:1 1 260px;padding:16px;text-align:center}
.ccna .mac-split .half1{background:rgba(96,165,250,.18);border-right:2px dashed rgba(148,163,184,.6)}
.ccna .mac-split .half2{background:rgba(168,85,247,.18)}
.ccna .mac-hex{font-family:ui-monospace,Consolas,monospace;font-size:1.55em;font-weight:800;letter-spacing:2px;margin-bottom:6px}
</style>

<div class="ccna" dir="rtl">

<h2 class="sec"><span class="t">Ethernet Data-Link Consistency</span></h2>
<div class="box blue">
<p>الـ <span class="t">Ethernet (IEEE 802.3)</span> هو المعيار الأساسي المستخدم في شبكات الـ <span class="t">Wired LANs</span> الحديثة.</p>
<p>رغم إن سرعات وأنواع الكابلات في <span class="t">Layer 1</span> بتختلف (من <span class="t">10 Mbps</span> لحد <span class="t">400 Gbps</span>، ومن <span class="t">UTP</span> لـ <span class="t">Fiber Optic</span>)، إلا إن شكل الـ <span class="t">Ethernet Frame</span> في <span class="t">Layer 2</span> بيفضل <strong>ثابت تمامًا</strong> على كل الروابط.</p>
</div>

<div class="dg blue">
<div class="nd">PC1</div>
<div class="wl"><span>100 Mbps UTP</span><div class="wire r"></div></div>
<div class="nd">SW1</div>
<div class="wl"><span>10 Gbps Fiber</span><div class="wire r"></div></div>
<div class="nd">SW2</div>
<div class="wl"><span>1 Gbps UTP</span><div class="wire r"></div></div>
<div class="nd">PC2</div>
</div>

<h2 class="sec"><span class="t">Ethernet Frame Structure (IEEE 802.3)</span></h2>
<div class="box purple">
<p>لما الـ <span class="t">IP Packet</span> بينزل من <span class="t">Layer 3</span> إلى <span class="t">Layer 2</span>، بيتم تغليفه داخل <span class="t">Ethernet Frame</span> مكون من 3 أقسام رئيسية: <span class="t">Header</span> و <span class="t">Payload (Data)</span> و <span class="t">Trailer</span>.</p>
</div>

<div class="strip">
<div class="gray">Preamble<small>7 Bytes</small></div>
<div class="cyan">SFD<small>1 Byte</small></div>
<div class="blue">Destination MAC<small>6 Bytes</small></div>
<div class="purple">Source MAC<small>6 Bytes</small></div>
<div class="amber">Type<small>2 Bytes</small></div>
<div class="green" style="flex:2 1 180px">Data &amp; Pad (Payload)<small>46 – 1500 Bytes</small></div>
<div class="red">FCS<small>4 Bytes</small></div>
</div>

<div class="tbl"><table class="osi">
<thead><tr><th>Field</th><th>Size</th><th>Description &amp; Role</th></tr></thead>
<tbody>
<tr class="gray"><td><strong>Preamble</strong></td><td>7 Bytes</td><td>Alternating 1s and 0s used for clock synchronization between sender and receiver</td></tr>
<tr class="cyan"><td><strong>SFD</strong></td><td>1 Byte</td><td>Start Frame Delimiter — signals that the next byte starts the Destination MAC</td></tr>
<tr class="blue"><td><strong>Destination MAC</strong></td><td>6 Bytes</td><td>48-bit MAC address of the intended recipient NIC</td></tr>
<tr class="purple"><td><strong>Source MAC</strong></td><td>6 Bytes</td><td>48-bit MAC address of the sending NIC</td></tr>
<tr class="amber"><td><strong>Type (EtherType)</strong></td><td>2 Bytes</td><td>Identifies the Layer 3 protocol encapsulated inside (e.g., IPv4, IPv6, ARP)</td></tr>
<tr class="green"><td><strong>Data &amp; Pad</strong></td><td>46–1500 Bytes</td><td>Encapsulated Layer 3 packet. Padding is added if data is less than 46 bytes</td></tr>
<tr class="red"><td><strong>FCS</strong></td><td>4 Bytes</td><td>Frame Check Sequence (CRC-32) used in the trailer for error detection</td></tr>
</tbody>
</table></div>

<h3 class="s3">تفاصيل مهمة في مكونات الـ <span class="t">Frame</span></h3>
<div class="grid">
<div class="box amber">
<div class="ttl">1. خانة الـ <span class="t">EtherType (Type)</span></div>
<p>تحدد نوع البروتوكول الموجود داخل الـ <span class="t">Payload</span>:</p>
<div class="line amber">0x0800 → IPv4 Packet</div>
<div class="line amber">0x86DD → IPv6 Packet</div>
<div class="line amber">0x0806 → ARP Message</div>
</div>
<div class="box green">
<div class="ttl">2. حجم البيانات والـ <span class="t">MTU</span></div>
<ul>
<li>أقل حجم للـ <span class="t">Data</span> هو <span class="t">46 Bytes</span> (ويُضاف <span class="t">Padding</span> إذا قل الحجم عن ذلك).</li>
<li>أقصى حجم للـ <span class="t">Data</span> هو <span class="t">1500 Bytes</span> ويُعرف باسم <span class="t">MTU (Maximum Transmission Unit)</span>.</li>
</ul>
</div>
</div>

<div class="box red">
<div class="ttl">3. اكتشاف الأخطاء عبر <span class="t">FCS (Frame Check Sequence)</span></div>
<p>يقوم المرسل بحساب قيمة رياضية (<span class="t">CRC-32</span>) لمحتوى الـ <span class="t">Frame</span> ووضعها في الـ <span class="t">Trailer</span> (حجمها <span class="t">4 Bytes = 32 Bits</span>).</p>
<p>يقوم المستقبل بإعادة نفس الحساب؛ فإذا اختلفت القيمتان يكتشف وجود خطأ ويقوم برفض الـ <span class="t">Frame</span> (<span class="t">Discard</span>).</p>
<p><strong>تنبيه مهم:</strong> الـ <span class="t">Ethernet</span> يوفر <span class="t">Error Detection</span> فقط وليس <span class="t">Error Recovery</span> (إعادة الإرسال هي وظيفة <span class="t">TCP</span> في <span class="t">Layer 4</span>).</p>
</div>

<h2 class="sec"><span class="t">MAC Addressing &amp; OUI Structure</span></h2>
<div class="box blue">
<p>الـ <span class="t">MAC Address (Media Access Control)</span> هو عنوان فيزيائي فريد مكون من <span class="t">48 Bits</span> (<span class="t">6 Bytes</span>)، ويُكتب بصيغة <span class="t">12 Hexadecimal Digits</span>.</p>
<p>يُحفظ داخل شريحة <span class="t">ROM</span> على كارت الشبكة (<span class="t">NIC</span>) وقت التصنيع، لذا يُسمى أيضًا <span class="t">Burned-In Address (BIA)</span> أو <span class="t">Physical Address</span>.</p>
</div>

<div class="grid">
<div class="box gray">
<div class="ttl">أشكال كتابة الـ <span class="t">MAC Address</span>:</div>
<div class="line blue">Cisco IOS  → 0000.0C12.3456</div>
<div class="line purple">Windows    → 00-00-0C-12-34-56</div>
<div class="line green">Linux/Mac  → 00:00:0C:12:34:56</div>
</div>
<div class="box purple">
<div class="ttl">إزاي بنضمن إن كل <span class="t">MAC</span> فريد عالميًا؟</div>
<p>تقسم منظمة <span class="t">IEEE</span> العنوان إلى نصفين متساويين (كل نصف <span class="t">24 Bits = 3 Bytes</span>):</p>
<ul>
<li><strong>النصف الأول (<span class="t">OUI</span>):</strong> كود الشركة المصنعة تمنحه <span class="t">IEEE</span>.</li>
<li><strong>النصف الثاني (<span class="t">Vendor Assigned</span>):</strong> رقم تسلسلي خاص تضعه الشركة المصنعة لكل كارت بدون تكرار.</li>
</ul>
</div>
</div>

<div class="mac-split">
<div class="half1">
<div class="mac-hex" style="color:rgb(96,165,250)">00 : 60 : 2F</div>
<div><strong>OUI (Organizationally Unique Identifier)</strong></div>
<small>24 Bits (3 Bytes / 6 Hex Digits) — Assigned by IEEE</small>
</div>
<div class="half2">
<div class="mac-hex" style="color:rgb(168,85,247)">3A : 07 : BC</div>
<div><strong>Vendor Assigned (NIC Specific)</strong></div>
<small>24 Bits (3 Bytes / 6 Hex Digits) — Assigned by Manufacturer</small>
</div>
</div>

<h2 class="sec"><span class="t">Types of MAC Addresses</span></h2>
<div class="box blue">
<p>تنقسم عناوين الـ <span class="t">MAC</span> في شبكات الـ <span class="t">Ethernet</span> إلى 3 أنواع أساسية حسب طريقة توجيه الرسالة:</p>
</div>

<div class="grid">
<div class="box blue">
<div class="ttl">1. <span class="t">Unicast MAC (One-to-One)</span></div>
<ul>
<li>يمثل كارت شبكة (<span class="t">NIC</span>) واحد محدد على الشبكة.</li>
<li>هو العنوان الفعلي المحروق على الكارت (<span class="t">BIA</span>).</li>
<li>يقوم الـ <span class="t">Switch</span> بتمرير الـ <span class="t">Frame</span> إلى بورت الجهاز المستهدف فقط.</li>
</ul>
<div class="line blue">Ex: 00:60:2F:3A:07:BC</div>
</div>

<div class="box amber">
<div class="ttl">2. <span class="t">Broadcast MAC (One-to-All)</span></div>
<ul>
<li>عنوان موجه لجميع الأجهزة داخل نفس الـ <span class="t">Broadcast Domain</span>.</li>
<li>جميع خاناته تساوي <span class="t">1</span> في النظام الثنائي.</li>
<li>يُستخدم في بروتوكولات مثل <span class="t">ARP Request</span> و <span class="t">DHCP Discover</span>.</li>
</ul>
<div class="line amber">FF:FF:FF:FF:FF:FF</div>
</div>

<div class="box purple">
<div class="ttl">3. <span class="t">Multicast MAC (One-to-Many)</span></div>
<ul>
<li>موجه لمجموعة محددة من الأجهزة المشتركة في <span class="t">Multicast Group</span>.</li>
<li>عناوين <span class="t">IPv4 Multicast MAC</span> تبدأ دائمًا بـ <span class="t">01:00:5E</span>.</li>
<li>يُستخدم في <span class="t">OSPF</span> (<span class="t">01:00:5E:00:00:05</span>) والبث المباشر.</li>
</ul>
<div class="line purple">01:00:5E:xx:xx:xx</div>
</div>
</div>

<h2 class="sec">ملخص سريع للسيشن</h2>
<div class="line blue">Ethernet Frame → Preamble(7B) + SFD(1B) | Dest(6B) + Src(6B) + Type(2B) | Data(46-1500B) | FCS(4B)</div>
<div class="line red">FCS Trailer    → Error Detection Only (CRC-32) — Drops corrupted frames</div>
<div class="line purple">MAC Address    → 48 Bits (12 Hex) = 24-bit OUI + 24-bit Vendor ID</div>
<div class="line green">Address Types  → Unicast (1-to-1) | Broadcast (FF:FF:FF:FF:FF:FF) | Multicast (01:00:5E...)</div>

</div>
