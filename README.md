# Satr — ثيم Blogger عربي أولًا

ثيم خفيف لمدونات المحتوى: مقالات، ملخصات، أو مدونة شخصية. الوضع الداكن هو الافتراضي، والفاتح بديل بزر واحد. بلا سايدبار، بلا ودجت زائدة، وبلا أي طلب خارجي.

- **الإصدار:** 1.2.0
- **الترخيص:** MIT (ملف `LICENSE`)
- **المتطلبات:** Blogger layouts version 3 (أي مدونة حديثة)

## جديد في 1.2

- `lang` على `<html>` بقى من لغة المدونة (`expr:lang`)، مش `dir` بس.
- إعداد `share.image` (نوع string، من غير فورم في التخصيص): صورة احتياطية لـ`og:image` و`twitter:image` لما المقال ملوش صورة. تتعدّل من قيمة الـ`value` في **تعديل HTML**.
- فورم بحث في الهيدر بيستخدم صفحة نتائج المدونة نفسها.

## التركيب

1. من لوحة Blogger: **المظهر ← المزيد من الإجراءات ← استعادة**، وارفع ملف `Theme-Satr-v1.0.0.xml`.
2. أو **تعديل HTML**: الصق الملف كاملًا ثم احفظ.
3. عدّل الألوان والخطوط من **تخصيص** (Theme Designer) — كل شيء في الثيم متغيّر هناك.

## ما يمكن تغييره من لوحة Blogger

**تخصيص (Theme Designer):**

| المجموعة | المتغيّر |
| --- | --- |
| Colors | اللون الأساسي، اللون الثانوي |
| Dark mode | الخلفية، السطح، النص، النص الثانوي، الحدود |
| Light mode | الخلفية، السطح، النص، النص الثانوي، الحدود |
| Fonts and widths | خط النص، خط الكود، عرض المحتوى، عرض الصفحة، استدارة الحواف |
| Code block | خلفية بلوك الكود وحدوده |

**التخطيط (Layout):** أربعة ودجت فقط، وكلها اختيارية:

- **Header** — إن رفعت صورة شعار تظهر مكان الاسم، وإن لم ترفع يظهر الاسم مع مربع بلون البراند.
- **Navigation Menu** (LinkList) — روابط القائمة العلوية.
- **Footer Links** (LinkList) — روابط الفوتر.
- **Posts** (Blog) — لا تلمسه.

لا يوجد أي نص أو رابط أو اسم براند مكتوب داخل الثيم: كل ما يظهر يأتي من إعدادات المدونة وودجتها.

## بلوكات الكود

الثيم يكتشف `<pre>` في المقال ويضيف له شريطًا فيه اسم اللغة وزر نسخ، ويلوّن الكود تلقائيًا.

```html
<pre><code class="language-php">echo "مرحبا";</code></pre>
```

اللغات المدعومة في التلوين: `js`, `ts`, `php`, `py`, `bash`, `sh`, `json`. أي لغة أخرى تُعرض بلا تلوين — والشريط وزر النسخ يعملان معها عاديًا.

## السلاسل

المقال الذي يحمل تسمية (label) لها مقالان أو أكثر يحصل تلقائيًا على بلوك «ضمن سلسلة» بفهرس مرتب، والمقال الحالي مميّز داخله. لا إعداد مطلوب.

## الأداء والخصوصية

- **صفر طلبات خارجية:** لا خطوط ويب، لا مكتبات، لا صور.
- **جافاسكربت ~5 كيلوبايت:** تبديل الوضع، وقت القراءة، تلوين الكود، زر النسخ، فهرس السلسلة. الصفحة تعمل وتُقرأ بدونه.
- **الوضع الليلي** يُحفظ في `localStorage` ولا يلمس أي شيء آخر.
- **SEO:** `title` لكل نوع صفحة، canonical، وصف، Open Graph، Twitter card، وJSON-LD (`WebSite` في الرئيسية، وبيانات المقال من Blog widget).

## دعم اللغة

- عربي أولًا وRTL أصلي: كل المسافات والحدود مكتوبة بـlogical properties (`margin-inline`, `border-inline-start`).
- للتحويل إلى LTR: غيّر `dir` في وسم `<html>` إلى `ltr` (يأتي تلقائيًا من لغة المدونة).

## الترخيص

MIT — استخدمه وعدّله وأعد توزيعه، مع الإبقاء على ملف الترخيص.

---

# Satr — an Arabic-first Blogger theme (English)

A light Blogger theme for content blogs: articles, summaries, a personal journal. Dark mode is the default, light mode is one button away. No sidebar, no extra widgets, no external requests.

- **Version:** 1.2.0
- **License:** MIT (see `LICENSE`)
- **Requires:** Blogger layouts version 3 (any current blog)

## Install

1. In Blogger: **Theme → More actions → Restore**, then upload `Theme-Satr-v1.0.0.xml`.
2. Or **Edit HTML**: paste the whole file and save.
3. Adjust colors, fonts and widths from **Customize** (Theme Designer); everything in the theme is a variable there.

## What you can change

**Customize (Theme Designer):**

| Group | Variables |
| --- | --- |
| Colors | Main color, secondary color |
| Dark mode | Background, surface, text, muted text, borders |
| Light mode | Background, surface, text, muted text, borders |
| Fonts and widths | Body font, code font, content width, page width, corner radius |
| Code block | Code block background and border |

**Layout:** four widgets, all optional:

- **Header** — upload a logo image and it replaces the wordmark; without one, the blog title shows next to a brand-colored block.
- **Navigation Menu** (LinkList) — top navigation links.
- **Blog** — the post list and post pages.
- **Footer Links** (LinkList) — footer links.

## What's new in 1.2

- `<html>` now carries `lang` from the blog locale, not just `dir`.
- `share.image` setting (string variable, no Theme Designer form): fallback image for `og:image` and `twitter:image` when a post has none. Edit the `value` attribute in Edit HTML.
- A header search form that uses the blog's own search results page.

## Features

- Dark and light modes with a single toggle, remembered in `localStorage`.
- Reading time computed from the post body.
- Code blocks with a language label, a copy button and light syntax highlighting. If a code block has no
  `language-*` class, the theme detects bash, javascript, python or html from the code itself.
- Author box, share links, previous/next navigation and a series box built from the post's first label.
- Arabic-first: RTL by default, logical CSS properties, no negative letter-spacing so Arabic letters keep their joins.
- No external fonts, scripts or trackers.

## Screenshots

- `theme-dark.png` — home, dark mode
- `theme-light.png` — home, light mode
- `mock-post-dark.png` — post page, dark mode

## License

MIT. See `LICENSE`.

---

## External link redirect (1.1)

When a visitor clicks a link that points outside your blog, the theme shows a redirect screen inside the blog before sending them on.

- **Turn it on** from Customize → **External link redirect**: `redirect.enabled` (0 = off, 1 = on) and `redirect.delay` (countdown in seconds, 0–10).
- The screen shows the destination domain in large type, the full URL, a countdown, **اذهب الآن / Go now** and **رجوع / Back**.
- Only `http` and `https` destinations are accepted. Any other scheme (`javascript:`, `data:`, `file:`, `vbscript:`) shows an error and no link.
- Links on your own blog domain, `mailto:`, `tel:` and `#anchor` links are never intercepted.
- The outgoing link carries `rel="noopener noreferrer"`, and the page adds `<meta name="robots" content="noindex,nofollow">` so search engines do not index it as a redirect page.
- Destination text is written with `textContent`; nothing from the URL is ever injected as HTML.
- The same screen answers `?go=<url>` on any page of the blog, which is useful for links you write by hand.

Default is on with a 3 second countdown. If you never link outside your blog, turn it off.

![Redirect screen](redirect-screen.png)
