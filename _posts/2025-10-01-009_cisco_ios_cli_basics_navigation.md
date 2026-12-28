---
title: "009-CCNA: Cisco IOS CLI Basics & Navigation"
date: 2025-10-01
categories: [CCNA,]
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
<div class="ttl">Module 2: Switching &amp; VLANs</div>
<p>بعد ما خلّصنا <span class="t">Module 1</span> وفهمنا الأساسيات (الشبكات، الكابلات، الـ <span class="t">OSI Model</span>، والـ <span class="t">Ethernet Frame &amp; MAC Address</span>)، النهارده بنبدأ الشغل العملي الحقيقي على أجهزة <span class="t">Cisco Catalyst Switches</span>!</p>
<p>في السيشن دي هنتعلم 4 حاجات أساسية مش هتقدر تشتغل على أي سويتش أو راوتر <span class="t">Cisco</span> من غيرهم:</p>
<ul>
<li>1. يعني إيه <span class="t">Cisco IOS</span> والـ <span class="t">CLI</span> وإزاي بنسمّي الـ <span class="t">Switch Interfaces</span>.</li>
<li>2. طرق الوصول للسويتش (<span class="t">Console</span>، <span class="t">Telnet</span>، <span class="t">SSH</span>) وتوصيلات الكابل وإعدادات الـ <span class="t">Terminal</span>.</li>
<li>3. التنقل بين الـ <span class="t">CLI Modes</span> وأدوات المساعدة (<span class="t">?</span> و <span class="t">Tab</span> و <span class="t">History</span>).</li>
<li>4. أنواع الذاكرة داخل السويتش (<span class="t">RAM, NVRAM, Flash, ROM</span>) وإدارة ملفات الإعدادات (<span class="t">running-config</span> و <span class="t">startup-config</span>).</li>
</ul>
</div>

<p>يلا بينا نبدأ.</p>

<h2 class="sec">أولاً: يعني إيه <span class="t">Cisco IOS</span> والـ <span class="t">CLI</span>؟</h2>

<div class="box blue">
<p>زي ما الكمبيوتر بتاعك محتاج نظام تشغيل (<span class="t">Windows</span> أو <span class="t">Linux</span>) عشان تقدر تتعامل مع الهاردوير، سويتشات وراوترات <span class="t">Cisco</span> عندها نظام تشغيل خاص بيها اسمه <span class="t">Cisco IOS</span> (اختصار <span class="t">Internetwork Operating System</span>).</p>
<p>عشان تكلم الـ <span class="t">IOS</span> ده وتديله أوامر أو تراقب حالة الشبكة، <span class="t">Cisco</span> بتوفرلك واجهة نصية اسمها <span class="t">CLI (Command-Line Interface)</span>: بتكتب أمر نصي وتضغط <span class="t">Enter</span>، السويتش ينفذه ويرد عليك بالنتيجة.</p>
</div>

<div class="box purple">
<div class="ttl"> تسمية الـ <span class="t">Interfaces</span> على سويتشات <span class="t">Cisco Catalyst</span></div>
<p>السويتش فيه فتحات بنسميها <span class="t">Ports</span> أو <span class="t">Interfaces</span>. في أوامر <span class="t">Cisco IOS</span> كل بورت ليه <b>نوع</b> (حسب أقصى سرعة بيدعمها) و<b>رقم</b>:</p>
<ul>
<li>بورت سرعته <span class="t">10/100 Mbps</span> اسمه دايمًا <span class="t">FastEthernet</span> (اختصاره <span class="t">Fa</span>)، زي <span class="t">FastEthernet 0/1</span>.</li>
<li>بورت سرعته <span class="t">10/100/1000 Mbps</span> اسمه دايمًا <span class="t">GigabitEthernet</span> (اختصاره <span class="t">Gi</span>)، حتى لو شغال حاليًا على سرعة أقل!</li>
<li>الترقيم ممكن يكون رقمين <span class="t">x/y</span> زي <span class="t">Gi0/1</span> (في السويتشات القديمة أو البسيطة)، أو تلات أرقام <span class="t">x/y/z</span> زي <span class="t">Gi1/0/1</span> (في الموديلات الأحدث زي <span class="t">Catalyst 2960-XR</span>).</li>
</ul>
</div>

<h2 class="sec">ثانياً: طرق الوصول للـ <span class="t">Switch CLI</span> (<span class="t">Console, Telnet, SSH</span>)</h2>

<div class="box blue">
<p>عشان تدخل على الـ <span class="t">CLI</span> بتاع السويتش، عندك 3 طرق أساسية: طريقة <b>فيزيائية مباشرة</b> (لازم تكون واقف جنب السويتش)، وطريقتين <b>عن بُعد</b> عبر الشبكة (<span class="t">TCP/IP Network</span>).</p>
</div>

</div>

```mermaid
flowchart LR
    PC1["💻 Laptop / PC<br/>(Terminal Emulator)"] -->|"Rollover / USB Cable<br/>(Local Physical Access)"| CON["🔌 Console Port"]
    PC2["💻 Admin PC"] -->|"TCP/IP Network<br/>(Port 23 - Clear Text)"| TEL["🌐 Telnet (VTY)"]
    PC3["💻 Admin PC"] -->|"TCP/IP Network<br/>(Port 22 - Encrypted)"| SSH["🔒 SSH (VTY)"]
    CON --> SW["🔀 Cisco Catalyst Switch<br/>(IOS CLI)"]
    TEL --> SW
    SSH --> SW
```

<div class="ccna" dir="rtl">

<h3 class="s3">1. الدخول عن طريق الـ <span class="t">Console Port</span> (الاتصال المحلي)</h3>

<div class="box purple">
<p>تخيل إنك لسه شاري سويتش جديد طالع من الكرتونة؛ لسه معليهوش <span class="t">IP Address</span> ولا أي إعدادات، فمستحيل تدخل عليه من الشبكة! هنا بييجي دور الـ <span class="t">Console Port</span>.</p>
<p>الـ <span class="t">Console</span> هو بورت فيزيائي مخصص للإدارة المباشرة، وبييجي على السويتش بشكلين (ممكن تلاقي الاتنين موجودين في موديلات زي <span class="t">2960-XR</span>):</p>
<ul>
<li><span class="t">RJ-45 Console Port</span>: شبه بورت الإيثرنت بالظبط، بس لونه عادةً أزرق ومكتوب جنبه <span class="t">CONSOLE</span>.</li>
<li><span class="t">USB Console Port (Mini-B)</span>: موجود في الموديلات الأحدث لتسهيل التوصيل المباشر بكابل <span class="t">USB</span>.</li>
</ul>
</div>

<div class="box green">
<div class="ttl"> حالات توصيل كابل الـ <span class="t">Console</span> الثلاثة:</div>
<div class="step"><div class="num">1</div><div><b>كمبيوتر قديم (<span class="t">DB-9 Serial Port</span>) + سويتش بـ <span class="t">RJ-45 Console</span>:</b>
<div class="sub">بنستخدم كابل <span class="t">Rollover Cable</span> (كابل بيقلب ترتيب الأطراف: <span class="t">Pin 1 → 8</span>، <span class="t">Pin 2 → 7</span>، <span class="t">Pin 3 → 6</span> وهكذا) مع محول <span class="t">RJ-45 to DB-9</span>.</div></div></div>
<div class="step"><div class="num">2</div><div><b>كمبيوتر حديث (<span class="t">USB Port</span>) + سويتش بـ <span class="t">RJ-45 Console</span>:</b>
<div class="sub">دي أشهر حالة في الشغل العملي؛ بنستخدم كابل <span class="t">Rollover</span> ومعاه محول <span class="t">USB-to-Serial Converter</span> (وممكن يحتاج تعريف <span class="t">Driver</span> على الكمبيوتر).</div></div></div>
<div class="step"><div class="num">3</div><div><b>كمبيوتر حديث (<span class="t">USB Port</span>) + سويتش بـ <span class="t">USB Console</span>:</b>
<div class="sub">بنوصل كابل <span class="t">USB</span> عادي مباشرة (مع تثبيت الـ <span class="t">Cisco USB Console Driver</span> على نظام التشغيل).</div></div></div>
</div>

<div class="box amber">
<div class="ttl"> إعدادات برنامج الـ <span class="t">Terminal Emulator</span> الافتراضية (<span class="t">9600 8N1</span>)</div>
<p>بعد ما توصل الكابل، بتفتح برنامج <span class="t">Terminal Emulator</span> (زي <span class="t">PuTTY</span> أو <span class="t">SecureCRT</span> أو <span class="t">Tera Term</span>) وتظبط إعدادات الـ <span class="t">Serial Port</span> عشان تطابق إعدادات السويتش الافتراضية:</p>
<ul>
<li>السرعة (<span class="t">Baud Rate</span>): <span class="t">9600 bits/second</span></li>
<li>عدد الـ <span class="t">Data Bits</span>: <span class="t">8-bit ASCII</span></li>
<li>الـ <span class="t">Parity</span>: <span class="t">No parity (None)</span></li>
<li>الـ <span class="t">Stop Bits</span>: <span class="t">1 stop bit</span></li>
<li>التحكم في التدفق (<span class="t">Flow Control</span>): <span class="t">None (No hardware flow control)</span></li>
</ul>
<p>وآخر 3 إعدادات بنختصرهم دايمًا بكلمة <span class="t">8N1</span>.</p>
</div>

<h3 class="s3">2. الدخول عن بُعد: <span class="t">Telnet</span> مقابل <span class="t">SSH</span></h3>

<div class="box blue">
<p>مش منطقي كل ما تحتاج تعدل حاجة في سويتش في الدور الخامس تنزل وتطلع باللاب توب وكابل الـ <span class="t">Console</span>! عشان كده بنستخدم الدخول عن بُعد (<span class="t">Remote Access</span>) عبر الشبكة باستخدام <span class="t">Telnet</span> أو <span class="t">SSH</span>.</p>
</div>

<div class="grid">
<div class="box red">
<div class="ttl"> <span class="t">Telnet</span> (غير آمن)</div>
<ul>
<li>بيشتغل بنظام <span class="t">Client/Server</span> على <span class="t">TCP Port 23</span>.</li>
<li>مفعّل افتراضيًا كسيرفر في سويتشات <span class="t">Catalyst</span> (لكنه يحتاج إعداد <span class="t">IP</span> وباسورد للـ <span class="t">VTY</span> عشان يشتغل).</li>
<li><b>الخطر الكارثي:</b> بيبعت كل البيانات — بما فيها الـ <span class="t">Username</span> والـ <span class="t">Password</span> — كنص صريح <span class="t">Clear Text</span>! أي حد يعمل <span class="t">Packet Capture</span> على الشبكة هيسرق الباسورد فورًا.</li>
<li><b>الاستخدام:</b> في اللابات التعليمية فقط، وممنوع في شبكات الإنتاج (<span class="t">Production Networks</span>).</li>
</ul>
</div>
<div class="box green">
<div class="ttl"> <span class="t">SSH — Secure Shell</span> (الآمن والمعتمد)</div>
<ul>
<li>بيشتغل على <span class="t">TCP Port 22</span>، وشكله الخارجي للمهندس زي <span class="t">Telnet</span> بالظبط.</li>
<li><b>الميزة الحاسمة:</b> بيشفّر (<span class="t">Encrypts</span>) كل الرسائل اللي رايحة وجاية بما فيها بيانات تسجيل الدخول والأوامر.</li>
<li>لو حد حاول يتنصت على الشبكة مش هيشوف غير بيانات مشفرة غير مفهومة.</li>
<li><b>الاستخدام:</b> المعيار الأساسي في كل الشركات الحديثة.</li>
</ul>
</div>
</div>

<h2 class="sec">ثالثاً: التنقل بين الـ <span class="t">CLI Modes</span> (أوضاع التشغيل والإعداد)</h2>

<div class="box blue">
<p>نظام <span class="t">Cisco IOS</span> مش بيسيب كل الأوامر مفتوحة في مكان واحد عشان محدش يبوّظ السويتش بالغلط! عشان كده قسّم الـ <span class="t">CLI</span> لمستويات (<span class="t">Modes</span>)، وتقدر تعرف أنت في أنهي <span class="t">Mode</span> فورًا من شكل الـ <span class="t">Prompt</span> (السطر اللي بتكتب قدامه).</p>
</div>

</div>

```mermaid
flowchart TD
    USER["👤 User EXEC Mode<br/>Switch&gt;"] -->|"enable"| PRIV["🔑 Privileged EXEC Mode<br/>Switch#"]
    PRIV -->|"disable"| USER
    PRIV -->|"configure terminal"| GLOB["⚙️ Global Configuration Mode<br/>Switch(config)#"]
    GLOB -->|"end أو Ctrl+Z أو exit"| PRIV
    GLOB -->|"interface Fa0/1"| INTF["🔌 Interface Config Mode<br/>Switch(config-if)#"]
    GLOB -->|"line console 0 / line vty 0 15"| LINE["📟 Line Config Mode<br/>Switch(config-line)#"]
    GLOB -->|"vlan 10"| VLAN["🏷️ VLAN Config Mode<br/>Switch(config-vlan)#"]
    INTF -->|"exit"| GLOB
    LINE -->|"exit"| GLOB
    VLAN -->|"exit"| GLOB
    INTF -.->|"end أو Ctrl+Z"| PRIV
    LINE -.->|"end أو Ctrl+Z"| PRIV
    VLAN -.->|"end أو Ctrl+Z"| PRIV
```

<div class="ccna" dir="rtl">

<div class="tbl"><table class="osi">
<thead><tr><th>Mode Name</th><th>Prompt</th><th>Command to Enter</th><th>What You Can Do</th></tr></thead>
<tbody>
<tr class="gray"><td class="mono">User EXEC Mode</td><td class="mono">Switch&gt;</td><td>Default at login</td><td>أوامر عرض بسيطة غير مؤثرة (<span class="t">show</span> محدودة، <span class="t">ping</span>). ممنوع تعديل الإعدادات أو عمل <span class="t">reload</span>.</td></tr>
<tr class="blue"><td class="mono">Privileged EXEC (Enable)</td><td class="mono">Switch#</td><td class="mono">enable</td><td>كل أوامر <span class="t">show</span>، حفظ ومسح الإعدادات، <span class="t">debug</span>، إعادة التشغيل <span class="t">reload</span>. (لا يغيّر الإعدادات مباشرة).</td></tr>
<tr class="purple"><td class="mono">Global Configuration</td><td class="mono">Switch(config)#</td><td class="mono">configure terminal</td><td>تعديل الإعدادات العامة التي تنطبق على السويتش بالكامل (مثل <span class="t">hostname</span>، <span class="t">enable secret</span>).</td></tr>
<tr class="green"><td class="mono">Interface Submode</td><td class="mono">Switch(config-if)#</td><td class="mono">interface Fa0/1</td><td>تعديل إعدادات بورت محدد (مثل <span class="t">speed</span>، <span class="t">duplex</span>، <span class="t">shutdown</span>).</td></tr>
<tr class="amber"><td class="mono">Line Submode</td><td class="mono">Switch(config-line)#</td><td class="mono">line console 0 / line vty 0 15</td><td>إعدادات الدخول على الـ <span class="t">Console</span> أو خطوط <span class="t">VTY</span> للـ <span class="t">Telnet/SSH</span>.</td></tr>
<tr class="blue"><td class="mono">VLAN Submode</td><td class="mono">Switch(config-vlan)#</td><td class="mono">vlan 10</td><td>إنشاء وتسمية الـ <span class="t">VLANs</span>.</td></tr>
</tbody>
</table></div>

<div class="box amber">
<div class="ttl">فرق جوهري بين <span class="t">exit</span> و <span class="t">end / Ctrl+Z</span></div>
<ul>
<li>أمر <span class="t">exit</span> بيرجعك <b>خطوة واحدة بس لورا</b> (مثلاً من <span class="t">config-if</span> إلى <span class="t">config</span>).</li>
<li>أمر <span class="t">end</span> أو اختصار <span class="t">Ctrl+Z</span> بيرجعك <b>مباشرةً</b> من أي <span class="t">Configuration Submode</span> إلى <span class="t">Privileged EXEC Mode (Switch#)</span> في خطوة واحدة!</li>
<li>وكمان تقدر تنتقل مباشرة من <span class="t">Submode</span> لـ <span class="t">Submode</span> تاني من غير ما تكتب <span class="t">exit</span> (مثلاً وأنت جوه <span class="t">line console 0</span> تكتب <span class="t">interface Fa0/1</span> فينقلك فورًا).</li>
</ul>
</div>

<h3 class="s3">مثال عملي من الـ <span class="t">CLI</span> على التنقل بين الـ <span class="t">Modes</span></h3>

<div class="cli">
Switch&gt; enable<br>
Switch# configure terminal<br>
Switch(config)# hostname SW1<br>
SW1(config)# line console 0<br>
SW1(config-line)# password cisco<br>
SW1(config-line)# login<br>
SW1(config-line)# interface FastEthernet 0/1<br>
SW1(config-if)# speed 100<br>
SW1(config-if)# exit<br>
SW1(config)# end<br>
SW1#</div>

<div class="box red">
<div class="ttl">تنبيه مهم جدًا!</div>
<p>أي أمر بتكتبه في <span class="t">Configuration Mode</span> وتضغط <span class="t">Enter</span> <b>بيتطبق فورًا لحظيًا</b> على السويتش في ملف <span class="t">running-config</span>! مفيش زرار "Apply" تستناه — فركز كويس قبل ما تضغط <span class="t">Enter</span>.</p>
</div>

<h3 class="s3">أدوات المساعدة واختصارات الـ <span class="t">CLI</span> (<span class="t">Help &amp; History</span>)</h3>

<div class="box purple">
<p>محدش بيحفظ كل أوامر <span class="t">Cisco IOS</span> عن ظهر قلب! السويتش نفسه بيساعدك وأنت شغال:</p>
<ul>
<li><span class="t">?</span> لوحدها: بتعرضلك كل الأوامر المتاحة في الـ <span class="t">Mode</span> اللي أنت واقف فيه حاليًا (وبتشتغل فورًا من غير ما تضغط <span class="t">Enter</span>).</li>
<li><span class="t">sh?</span> (بدون مسافة): بتعرضلك كل الأوامر اللي بتبدأ بحروف <span class="t">sh</span>.</li>
<li><span class="t">show ?</span> (بمسافة قبل علامة الاستفهام): بتعرضلك كل الـ <span class="t">Parameters</span> اللي ينفع تيجي بعد كلمة <span class="t">show</span>.</li>
<li>زرار <span class="t">Tab</span>: بيكملك باقي الكلمة تلقائيًا طالما الحروف اللي كتبتها مش متشابهة مع أمر تاني.</li>
<li>الـ <span class="t">History Buffer</span>: السويتش بيحفظ آخر <b>10 أوامر</b> كتبتها افتراضيًا؛ تقدر ترجعلهم بـ <b>السهم لفوق</b> (<span class="t">Up Arrow</span> أو <span class="t">Ctrl+P</span>) وتنزل بـ <b>السهم لتحت</b> (<span class="t">Down Arrow</span> أو <span class="t">Ctrl+N</span>).</li>
</ul>
</div>

<div class="box gray">
<div class="ttl">📸 الفرق بين <span class="t">show</span> و <span class="t">debug</span></div>
<p>أمر <span class="t">show</span> عامل زي <b>الصورة الفوتوغرافية</b>: بيجيبلك حالة السويتش في اللحظة دي بس (زي <span class="t">show mac address-table dynamic</span> أو <span class="t">show running-config</span>). أما أمر <span class="t">debug</span> فعامل زي <b>بث فيديو مباشر</b>: بيفضل يطلعلك رسائل لحظية على الشاشة عن كل حدث بيحصل (ولازم تستخدمه بحذر لأنه ممكن يضغط على الـ <span class="t">CPU</span>).</p>
</div>

<h2 class="sec">رابعاً: أنواع الذاكرة في السويتش (<span class="t">RAM, NVRAM, Flash, ROM</span>)</h2>

<div class="box blue">
<p>سويتشات <span class="t">Cisco</span> مفيهاش هارد ديسك ميكانيكي (<span class="t">HDD</span>) عشان تتجنب الأجزاء المتحركة اللي ممكن تعطل، وبدل كده بتعتمد على 4 أنواع من الذاكرة، كل واحدة ليها دور محدد:</p>
</div>

<div class="grid">
<div class="box blue">
<div class="ttl">1. <span class="t">RAM (DRAM)</span> — الذاكرة المؤقتة</div>
<ul>
<li>ذاكرة التشغيل الفعلية (<span class="t">Working Memory</span>) زي رامات الكمبيوتر.</li>
<li>بتخزن ملف الإعدادات الشغال حاليًا: <span class="t">running-config</span>، وجدول الـ <span class="t">MAC Address Table</span>، ونسخة الـ <span class="t">IOS</span> أثناء التشغيل.</li>
<li><b>مؤقتة (<span class="t">Volatile</span>):</b> لو الكهرباء قطعت أو عملت <span class="t">reload</span>، كل اللي فيها بيتمسح فورًا!</li>
</ul>
</div>
<div class="box green">
<div class="ttl">2. <span class="t">NVRAM</span> — الذاكرة غير المتطايرة</div>
<ul>
<li>اختصار <span class="t">Non-Volatile RAM</span>.</li>
<li>بتخزن ملف الإعدادات المحفوظ: <span class="t">startup-config</span>.</li>
<li><b>دائمة:</b> محتواها بيفضل محفوظ حتى لو فصلت الكهرباء، والسويتش بيقرأها أول ما يفتح.</li>
</ul>
</div>
<div class="box purple">
<div class="ttl">3. <span class="t">Flash Memory</span></div>
<ul>
<li>ذاكرة دائمة (شريحة داخلية أو كارت).</li>
<li>المكان الافتراضي اللي بيتخزن فيه نظام التشغيل نفسه (<span class="t">Cisco IOS Image</span>)، وممكن نخزن عليها نسخ احتياطية من ملفات الإعدادات.</li>
</ul>
</div>
<div class="box amber">
<div class="ttl">4. <span class="t">ROM</span> — ذاكرة القراءة فقط</div>
<ul>
<li>اختصار <span class="t">Read-Only Memory</span>.</li>
<li>بتخزن برنامج الإقلاع الأساسي (<span class="t">Bootstrap / Boothelper</span>).</li>
<li>أول ما تشغّل السويتش، الـ <span class="t">ROM</span> بتصحى وتدور على ملف الـ <span class="t">IOS</span> في الـ <span class="t">Flash</span> وتنقله للـ <span class="t">RAM</span> عشان السويتش يبدأ يشتغل.</li>
</ul>
</div>
</div>

</div>

```mermaid
flowchart LR
    ROM["1️⃣ ROM<br/>(Bootstrap Program)"] -->|"Loads IOS Image"| FLASH["2️⃣ Flash<br/>(Cisco IOS Image)"]
    FLASH -->|"Copies IOS into"| RAM["3️⃣ RAM<br/>(Active IOS + running-config)"]
    NVRAM["4️⃣ NVRAM<br/>(startup-config)"] -->|"Loads saved config on boot"| RAM
    RAM -->|"copy running-config startup-config"| NVRAM
```

<div class="ccna" dir="rtl">

<h3 class="s3">إدارة وحفظ ومسح ملفات الإعدادات</h3>

<div class="box green">
<p>لأن كل تعديلاتك في <span class="t">Configuration Mode</span> بتتكتب في <span class="t">running-config</span> (جوه الـ <span class="t">RAM</span>)، لو الكهرباء قطعت قبل ما تحفظ، تعبك كله راح! عشان تحفظ شغلك في <span class="t">NVRAM</span> بنستخدم الأمر الذهبي ده من <span class="t">Privileged EXEC Mode</span>:</p>
</div>

<div class="cli">SW1# copy running-config startup-config<br>
Destination filename [startup-config]? [Press Enter]<br>
Building configuration...<br>
[OK]</div>

<div class="box red">
<div class="ttl"> إزاي تمسح إعدادات السويتش وتبدأ على نظافة في اللاب؟</div>
<p>مفيش أمر في <span class="t">Cisco IOS</span> بيمسح الـ <span class="t">running-config</span> مباشرة! الحل إنك تمسح الـ <span class="t">startup-config</span> (بأي أمر من التلاتة دول) وبعدين تعمل إعادة تشغيل (<span class="t">reload</span>):</p>
</div>

<div class="cli">
SW1# erase startup-config     ! (أو write erase أو erase nvram:)<br>
SW1# reload                   ! يعيد تشغيل السويتش بإعدادات فارغة</div>

<h2 class="sec">الخلاصة</h2>
<div class="box green">
<p>في السيشن دي اتعلمنا:</p>
<ul>
<li>إن الـ <span class="t">Console</span> هو طريقك الأول للوصول للسويتش محليًا (بإعدادات <span class="t">9600 8N1</span>)، وإن <span class="t">SSH</span> هو الخيار الآمن والمشفر للدخول عن بُعد بدل <span class="t">Telnet</span> غير المشفر.</li>
<li>التنقل بين <span class="t">User EXEC (&gt;)</span>، <span class="t">Privileged EXEC (#)</span>، <span class="t">Global Config ((config)#)</span>، والـ <span class="t">Submodes</span> باستخدام <span class="t">enable</span>، <span class="t">configure terminal</span>، <span class="t">exit</span>، و <span class="t">end / Ctrl+Z</span>.</li>
<li>الفرق بين أنواع الذاكرة الأربعة: <span class="t">RAM</span> (<span class="t">running-config</span>)، <span class="t">NVRAM</span> (<span class="t">startup-config</span>)، <span class="t">Flash</span> (<span class="t">IOS</span>)، و <span class="t">ROM</span> (<span class="t">Bootstrap</span>).</li>
<li>وأهم أمرين للحفظ وإعادة التهيئة: <span class="t">copy running-config startup-config</span> و <span class="t">erase startup-config</span> ثم <span class="t">reload</span>.</li>
</ul>
</div>

<div class="box blue">
<p>في السيشن الجاية (<span class="t">Session 2</span>) هنشوف اللي بيحصل جوه عقل السويتش بالظبط: إزاي بيتعلم الـ <span class="t">MAC Addresses</span> وبيقرر يعمل <span class="t">Forwarding</span> ولا <span class="t">Flooding</span>، وإزاي نقرأ وندير جدول <span class="t">MAC Address Table</span>!</p>
</div>

</div>
