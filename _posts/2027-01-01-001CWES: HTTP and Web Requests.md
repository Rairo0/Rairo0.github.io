---
title: "001CWES: HTTP and Web Requests"
date: 2027-01-01
categories: [CWES]
tags: [CWES, HTTP]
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
<div class="ttl">ماذا سنتعلم في هذه السيشن؟</div>
<p><b>[Slide 01 — HTTP and Web Requests]</b></p>
<p>أهلاً بيك! قبل ما تختبر أي موقع لازم تفهم هو بيتكلم إزاي، وده موضوعنا النهارده. والكورس ده تحضير مستقل لـ CWES، مش تابع لـ Hack The Box ولا معتمد منها.</p>
</div>

<div class="box blue">
<div class="ttl">خطة السيشن</div>
<p><b>[Slide 02 — Session Objectives]</b></p>
<p>النهارده هنتعلم:</p>
<ul>
<li>1. يعني إيه <span class="t">HTTP</span> وإزاي الـ <span class="t">URL</span> متركب.</li>
<li>2. ليه <span class="t">HTTPS</span> مهم وإزاي بيشتغل.</li>
<li>3. إزاي تقرأ الـ <span class="t">Request</span> والـ <span class="t">Response</span> بـ <span class="t">cURL</span> و <span class="t">DevTools</span>.</li>
</ul>
</div>

<p>يلا بينا نبدأ.</p>

<h2 class="sec">أولاً: يعني إيه <span class="t">HTTP</span>؟</h2>

<div class="box blue">
<div class="ttl">الفكرة</div>
<p><b>[Slide 03 — What Is HTTP?]</b></p>
<p>تخيل إنك في مطعم: إنت بتطلب، والمطبخ بيجهز، والأكل بيرجعلك. ده بالظبط <span class="t">HTTP (HyperText Transfer Protocol)</span>: الـ <span class="t">Client</span> (المتصفح أو <span class="t">cURL</span>) بيطلب <span class="t">Resource</span>، والـ <span class="t">Server</span> بيعالج الطلب ويرد بيه.</p>
<p>هو بروتوكول على مستوى الـ <span class="t">Application</span>، وكلمة <span class="t">Hypertext</span> معناها نص فيه لينكات لموارد تانية. البورت الافتراضي <span class="t">80</span>، بس ممكن يتغير من إعدادات السيرفر، فمتفترضش إن مفيش ويب على بورت تاني!</p>
</div>

<div class="box purple">
<div class="ttl">تشريح الـ URL</div>
<p><b>[Slide 04 — Anatomy of a URL]</b></p>
<p>الـ <span class="t">URL</span> عامل زي العنوان الكامل: مش بس العمارة، ده الدور والشقة كمان. بص على المثال اللي على الشاشة من الشمال لليمين:</p>
<ul>
<li><b><span class="t">Scheme</span></b>: البروتوكول، <span class="t">http</span> أو <span class="t">https</span>، وبعده <span class="t">://</span>.</li>
<li><b><span class="t">User Info</span></b>: اختياري، يوزر وباسورد وبعدهم <span class="t">@</span>.</li>
<li><b><span class="t">Host</span></b>: السيرفر نفسه، اسم أو <span class="t">IP</span>.</li>
<li><b><span class="t">Port</span></b>: لو مكتبتوش بيبقى <span class="t">80</span> في <span class="t">http</span> و <span class="t">443</span> في <span class="t">https</span>.</li>
<li><b><span class="t">Path</span></b>: الملف أو الفولدر المطلوب، ولو مفيش بيرجع الصفحة الافتراضية زي <span class="t">index.html</span>.</li>
<li><b><span class="t">Query String</span></b>: بتبدأ بـ <span class="t">?</span> وفيها <span class="t">parameter</span> وقيمته، ولو أكتر من واحد بنفصل بـ <span class="t">&</span>. ركز معاها كـ pentester، لأنها input إنت بتتحكم فيه.</li>
<li><b><span class="t">Fragment</span></b>: اللي بعد <span class="t">#</span>، المتصفح بيستخدمه عشان ينط لجزء في الصفحة، وبيتعالج عندك إنت مش على السيرفر.</li>
</ul>
<p>الأساسي اللي مينفعش من غيره هو الـ <span class="t">Scheme</span> والـ <span class="t">Host</span>.</p>
</div>

<div class="box blue">
<div class="ttl">  الرحلة من العنوان للصفحة</div>
<p><b>[Slide 05 — HTTP Flow]</b></p>
<p>طب إيه اللي بيحصل لما تكتب <span class="t">inlanefreight.com</span> وتدوس Enter؟ 5 خطوات:</p>
<ul>
<li>1. السيرفر مينفعش نكلمه بالاسم، محتاجين <span class="t">IP</span>. فالمتصفح بيبص الأول في ملف <span class="t">/etc/hosts</span>.</li>
<li>2. لو ملقاش، بيسأل <span class="t">DNS Server</span> وهو يرد بالـ <span class="t">IP</span>.</li>
<li>3. المتصفح بيبعت <span class="t">GET /</span> على بورت <span class="t">80</span>.</li>
<li>4. السيرفر بيستقبل، والافتراضي إنه يقرأ ملف الـ <span class="t">index.html</span>.</li>
<li>5. بيرد بالمحتوى ومعاه <span class="t">200 OK</span>، والمتصفح يعمله <span class="t">Render</span>.</li>
</ul>
</div>

<div class="box amber">
<div class="ttl">من اللابات</div>
<p>تقدر تضيف سطر في <span class="t">/etc/hosts</span> فيه الـ <span class="t">IP</span> وبعده اسم الدومين، وده هتحتاجه لما يكون الهدف ملوش <span class="t">DNS</span>.</p>
</div>

<div class="box purple">
<div class="ttl">أول تعامل مع cURL</div>
<p><b>[Slide 06 — cURL Basics]</b></p>
<p>المتصفح بيجمّلك الصفحة، لكن إحنا عايزين نشوف الخام. هنا بييجي دور <span class="t">cURL</span>: أداة <span class="t">command line</span> تنفع للسكريبتات والأوتوميشن.</p>
<ul>
<li><span class="t">curl http://info.cern.ch/</span> بيطبعلك الـ <span class="t">HTML</span> زي ما هو. ده موقع أول صفحة ويب في التاريخ، من <span class="t">CERN</span>.</li>
<li><span class="t">-O</span> بيحفظ الملف بنفس اسمه على السيرفر، و <span class="t">-o</span> بتختار إنت الاسم.</li>
<li><span class="t">-s</span> بيخفي عداد التحميل، ومفيد جدًا جوه السكريبتات.</li>
<li><span class="t">-h</span> للمساعدة، و <span class="t">--help all</span> للتفاصيل، و <span class="t">man curl</span> للمانيوال كله.</li>
</ul>
</div>

<h2 class="sec">ثانياً: <span class="t">HTTPS</span></h2>

<div class="box red">
<div class="ttl">المشكلة</div>
<p><b>[Slide 07 — HTTP vs HTTPS]</b></p>
<p>عيب <span class="t">HTTP</span> الخطير إن كل حاجة <span class="t">Clear Text</span>. تخيل إنك بتعمل Login على واي فاي كافيه، وحد على نفس الشبكة بيعمل <span class="t">Capture</span>: هيقرأ اليوزر والباسورد زي ما كتبتهم! ده هجوم <span class="t">MiTM (Man-in-the-Middle)</span>.</p>
<p>الحل <span class="t">HTTPS</span>: البيانات بتتشفر، فاللي يعترضها يشوف stream مش مفهوم. وتعرفه من <span class="t">https://</span> وعلامة القفل، وبورته <span class="t">443</span>.</p>
<p>بس خلي بالك: التشفير ده مش بيغطي سؤال الـ <span class="t">DNS</span>. لو الـ <span class="t">DNS</span> عندك <span class="t">Clear Text</span>، اسم الموقع اللي بتزوره ممكن يبان. الحل <span class="t">Encrypted DNS</span> (زي <span class="t">DoH</span> أو <span class="t">DoT</span>) أو <span class="t">VPN</span>. ومجرد إنك تكتب <span class="t">8.8.8.8</span> أو <span class="t">1.1.1.1</span> مش كفاية، لازم تفعّل التشفير نفسه.</p>
</div>

<div class="box purple">
<div class="ttl">خطوات الاتصال</div>
<p><b>[Slide 08 — HTTPS Flow]</b></p>
<p>لو كتبت <span class="t">http://</span> لموقع بيفرض <span class="t">HTTPS</span>:</p>
<ul>
<li>1. الطلب بيروح الأول على بورت <span class="t">80</span>.</li>
<li>2. السيرفر يرد <span class="t">301 Moved Permanently</span> ويحولك على <span class="t">443</span>.</li>
<li>3. المتصفح يبعت <span class="t">Client Hello</span> بمعلومات عنه.</li>
<li>4. السيرفر يرد <span class="t">Server Hello</span> ومعاه الـ <span class="t">Certificate</span>.</li>
<li>5. المتصفح يتأكد من الشهادة، ويتم الـ <span class="t">Key Exchange</span>. والسيرفر ممكن يطلب شهادة من العميل، بس ده في حالة <span class="t">Mutual TLS</span> بس.</li>
<li>6. بعد الـ <span class="t">Handshake</span> بيكمل <span class="t">HTTP</span> عادي، بس متشفر.</li>
</ul>
</div>

<div class="box amber">
<div class="ttl">HTTP Downgrade</div>
<p>المهاجم ممكن يحط <span class="t">Proxy</span> في النص ويحاول ينزل الاتصال لـ <span class="t">HTTP</span>. أغلب المتصفحات والسيرفرات الحديثة بتحمي من ده.</p>
</div>

<div class="box gray">
<div class="ttl">الشهادات مع cURL</div>
<p><b>[Slide 09 — HTTPS with cURL]</b></p>
<p><span class="t">cURL</span> بيعمل الـ <span class="t">Handshake</span> لوحده. لكن لو الشهادة غلط أو منتهية بيقف ويطلعلك <span class="t">curl: (60)</span>، عشان يحميك من <span class="t">MiTM</span>. في اللاب بتاعك، لو الشهادة مش مظبوطة، استخدم <span class="t">-k</span> عشان يتخطى الفحص.</p>
<p><b>تحذير:</b> <span class="t">-k</span> للتجارب واللابات بس، لأنك كده بتلغي الحماية.</p>
</div>

<h2 class="sec">ثالثاً: الـ <span class="t">Request</span> والـ <span class="t">Response</span></h2>

<div class="box blue">
<div class="ttl">شكل الطلب</div>
<p><b>[Slide 10 — HTTP Request]</b></p>
<p>أي تواصل هو طلب ورد. أول سطر في الطلب فيه 3 حاجات بينهم مسافات: <span class="t">Method</span> (عايز تعمل إيه، هنا <span class="t">GET</span>)، و <span class="t">Path</span> (على أنهي مورد، وممكن معاه <span class="t">Query String</span>)، و <span class="t">Version</span>.</p>
<p>بعده الـ <span class="t">Headers</span> على شكل اسم وقيمة: <span class="t">Host</span> الموقع المقصود، <span class="t">User-Agent</span> مين اللي بيطلب، <span class="t">Cookie</span> بتشيل هنا الـ <span class="t">Session ID</span>. وبعدين سطر فاضي يقفل الـ <span class="t">Headers</span>، وممكن بعده <span class="t">Body</span> فيه بيانات.</p>
<p>ملحوظة: <span class="t">HTTP/1.x</span> بيتبعت نص مقروء، لكن <span class="t">HTTP/2</span> بيتبعت <span class="t">Binary</span>.</p>
</div>

<div class="box green">
<div class="ttl">شكل الرد</div>
<p><b>[Slide 11 — HTTP Response]</b></p>
<p>أول سطر في الرد: الـ <span class="t">Version</span> والـ <span class="t">Status Code</span>، زي <span class="t">200 OK</span>. بعده الـ <span class="t">Headers</span>: <span class="t">Server</span> نوع السيرفر (معلومة مهمة في الـ <span class="t">Recon</span>)، و <span class="t">Set-Cookie</span> السيرفر بيديك <span class="t">Cookie</span>، و <span class="t">Content-Type</span> نوع المحتوى.</p>
<p>وبعد سطر فاضي ييجي الـ <span class="t">Body</span>: غالبًا <span class="t">HTML</span>، وممكن <span class="t">JSON</span> أو صور أو <span class="t">CSS</span> أو سكريبتات أو <span class="t">PDF</span>.</p>
</div>

<div class="box purple">
<div class="ttl">شوف بنفسك</div>
<p><b>[Slide 12 — Inspecting Traffic]</b></p>
<p>ضيف <span class="t">-v</span> على <span class="t">cURL</span> وهتشوف المحادثة كلها: السطور اللي قبلها <span class="t">></span> إنت اللي بعتها، واللي قبلها <span class="t"><</span> جاية من السيرفر. ولو الرد <span class="t">401 Unauthorized</span> يبقى المورد محتاج صلاحية. وجرب <span class="t">-vvv</span> بنفسك لتفاصيل أكتر.</p>
<p>وفي المتصفح دوس <span class="t">F12</span> أو <span class="t">Ctrl+Shift+I</span>، وافتح تاب <span class="t">Network</span> واعمل Refresh. هتلاقي كل طلب بالـ <span class="t">Status</span> والـ <span class="t">Method</span> والـ <span class="t">Path</span>، وتقدر تفلتر بالـ <span class="t">URL</span>. افتح أي طلب، وبص على <span class="t">Response</span> وبعدين <span class="t">Raw</span> عشان تشوف الكود من غير <span class="t">Render</span>.</p>
</div>

<h2 class="sec">الخلاصة</h2>

<div class="box green">
<div class="ttl">اللي طلعنا بيه</div>
<p><b>[Slide 13 — Session Summary]</b></p>
<ul>
<li>1. <span class="t">HTTP</span> طلب ورد، والـ <span class="t">URL</span> بيحدد البروتوكول والسيرفر والمورد.</li>
<li>2. <span class="t">HTTPS</span> بيشفر الاتصال، و <span class="t">-k</span> للتجارب بس.</li>
<li>3. أي رسالة: أول سطر، <span class="t">Headers</span>، سطر فاضي، <span class="t">Body</span>.</li>
</ul>
</div>

<div class="box blue">
<div class="ttl">اللي جاي</div>
<p>في السيشن الجاية (<span class="t">Session 2</span>) هنفتح الـ <span class="t">Headers</span> والـ <span class="t">Methods</span> والـ <span class="t">Status Codes</span>. طب تفتكر السيرفر بيعرف إزاي إنت عايز تقرأ ولا تعدّل؟</p>
</div>

</div>
