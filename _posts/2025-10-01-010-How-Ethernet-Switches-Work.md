---
title: "010-CCNA: How Ethernet Switches Work"
date: 2025-10-01
categories: [CCNA]
tags: [CCNA]
mermaid: true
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
.ccna ul,.ccna ol{margin:6px 0;padding-right:22px;padding-left:0}
.ccna li{margin:4px 0}
.ccna .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px;margin:16px 0}
.ccna .grid .box{margin:0}
.ccna .t{direction:ltr;unicode-bidi:isolate;display:inline-block;padding:0 8px;margin:0 2px;border-radius:6px;font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:rgba(148,163,184,.18);border:1px solid rgba(148,163,184,.28)}
.ccna .line{direction:ltr;text-align:left;unicode-bidi:isolate;padding:10px 16px;margin:8px 0;border-radius:10px;border:1px solid rgba(var(--c),.4);border-left:5px solid rgb(var(--c));background:rgba(var(--c),.08);font-family:ui-monospace,Consolas,monospace;font-weight:700}
.ccna .cli{direction:ltr;text-align:left;unicode-bidi:isolate;padding:14px 18px;margin:14px 0;border-radius:10px;background:#0f172a;color:#e2e8f0;border:1px solid rgba(96,165,250,.35);border-left:5px solid rgb(96,165,250);font-family:ui-monospace,Consolas,monospace;font-size:.9em;line-height:1.65;overflow-x:auto;white-space:pre}
.ccna .step{display:flex;gap:12px;align-items:flex-start;margin:12px 0}
.ccna .step>div:last-child{flex:1}
.ccna .num{flex:0 0 34px;height:34px;line-height:34px;text-align:center;border-radius:50%;font-weight:800;color:#fff;background:rgb(var(--c,96,165,250))}
.ccna .sub{margin:8px 0;padding:8px 14px;border-radius:10px;border:1px dashed rgba(var(--c,148,163,184),.55);background:rgba(var(--c,148,163,184),.07)}
.ccna .strip{direction:ltr;display:flex;flex-wrap:wrap;margin:18px 0;border-radius:10px;overflow:hidden;border:1px solid rgba(148,163,184,.5)}
.ccna .strip>div{flex:1 1 120px;padding:12px 10px;text-align:center;font-weight:700;border-left:1px solid rgba(148,163,184,.5);background:rgba(var(--c,96,165,250),.18)}
.ccna .strip>div small{display:block;font-weight:400;font-size:.8em}
.ccna .tbl{overflow-x:auto;margin:16px 0}
.ccna table.osi{direction:ltr;width:100%;min-width:460px;border-collapse:collapse}
.ccna table.osi th,.ccna table.osi td{padding:10px 14px;border:1px solid rgba(148,163,184,.3);text-align:left}
.ccna table.osi th{background:rgba(96,165,250,.2);font-weight:800}
.ccna table.osi tr{background:rgba(var(--c,148,163,184),.08)}
.ccna table.osi td.mono{font-family:ui-monospace,Consolas,monospace;font-weight:700}
.ccna table.rtl{direction:rtl;text-align:right;width:100%;min-width:460px;border-collapse:collapse}
.ccna table.rtl th,.ccna table.rtl td{padding:10px 14px;border:1px solid rgba(148,163,184,.3);text-align:right}
.ccna table.rtl th{background:rgba(96,165,250,.2);font-weight:800}
.ccna table.rtl tr{background:rgba(var(--c,148,163,184),.08)}
</style>
<div class="ccna" dir="rtl">

<div class="box blue">
<div class="ttl">هنتكلم عن ايه في سيشن النهاردة ؟</div>
<p>في <span class="t">Module 1</span> عرفنا إن السويتش جهاز <span class="t">Layer 2</span> ذكي بيوجه الـ <span class="t">Ethernet Frames</span> بناءً على الـ <span class="t">MAC Address</span> بدل ما يبعتها للكل زي الـ <span class="t">Hub</span>. النهارده هنفتح الصندوق الأسود بتاع السويتش ونفهم بالتفصيل الممل إزاي بيفكر وبياخد قراره في أجزاء من الميكروثانية:</p>
<ul>
<li>1. المهام الأساسية للسويتش (<span class="t">Switching Logic</span>).</li>
<li>2. عمليات <span class="t">Learning</span> و <span class="t">Forwarding</span> و <span class="t">Flooding</span> و <span class="t">Filtering</span>.</li>
<li>3. جدول الـ <span class="t">MAC Address Table</span> وعملية الـ <span class="t">Aging Time</span> وإدارته بأوامر <span class="t">Cisco IOS</span>.</li>
<li>4. إزاي جدول الـ <span class="t">MAC</span> بيتصرف لما يكون عندك أكتر من سويتش متوصلين ببعض.</li>
</ul>
</div>

<p>يلا بينا نبدأ.</p>

<h2 class="sec">أولاً: عقل السويتش — المهام الأساسية (<span class="t">Overview of Switching Logic</span>)</h2>

<div class="box blue">
<p>تخيل إنك موظف استقبال في شركة كبيرة، وكل موظف قاعد في مكتب برقم (ده الـ <span class="t">Port</span>)، وليه اسم فريد (ده الـ <span class="t">MAC Address</span>). أول يوم شغل أنت لسه متعرفش مين قاعد في أنهي مكتب، فمحتاج تبني "دليل مكاتب" عشان لما يجيلك جواب تعرف توديه لمين مباشرة!</p>
<p>ده بالظبط اللي السويتش بيعمله! السويتش بينفذ 3 وظائف أساسية في <span class="t">Layer 2</span>:</p>
<ul>
<li><b>1. التعلم (<span class="t">Learning</span>):</b> يبص على الـ <span class="t">Source MAC Address</span> لأي <span class="t">Frame</span> داخلة ويسجّلها مع رقم البورت في جدول الـ <span class="t">MAC Address Table</span>.</li>
<li><b>2. اتخاذ قرار التوجيه (<span class="t">Forwarding / Flooding / Filtering</span>):</b> يبص على الـ <span class="t">Destination MAC Address</span> ويقرر يبعت الـ <span class="t">Frame</span> لبورت واحد محدد، ولا لكل البورتات، ولا يتجاهلها.</li>
<li><b>3. منع اللوب (<span class="t">Loop Avoidance</span>):</b> باستخدام بروتوكول <span class="t">Spanning Tree Protocol (STP)</span> عشان يمنع الـ <span class="t">Frames</span> إنها تلف في دايرة مغلقة للأبد (وهنشرحه بالتفصيل في <span class="t">Session 6</span>).</li>
</ul>
</div>

<h2 class="sec">ثانياً: رحلة الـ <span class="t">Frame</span> خطوة بخطوة (<span class="t">Learning, Forwarding, Flooding</span>)</h2>

<div class="box purple">
<div class="ttl">القاعدة الذهبية في السويتشات (مهمة جدًا للامتحان!)</div>
<div class="line blue">Learning   → يعتمد دايمًا على Source MAC Address</div>
<div class="line green">Forwarding → يعتمد دايمًا على Destination MAC Address</div>
</div>

</div>

```mermaid
flowchart TD
    IN["📩 وصول Ethernet Frame على Port X"] --> LEARN["1️⃣ Learning<br/>فحص Source MAC Address<br/>هل هو مسجّل في MAC Table؟"]
    LEARN -->|"لا"| ADD["➕ إضافة Source MAC + Port X<br/>وضبط Aging Timer = 300s"]
    LEARN -->|"نعم"| RESET["🔄 تصفير / تجديد Aging Timer<br/>(أو تحديث البورت لو اتغير)"]
    ADD --> LOOKUP["2️⃣ Lookup<br/>فحص Destination MAC Address"]
    RESET --> LOOKUP
    LOOKUP -->|"Broadcast (FFFF.FFFF.FFFF)<br/>أو Multicast"| FLOOD["📢 Flooding<br/>إرسال لكل البورتات في نفس الـ VLAN<br/>ما عدا Port X"]
    LOOKUP -->|"Unknown Unicast<br/>(غير موجود في الجدول)"| FLOOD
    LOOKUP -->|"Known Unicast<br/>(موجود على Port Y)"| CHECK{"هل Port Y == Port X؟"}
    CHECK -->|"لا (بورت مختلف)"| FWD["🎯 Forwarding<br/>إرسال للـ Port Y فقط"]
    CHECK -->|"نعم (نفس البورت)"| FILT["🚫 Filtering (Discard)<br/>تجاهل الـ Frame"]
```

<div class="ccna" dir="rtl">

<h3 class="s3">سيناريو عملي كامل: <span class="t">PC1</span> عايز يبعت رسالة لـ <span class="t">PC2</span></h3>

<div class="box gray">
<p>افترض إننا لسه مشغّلين السويتش <span class="t">SW1</span> حالاً، وجدول الـ <span class="t">MAC Address Table</span> فاضي تمامًا. متوصل عليه 3 أجهزة في نفس الـ <span class="t">VLAN 1</span>:</p>
<ul>
<li><span class="t">PC1</span> على بورت <span class="t">Fa0/1</span> — عنوانه <span class="t">0200.1111.1111</span></li>
<li><span class="t">PC2</span> على بورت <span class="t">Fa0/2</span> — عنوانه <span class="t">0200.2222.2222</span></li>
<li><span class="t">PC3</span> على بورت <span class="t">Fa0/3</span> — عنوانه <span class="t">0200.3333.3333</span></li>
</ul>
</div>

<div class="box blue">
<div class="ttl">الخطوة 1: <span class="t">PC1</span> يبعت <span class="t">Frame</span> إلى <span class="t">PC2</span> (<span class="t">Learning + Flooding</span>)</div>
<div class="step"><div class="num">1</div><div>الـ <span class="t">Frame</span> تدخل على بورت <span class="t">Fa0/1</span>: فيها <span class="t">Src MAC = 0200.1111.1111</span> و <span class="t">Dst MAC = 0200.2222.2222</span>.</div></div>
<div class="step"><div class="num">2</div><div><b><span class="t">Learning</span>:</b> السويتش يقرأ الـ <span class="t">Source MAC</span> ويسجّل فورًا: <span class="t">0200.1111.1111 → Fa0/1</span>.</div></div>
<div class="step"><div class="num">3</div><div><b><span class="t">Lookup</span>:</b> السويتش يدور على الـ <span class="t">Destination MAC (0200.2222.2222)</span> في جدوله؛ <b>مش بيلاقيه!</b> الحالة دي اسمها <span class="t">Unknown Unicast Frame</span>.</div></div>
<div class="step"><div class="num">4</div><div><b><span class="t">Flooding</span>:</b> السويتش يعمل نسخ للـ <span class="t">Frame</span> ويبعتها لكل البورتات التانية في نفس الـ <span class="t">VLAN</span> (<span class="t">Fa0/2</span> و <span class="t">Fa0/3</span>) <b>ما عدا البورت اللي جت منه (<span class="t">Fa0/1</span>)</b>.</div></div>
<div class="step"><div class="num">5</div><div><span class="t">PC3</span> يستلمها ويلاقي الـ <span class="t">Dst MAC</span> مش بتاعه فيمسحها، أما <span class="t">PC2</span> فيلاقيها بتاعته فيقبلها!</div></div>
</div>

<div class="box green">
<div class="ttl">الخطوة 2: <span class="t">PC2</span> يرد على <span class="t">PC1</span> (<span class="t">Learning + Known Unicast Forwarding</span>)</div>
<div class="step"><div class="num">1</div><div>الـ <span class="t">Frame</span> تدخل على بورت <span class="t">Fa0/2</span>: فيها <span class="t">Src MAC = 0200.2222.2222</span> و <span class="t">Dst MAC = 0200.1111.1111</span>.</div></div>
<div class="step"><div class="num">2</div><div><b><span class="t">Learning</span>:</b> السويتش يتعلم ويسجّل: <span class="t">0200.2222.2222 → Fa0/2</span>.</div></div>
<div class="step"><div class="num">3</div><div><b><span class="t">Forwarding</span>:</b> السويتش يدور على <span class="t">0200.1111.1111</span>، يلاقيه مسجل على <span class="t">Fa0/1</span>! الحالة دي اسمها <span class="t">Known Unicast Frame</span>.</div></div>
<div class="step"><div class="num">4</div><div>السويتش يبعت الـ <span class="t">Frame</span> على بورت <span class="t">Fa0/1</span> <b>فقط</b>، وميزعجش <span class="t">PC3</span> خالص!</div></div>
</div>

<div class="box amber">
<div class="ttl"> متى يقوم السويتش بعمل <span class="t">Flooding</span>؟</div>
<p>السويتش بيعمل <span class="t">Flooding</span> (إرسال لكل بورتات نفس الـ <span class="t">VLAN</span> ما عدا بورت الدخول) في 3 حالات فقط:</p>
<ul>
<li>1. <span class="t">Unknown Unicast Frame</span>: عنوان <span class="t">Unicast</span> مش موجود لسه في الـ <span class="t">MAC Table</span>.</li>
<li>2. <span class="t">Broadcast Frame</span>: عنوان الوجهة هو <span class="t">FFFF.FFFF.FFFF</span> (زي <span class="t">ARP Request</span>).</li>
<li>3. <span class="t">Multicast Frame</span>: بشكل افتراضي (ما لم يتم تفعيل ميزات متقدمة مثل <span class="t">IGMP Snooping</span>).</li>
</ul>
</div>

<h2 class="sec">ثالثاً: جدول <span class="t">MAC Address Table</span> و <span class="t">Aging Time</span></h2>

<div class="box blue">
<p>جدول الـ <span class="t">MAC Address Table</span> (أحيانًا بنسميه <span class="t">Switching Table</span> أو <span class="t">Bridging Table</span> أو <span class="t">CAM Table</span>) محفوظ في الـ <span class="t">RAM</span> الخاصة بالسويتش، وبيحتوي على 4 أعمدة أساسية: <span class="t">VLAN</span>، <span class="t">MAC Address</span>، <span class="t">Type</span> (<span class="t">DYNAMIC</span> أو <span class="t">STATIC</span>)، و <span class="t">Ports</span>.</p>
</div>

<h3 class="s3">إيه هو الـ <span class="t">Aging Time</span> وليه موجود؟</h3>

<div class="box purple">
<p>تخيل إن موظف فصل اللاب توب بتاعه من بورت <span class="t">Fa0/1</span> ومشي، أو نقله لمكتب تاني! لو السويتش احتفظ بالعنوان في الجدول للأبد، الذاكرة هتتملي بعناوين قديمة ملهاش لازمة.</p>
<ul>
<li>عشان كده أي <span class="t">Dynamic MAC Entry</span> بيكون ليه عدّاد وقت اسمه <span class="t">Aging Time</span>.</li>
<li>القيمة الافتراضية في سويتشات <span class="t">Cisco</span> هي <b><span class="t">300 Seconds</span> (5 دقائق)</b>.</li>
<li>كل ما الجهاز يبعت أي <span class="t">Frame</span> جديدة، السويتش <b>يصفر العدّاد (Reset)</b> ويبدأ يعد 300 ثانية من الأول.</li>
<li>لو عدّت 300 ثانية والجهاز مبعتش أي <span class="t">Frame</span>، السويتش بيمسح العنوان ده من الجدول تلقائيًا (<span class="t">Aged Out</span>).</li>
</ul>
</div>

<h3 class="s3">أوامر فحص وإدارة جدول الـ <span class="t">MAC Address Table</span></h3>

<div class="cli">! عرض كل العناوين المتعلمة ديناميكيًا
SW1# show mac address-table dynamic
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0200.1111.1111    DYNAMIC     Fa0/1
   1    0200.2222.2222    DYNAMIC     Fa0/2
Total Mac Addresses for this criterion: 2

! فلترة الجدول حسب VLAN أو Interface أو MAC محدد
<br>
SW1# show mac address-table dynamic vlan 1<br>
SW1# show mac address-table dynamic interface Fa0/1<br>
SW1# show mac address-table dynamic address 0200.1111.1111<br>
<br>
! عرض عدد العناوين الحالية والمساحة المتبقية في الجدول
<br>
SW1# show mac address-table count
<br>
! عرض وتعديل الـ Aging Time (مثلاً تغييره إلى 600 ثانية)
<br>
SW1# show mac address-table aging-time<br>
SW1(config)# mac address-table aging-time 600
<br>
! مسح العناوين الديناميكية من الجدول (كليًا أو جزئيًا)
<br>
SW1# clear mac address-table dynamic
<br>
SW1# clear mac address-table dynamic interface Fa0/1</div>

<h2 class="sec">رابعاً: جدول الـ <span class="t">MAC</span> لما يكون عندك أكتر من سويتش (<span class="t">Multiple Switches</span>)</h2>

<div class="box amber">
<div class="ttl">نقطة مهمة جدًا بيلخبط فيها طلاب كتير!</div>
<p>سؤال مشهور: "هل البورت الواحد في السويتش ينفع يكون متسجّل عليه أكتر من <span class="t">MAC Address</span> في نفس الوقت؟"</p>
<p><b>الإجابة: أيوة طبعًا!</b> لما سويتش <span class="t">SW1</span> يتوصل بسويتش تاني <span class="t">SW2</span> عن طريق بورت <span class="t">Gi0/1</span>، كل الأجهزة المتوصلة على <span class="t">SW2</span> (مثلاً <span class="t">PC3</span> و <span class="t">PC4</span>) الـ <span class="t">Frames</span> بتاعتها هتدخل لـ <span class="t">SW1</span> من نفس البورت <span class="t">Gi0/1</span>! فـ <span class="t">SW1</span> هيسجّل كل عناوين الـ <span class="t">MAC</span> بتاعتهم قدام بورت <span class="t">Gi0/1</span>.</p>
<p>ولكن العكس غير صحيح في نفس الـ <span class="t">VLAN</span>: الـ <span class="t">MAC Address</span> الواحد مبيتسجلش على بورتين في نفس الوقت في نفس الـ <span class="t">VLAN</span>.</p>
</div>

</div>

```mermaid
flowchart LR
    PC1["PC1<br/>1111"] ---|"Fa0/1"| SW1["SW1"]
    PC2["PC2<br/>2222"] ---|"Fa0/2"| SW1
    SW1 ---|"Gi0/1 ↔ Gi0/2"| SW2["SW2"]
    SW2 ---|"Fa0/3"| PC3["PC3<br/>3333"]
    SW2 ---|"Fa0/4"| PC4["PC4<br/>4444"]
```

<div class="ccna" dir="rtl">

<div class="tbl"><table class="osi">
<thead><tr><th>SW1 MAC Address Table</th><th>Port</th><th>SW2 MAC Address Table</th><th>Port</th></tr></thead>
<tbody>
<tr class="blue"><td class="mono">0200.1111.1111 (PC1)</td><td class="mono">Fa0/1</td><td class="mono">0200.1111.1111 (PC1)</td><td class="mono">Gi0/2</td></tr>
<tr class="blue"><td class="mono">0200.2222.2222 (PC2)</td><td class="mono">Fa0/2</td><td class="mono">0200.2222.2222 (PC2)</td><td class="mono">Gi0/2</td></tr>
<tr class="green"><td class="mono">0200.3333.3333 (PC3)</td><td class="mono">Gi0/1</td><td class="mono">0200.3333.3333 (PC3)</td><td class="mono">Fa0/3</td></tr>
<tr class="green"><td class="mono">0200.4444.4444 (PC4)</td><td class="mono">Gi0/1</td><td class="mono">0200.4444.4444 (PC4)</td><td class="mono">Fa0/4</td></tr>
</tbody>
</table></div>

<h2 class="sec">الخلاصة</h2>
<div class="box green">
<ul>
<li>السويتش يتعلم (<span class="t">Learning</span>) من الـ <span class="t">Source MAC</span>، ويوجه (<span class="t">Forwarding</span>) بناءً على الـ <span class="t">Destination MAC</span>.</li>
<li>بيعمل <span class="t">Flooding</span> في 3 حالات: <span class="t">Unknown Unicast</span>، <span class="t">Broadcast</span>، و <span class="t">Multicast</span> (على كل بورتات نفس الـ <span class="t">VLAN</span> ما عدا بورت الدخول).</li>
<li>الـ <span class="t">Aging Time</span> الافتراضي هو <b>300 ثانية (5 دقائق)</b>، ويتجدد مع كل <span class="t">Frame</span> يرسلها الجهاز.</li>
<li>في الشبكات متعددة السويتشات، البورت الواصل بين سويتشين (الـ <span class="t">Uplink</span>) بيتسجل عليه عشرات أو مئات الـ <span class="t">MAC Addresses</span>.</li>
</ul>
</div>

<div class="box blue">
<p>في السيشن الجاية (<span class="t">Session 3</span>) هنأمن السويتش بتاعنا! هنتعلم إزاي نعمل باسوردات للـ <span class="t">Console</span> والـ <span class="t">Enable Secret</span>، ونفعّل <span class="t">SSH</span> مع مستخدمين محليين، وندي السويتش <span class="t">Management IP</span> عن طريق <span class="t">SVI</span>.</p>
</div>

</div>
