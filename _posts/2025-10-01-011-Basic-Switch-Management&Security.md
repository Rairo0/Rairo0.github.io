---
title: "011-CCNA: Basic Switch Management & Security"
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
<div class="ttl">ايه اللي هنتعلمه في السيشن ؟</div>
<p>السويتش لما بيطلع من الكرتونة بيكون شغال <span class="t">Plug-and-Play</span>، لكنه غير مؤمّن ومش تقدر تديره عن بُعد! النهارده هنتعلم الخطوات العملية الأساسية اللي أي مهندس شبكات بيعملها على كل سويتش جديد:</p>
<ul>
<li>1. تأمين الدخول المحلي (<span class="t">Console</span>) والوصول لـ <span class="t">Privileged Mode</span> (<span class="t">Enable Secret</span> وتشفير الباسوردات).</li>
<li>2. إنشاء مستخدمين محليين (<span class="t">Local Users</span>) وتفعيل الدخول الآمن عن بُعد عبر <span class="t">SSH</span>.</li>
<li>3. إعداد <span class="t">SVI Management IP</span> والـ <span class="t">Default Gateway</span> عشان نقدر نوصل للسويتش من أي شبكة.</li>
<li>4. أوامر تحسين بيئة العمل على الـ <span class="t">CLI</span> (<span class="t">logging synchronous</span>، <span class="t">exec-timeout</span>، <span class="t">no ip domain-lookup</span>، <span class="t">history size</span>).</li>
</ul>
</div>

<p>يلا بينا نبدأ.</p>

<h2 class="sec">أولاً: تأمين الدخول (<span class="t">Console, Enable Secret, Password Encryption</span>)</h2>

<h3 class="s3">1. تأمين الـ <span class="t">Console</span> والـ <span class="t">VTY Lines</span> بباسورد بسيط (<span class="t">Simple Password</span>)</h3>

<div class="box blue">
<p>افتراضيًا، اللي يوصل كابل <span class="t">Console</span> بالسويتش بيدخل من غير أي باسورد! عشان نطلب باسورد عند الدخول من الـ <span class="t">Console</span>، بندخل على <span class="t">line console 0</span> ونكتب أمرين: <span class="t">password</span> لتحديد الكلمة، و <span class="t">login</span> لتفعيل السؤال عن الباسورد.</p>
</div>

<div class="cli">
SW1(config)# line console 0<br>
SW1(config-line)# password CiscoConPass
<br>
SW1(config-line)# login
<br>
SW1(config-line)# exit</div>

<h3 class="s3">2. تأمين <span class="t">Privileged EXEC Mode</span> (<span class="t">enable secret</span> vs <span class="t">enable password</span>)</h3>

<div class="box purple">
<p>بعد ما المستخدم يدخل <span class="t">User Mode (&gt;)</span>، لو كتب <span class="t">enable</span> عشان يوصل لصلاحيات التعديل (<span class="t">#</span>)، لازم يطلب منه باسورد! عندنا أمرين في <span class="t">Cisco IOS</span>:</p>
</div>

<div class="grid">
<div class="box red">
<div class="ttl"> False <span class="t">enable password</span> (القديم — لا تستخدمه)</div>
<ul>
<li>بيخزن الباسورد كنص صريح (<span class="t">Clear Text / Type 0</span>) في الـ <span class="t">running-config</span>.</li>
<li>حتى لو شغّلت <span class="t">service password-encryption</span>، بيتشفر بـ <span class="t">Type 7</span> اللي سهل جدًا فك تشفيره بأي أداة أونلاين في ثانية!</li>
</ul>
</div>
<div class="box green">
<div class="ttl"> True <span class="t">enable secret</span> (المعتمد والآمن)</div>
<ul>
<li>بيخزن <b><span class="t">Hash</span></b> أحادي الاتجاه للباسورد (افتراضيًا <span class="t">Type 5 - MD5</span>، وفي الإصدارات الأحدث <span class="t">Type 8 - SHA-256</span> أو <span class="t">Type 9 - Scrypt</span>).</li>
<li>لو الاتنين (<span class="t">enable password</span> و <span class="t">enable secret</span>) متبرمجين مع بعض، السويتش بيتجاهل <span class="t">enable password</span> وبيستخدم <span class="t">enable secret</span> فقط!</li>
<li>ملاحظة: لو مفيش <span class="t">enable secret</span> متبرمج خالص، مستخدمي <span class="t">Telnet/SSH</span> مش هيعرفوا يدخلوا <span class="t">Enable Mode</span> أصلاً!</li>
</ul>
</div>
</div>

<div class="cli">! إعداد Enable Secret (الآمن)
SW1(config)# enable secret MyStrongSecret
<br>
! تشفير أي باسوردات نصية أخرى (زي باسورد الـ Console) لتظهر Type 7 بدل Clear Text
<br>
SW1(config)# service password-encryption</div>

<div class="box amber">
<p><b>ملحوظة امتحان:</b> أمر <span class="t">service password-encryption</span> بيشفر الباسوردات النصية فورًا، لكن لو لغيته بـ <span class="t">no service password-encryption</span>، الباسوردات القديمة بتفضل متشفرة لحد ما تغيّرها تاني.</p>
</div>

<h2 class="sec">ثانياً: المستخدمين المحليين (<span class="t">Local Users</span>) وتفعيل <span class="t">SSH</span></h2>

<div class="box blue">
<p>تخيل إن في الشركة 5 مهندسين شبكات؛ لو كلهم داخلين بنفس الباسورد البسيط (<span class="t">login</span>)، مش هتعرف مين اللي دخل وعدّل الإعدادات! الحل هو استخدام <b><span class="t">Local Usernames</span></b> (كل مهندس ليه <span class="t">Username</span> و <span class="t">Password</span> خاص بيه) مع أمر <span class="t">login local</span>، وتفعيل <b><span class="t">SSH</span></b> لتشفير الجلسة بالكامل.</p>
</div>

</div>

```mermaid
flowchart LR
    S1["1️⃣ hostname SW1"] --> S2["2️⃣ ip domain-name corp.local"]
    S2 --> S3["3️⃣ crypto key generate rsa<br/>(modulus 1024 / 2048)"]
    S3 --> S4["4️⃣ username admin secret ..."]
    S4 --> S5["5️⃣ line vty 0 15<br/>login local<br/>transport input ssh"]
```

<div class="ccna" dir="rtl">

<div class="box purple">
<div class="ttl">📋 خطوات تفعيل <span class="t">SSH</span> الـ 5 (لازم بالترتيب ده!)</div>
<div class="step"><div class="num">1</div><div><b>تغيير اسم السويتش (<span class="t">hostname</span>):</b> لأن <span class="t">IOS</span> مش هيسمحلك تولّد مفاتيح <span class="t">RSA</span> والاسم لسه الافتراضي <span class="t">Switch</span>.</div></div>
<div class="step"><div class="num">2</div><div><b>تحديد اسم النطاق (<span class="t">ip domain-name</span>):</b> السويتش بيدمج الـ <span class="t">hostname</span> مع الـ <span class="t">domain-name</span> عشان يسمّي مفتاح التشفير (مثلاً <span class="t">SW1.corp.local</span>).</div></div>
<div class="step"><div class="num">3</div><div><b>توليد مفاتيح التشفير (<span class="t">crypto key generate rsa</span>):</b> بنختار حجم مفتاح قوي (يفضل <span class="t">1024</span> أو <span class="t">2048 bits</span>، لأن <span class="t">SSHv2</span> بيحتاج على الأقل <span class="t">768 bits</span>). بمجرد توليد المفاتيح، الـ <span class="t">SSH Server</span> بيشتغل تلقائيًا!</div></div>
<div class="step"><div class="num">4</div><div><b>إنشاء مستخدم محلي (<span class="t">username ... secret</span>):</b> بنستخدم <span class="t">secret</span> عشان الباسورد يتخزن كـ <span class="t">Hash</span> مش نص صريح.</div></div>
<div class="step"><div class="num">5</div><div><b>تأمين خطوط الدخول عن بُعد (<span class="t">line vty 0 15</span>):</b> نكتب <span class="t">login local</span> عشان يطلب <span class="t">Username + Password</span>، ونكتب <span class="t">transport input ssh</span> عشان <b>نمنع <span class="t">Telnet</span></b> ونسمح بـ <span class="t">SSH</span> فقط!</div></div>
</div>

<div class="cli">SW1(config)# hostname SW1<br>
SW1(config)# ip domain-name corp.local<br>
SW1(config)# crypto key generate rsa modulus 2048<br>
SW1(config)# ip ssh version 2<br>
SW1(config)# username ahmed secret StrongPass123<br>
SW1(config)# line vty 0 15<br>
SW1(config-line)# login local<br>
SW1(config-line)# transport input ssh<br>
SW1(config-line)# exit</div>

<div class="box gray">
<div class="ttl"> أوامر التحقق من <span class="t">SSH</span></div>
<p>عشان تتأكد إن <span class="t">SSH</span> شغال صح ومين داخل على السويتش حاليًا، استخدم:</p>
</div>
<div class="cli">SW1# show ip ssh
SW1# show ssh</div>

<h2 class="sec">ثالثاً: إعداد <span class="t">SVI Management IP</span> (<span class="t">Enabling IPv4 for Remote Access</span>)</h2>

<div class="box blue">
<p>سؤال ذكي جدًا: "إحنا عارفين إن السويتش جهاز <span class="t">Layer 2</span>، ومش بيحتاج <span class="t">IP</span> عشان ينقل الـ <span class="t">Frames</span> بين الأجهزة... أمال ليه بنديله <span class="t">IP Address</span>؟"</p>
<p><b>الإجابة:</b> عشان تقدر تدير السويتش عن بُعد بـ <span class="t">SSH</span> أو <span class="t">Telnet</span> أو تعمل عليه <span class="t">Ping</span>! السويتش هنا بيتصرف كأنه <b><span class="t">Host</span></b> عادي على الشبكة محتاج 3 حاجات: <span class="t">IP Address</span>، <span class="t">Subnet Mask</span>، و <span class="t">Default Gateway</span>.</p>
</div>

<div class="box purple">
<div class="ttl"> يعني إيه <span class="t">SVI (Switch Virtual Interface)</span>؟</div>
<p>على سويتش <span class="t">Layer 2</span>، مينفعش تحط <span class="t">IP Address</span> مباشرة على بورت فيزيائي زي <span class="t">Fa0/1</span>! بدل كده بنحط الـ <span class="t">IP</span> على واجهة وهمية داخلية اسمها <span class="t">SVI</span>، وهي <span class="t">interface vlan 1</span> (أو أي <span class="t">Management VLAN</span> تانية هنعرفها في <span class="t">Session 5</span>).</p>
<p><b>معلومة مهمة:</b> واجهة <span class="t">interface vlan 1</span> بتيجي <span class="t">shutdown</span> افتراضيًا، فلازم تكتب تحتها <span class="t">no shutdown</span>!</p>
</div>

<div class="cli">! إعداد IP ثابت (Static) على الـ SVI<br>
SW1(config)# interface vlan 1<br>
SW1(config-if)# ip address 192.168.1.2 255.255.255.0<br>
SW1(config-if)# no shutdown<br>
SW1(config-if)# exit<br>

! إعداد الـ Default Gateway (في Global Config Mode — مهم لو بتديره من شبكة تانية!)
<br>
SW1(config)# ip default-gateway 192.168.1.1<br>
<br>
! (اختياري) لو عايز السويتش ياخد IP و Gateway تلقائيًا من DHCP Server:
! <br>
SW1(config-if)# ip address dhcp</div>

<div class="cli">! أوامر التحقق من إعدادات الـ IP والـ SVI<br>
SW1# show interfaces vlan 1<br>
SW1# show ip interface brief<br>
SW1# show ip default-gateway</div>

<h2 class="sec">رابعاً: أوامر تحسين بيئة العمل (<span class="t">Miscellaneous Lab &amp; Admin Settings</span>)</h2>

<div class="box green">
<p>وأنت شغال على الـ <span class="t">CLI</span> في اللاب أو في الشغل، في 4 أوامر بسيطة هتخلي حياتك أسهل بكتير وتمنع الإزعاج:</p>
</div>

<div class="tbl"><table class="osi">
<thead><tr><th>Command</th><th>Mode</th><th>Why We Use It (الفائدة العملية)</th></tr></thead>
<tbody>
<tr class="blue"><td class="mono">logging synchronous</td><td class="mono">line con 0 / vty</td><td>بيمنع رسائل الـ <span class="t">Syslog</span> اللي بتطلع فجأة إنها تقطع الأمر اللي أنت بتكتبه؛ بيكررلك سطر الأمر نظيف تحت الرسالة.</td></tr>
<tr class="purple"><td class="mono">exec-timeout 10 0</td><td class="mono">line con 0 / vty</td><td>بيحدد وقت الخمول (دقائق وثواني) قبل ما السويتش يخرجك تلقائيًا للأمان (الافتراضي 10 دقائق). في اللاب أحيانًا بنخليها <span class="t">0 0</span> (لا يخرج أبدًا — ممنوع في الشركات!).</td></tr>
<tr class="amber"><td class="mono">no ip domain-lookup</td><td class="mono">Global (config)</td><td>لو كتبت أمر غلط بالصدفة، السويتش افتراضيًا بيفتكره اسم موقع وبيقف 30 ثانية يحاول يعمل <span class="t">DNS Lookup</span>! الأمر ده بيلغي التأخير المزعج ده فورًا.</td></tr>
<tr class="green"><td class="mono">history size 50</td><td class="mono">line con 0 / vty</td><td>بيزود عدد الأوامر المحفوظة في الـ <span class="t">History Buffer</span> (الافتراضي 10 أوامر فقط). وللجلسة الحالية بس بنستخدم <span class="t">terminal history size 50</span>.</td></tr>
</tbody>
</table></div>

<div class="cli">SW1(config)# no ip domain-lookup<br>
SW1(config)# line console 0<br>
SW1(config-line)# logging synchronous<br>
SW1(config-line)# exec-timeout 5 0<br>
SW1(config-line)# history size 50<br>
SW1(config-line)# exit</div>

<h2 class="sec">الخلاصة</h2>
<div class="box green">
<ul>
<li>دايمًا استخدم <span class="t">enable secret</span> (لأنه <span class="t">Hashed</span>) و <span class="t">username ... secret</span> مع <span class="t">login local</span>، وفعل <span class="t">service password-encryption</span> لتشفير باقي الباسوردات النصية.</li>
<li>تفعيل <span class="t">SSH</span> بيحتاج 5 خطوات: <span class="t">hostname</span>، <span class="t">ip domain-name</span>، <span class="t">crypto key generate rsa</span>، <span class="t">username</span>، و <span class="t">line vty</span> مع <span class="t">login local</span> و <span class="t">transport input ssh</span>.</li>
<li>لإدارة السويتش عن بُعد بنديله <span class="t">IP</span> على الـ <span class="t">SVI (interface vlan 1)</span> مع <span class="t">no shutdown</span> و <span class="t">ip default-gateway</span>.</li>
<li>أوامر <span class="t">logging synchronous</span> و <span class="t">no ip domain-lookup</span> و <span class="t">exec-timeout</span> بتحسن تجربة العمل والأمان على الـ <span class="t">CLI</span>.</li>
</ul>
</div>

<div class="box blue">
<p>في السيشن الجاية (<span class="t">Session 4</span>) هننزل على الـ <span class="t">Switch Interfaces</span> نفسها: إزاي نبرمج السرعة والـ <span class="t">Duplex</span> والوصف، ونفهم حالات البورت (<span class="t">err-disabled</span> وغيرها) ونحل مشاكل <span class="t">Layer 1</span> و <span class="t">Autonegotiation</span>!</p>
</div>

</div>
