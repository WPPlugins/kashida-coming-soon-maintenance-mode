=== Kashida Coming Soon & Maintenance Mode ===
Contributors: mrwanbg
Tags: coming-soon, maintenance-mode, under-construction, coming-soon-page, website-maintenance
Requires at least: 5.8
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.2.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Create customizable Coming Soon and Maintenance pages with secure private preview links for clients.

== Description ==

Kashida Coming Soon & Maintenance Mode gives you control over what visitors see while your website is being built, updated or maintained. Display a branded public page while administrators continue working normally and clients can privately browse the real website through a secure preview link.

Choose the page-building method that fits your workflow: customize the built-in template using the plugin settings, or select an existing published page created with your preferred WordPress editor or page builder.

The design controls let you tailor backgrounds, colors, typography and animated visual effects, with a responsive Live Preview for desktop, tablet and mobile.

= Key Features =

* **Coming Soon, Maintenance and Under Construction:** Enable or disable the public maintenance experience with one master switch.
* **Secret Client Preview Link:** Generate a private link that lets a client browse the actual website without a WordPress account or shared password. Copy or regenerate the link at any time; regeneration revokes previous links and sessions.
* **Configurable Preview Sessions:** Choose 12 hours, 24 hours, 3 days, 7 days or Unlimited (browser-session cookie).
* **Two Design Modes:**
  * **Built-in Template:** Create and customize the page directly from the plugin settings.
  * **Custom Page (Page Builder Mode):** Display any published WordPress page created with the block editor or a page builder. No shortcode is required.
* **Page Content:** Add your logo, headline, rich-text description, phone number, WhatsApp number, email address and physical address.
* **Social Media Links:** Add links to social profiles, including Facebook, Instagram, X, LinkedIn, YouTube, TikTok and Telegram.
* **Custom Links:** Add additional links with custom labels and icons, including website, email, WhatsApp, phone or any URL.
* **Background Options:** Choose a solid color, gradient, image with overlay, or video background using MP4, YouTube or Vimeo. A fallback image can be used with video backgrounds.
* **Interactive Visual Effects:** Add Network Particles, Floating Particles, Mouse Spotlight, Aurora or Animated Gradient effects. Effects are configurable independently from the selected background.
* **Color Customization:** Control the primary text, secondary text, content card, button background, button text and social icon colors.
* **Typography Controls:** Select Google Fonts, configure font weights and adjust headline, body and button text sizes.
* **Live Preview:** Preview changes, including unsaved settings, in Desktop, Tablet and Mobile layouts.
* **Responsive and RTL Ready:** The public page adapts to screen sizes and follows the active WordPress language direction.
* **Admin Bar Status:** See whether Maintenance Mode is active from the WordPress admin bar.
* **Temporary Search Engine Signals:** Public frontend and REST API requests receive HTTP 503 responses, Retry-After and noindex directives while maintenance is enabled. Administrators and valid client-preview sessions retain access.
* **Reduced Motion Support:** Visual effects respect the visitor's reduced-motion preference, with an optional setting for full motion.

= External Services =

This plugin can connect to the following third-party services. These connections are made only when the corresponding feature is enabled or the relevant administration page is opened.

* **Google Fonts** (`fonts.googleapis.com` and `fonts.gstatic.com`): When a Google font is selected, the visitor's browser requests the font stylesheet and font files to display the maintenance page. These requests disclose the visitor's IP address and standard browser/request information to Google. No form data, preview token or plugin settings are sent by the plugin. This connection is not made when no Google font is selected.
  * Terms of Service: https://policies.google.com/terms
  * Privacy Policy: https://policies.google.com/privacy

* **YouTube** (`www.youtube-nocookie.com`): If an administrator selects a YouTube video background, the visitor's browser loads the embedded YouTube player. YouTube/Google may receive the visitor's IP address, browser/device information and standard request data. The video provider may also use its own technologies as described in its policies. This connection is not made when YouTube is not selected as the video background.
  * Terms of Service: https://www.youtube.com/t/terms
  * Privacy Policy: https://policies.google.com/privacy

* **Vimeo** (`player.vimeo.com`): If an administrator selects a Vimeo video background, the visitor's browser loads the Vimeo player. Vimeo may receive the visitor's IP address, browser/device information and standard request data. Vimeo may also use cookies or similar technologies as described in its policies. This connection is not made when Vimeo is not selected as the video background.
  * Terms of Service: https://vimeo.com/legal
  * Privacy Policy: https://vimeo.com/legal/privacy/policy

* **Google Maps** (`www.google.com/maps`): If the administrator adds a contact address and a visitor clicks the Location button, the visitor's browser opens a Google Maps search URL containing that address. Google receives the visitor's IP address and standard browser/request information, and the address included in the search URL. This connection is made only when the visitor clicks the Location button.
  * Terms of Service: https://maps.google.com/help/terms_maps/?hl=en&privacySource=1
  * Privacy Policy: https://policies.google.com/privacy

* **WordPress.org Plugin Information API** (`api.wordpress.org`): When an administrator opens the plugin's Help page and the cached plugin list has expired, the plugin requests public plugin-directory information to display other plugins published by the author. The request is sent from the website server and includes the server's IP address, standard HTTP request metadata, and the public WordPress.org author username (`mrwanbg`) used to retrieve the listing. The response is cached locally for one day, with a stale fallback cache. No visitor information, maintenance settings, secret preview token or client session data is sent. WordPress.org does not publish separate Terms of Service specifically for this public plugin information API; the following official resources explain the applicable directory guidelines and privacy practices.
  * Plugin Directory Guidelines: https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/
  * Privacy Policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the `kashida-coming-soon-maintenance-mode` folder to `/wp-content/plugins/`, or install the ZIP via Plugins > Add New > Upload Plugin.
2. Activate the plugin. You will be taken to the General settings page.
3. Enable Maintenance Mode and save your settings.
4. Copy the Secret Client Preview Link and share it with your client when private review access is needed.
5. Configure the page content and design, or select a published Custom Page.

== Frequently Asked Questions ==

= How does the Secret Client Preview Link work? =
Opening the link verifies a secret token, sets a secure, HttpOnly session cookie and redirects to the same URL without the token. The client can then browse the website until the configured session expires or the link is regenerated.

= Does the client need a WordPress account? =
No. The client uses the private preview link. No WordPress user account or shared password is required.

= Can I revoke a preview link? =
Yes. Regenerate the link from the General tab. This revokes the previous link and all existing client preview sessions.

= Will Maintenance Mode affect search engine indexing? =
Public frontend and REST API requests receive HTTP 503 with Retry-After and noindex directives to signal temporary unavailability. Maintenance periods should be kept as short as practical.

= Can I use Elementor, Bricks, Divi, WPBakery or another page builder? =
Select Custom Page mode and choose a published page. WordPress renders that page using the active theme and builder. Compatibility with every builder and theme has not been verified in this release; test your own setup before enabling Maintenance Mode.

= Does it work with caching plugins and CDNs? =
The plugin sends no-cache headers and sets DONOTCACHEPAGE, DONOTCACHEOBJECT and DONOTCACHEDB. A plugin cannot control server-level or CDN caches. If you use one, bypass the cache for requests containing the cookie `kcsmm_preview_session` or the query parameter `kc`, and do not cache 503 responses. For example, create a Cloudflare Cache Rule to bypass cache when the cookie name contains `kcsmm_preview_session`, or configure the equivalent Nginx `fastcgi_cache_bypass` and `fastcgi_no_cache` conditions for `$cookie_kcsmm_preview_session` and `$arg_kc`.

= Does it support RTL languages? =
Yes. The public page follows the active WordPress language direction. The plugin is translation ready.

= What happens when I deactivate or delete the plugin? =
Deactivation turns Maintenance Mode off and revokes preview sessions; settings are kept. Deleting the plugin removes its settings and data. Media Library files are never deleted.

== Screenshots ==

1. Plugin overview and key features.
2. General settings, Maintenance Mode switch, Secret Client Preview Link and design mode selection.
3. Content settings, logo, page message, contact details, social profiles and custom links with Live Preview.
4. Design settings, color controls, background options, visual effects and typography.
5. Color and typography customization with Google Fonts and font-size controls.
6. Background types and interactive visual effects.
7. Secret Client Preview Link and the two available design modes.

== Changelog ==

= 1.2.0 =
* Added the Background Effects section in Design: Network Particles, Floating Particles, Mouse Spotlight, Aurora and Animated Gradient, with a live animated gallery and instant Live Preview.
* Public REST API requests now receive HTTP 503 during maintenance; administrators and valid client-preview sessions retain access.
* Frontend video behavior and admin-bar styling are loaded from dedicated local assets.
* Effects respect reduced motion with a calmer (never frozen) version; an optional switch enables full motion.
* Hover effects for the logo, contact icons, links and social icons remain gently active when reduced motion is enabled.
* Added underline and ring hover effects, plus tap feedback on touch devices.

= 1.1.0 =
* Moved the Custom Page selector to General and removed the separate Custom Page tab.
* Added a full-width settings layout.
* Added Custom Links for website, email, WhatsApp, phone and any URL.
* Added a short preview link (`?kc=`) with failed-attempt rate limiting.
* Updated the admin menu name and icon.

= 1.0.0 =
* Initial release.

== Upgrade Notice ==

= 1.2.0 =
Adds interactive background effects and improved hover/touch feedback. Existing settings are preserved.

= 1.0.0 =
Initial release.

== الوصف بالعربية ==

توفر إضافة **Kashida Coming Soon & Maintenance Mode** طريقة احترافية لإخفاء الموقع مؤقتاً أثناء التطوير أو الصيانة، مع عرض صفحة مخصصة للزوار وإتاحة معاينة الموقع الفعلي للعملاء عبر رابط خاص وآمن، دون الحاجة إلى إنشاء حساب مستخدم أو مشاركة كلمة مرور.

يمكنك إنشاء الصفحة من خلال القالب المدمج القابل للتخصيص بالكامل، أو استخدام صفحة منشورة مسبقاً تم تصميمها باستخدام محرر ووردبريس أو أحد إضافات بناء الصفحات.

= أبرز المميزات =

* تفعيل وتعطيل وضع الصيانة من مفتاح واحد، مع مؤشر للحالة في شريط إدارة ووردبريس.
* رابط معاينة خاص للعميل، مع إمكانية نسخه أو إعادة إنشائه وإلغاء الروابط والجلسات السابقة.
* تحديد مدة جلسة معاينة العميل: 12 ساعة، 24 ساعة، 3 أيام، 7 أيام أو غير محدودة حتى انتهاء جلسة المتصفح.
* طريقتان لتصميم الصفحة:
  * **Built-in Template:** إنشاء صفحة قيد الإنشاء وتخصيص محتواها وتصميمها من داخل الإضافة.
  * **Custom Page (Page Builder Mode):** استخدام أي صفحة منشورة تم تصميمها باستخدام Gutenberg أو Elementor أو Bricks أو Divi أو WPBakery وغيرها.
* تخصيص الشعار والعنوان الرئيسي والوصف ومعلومات الاتصال، بما في ذلك الهاتف وواتساب والبريد الإلكتروني والعنوان.
* إضافة روابط الشبكات الاجتماعية والروابط المخصصة مع تحديد التسميات والأيقونات.
* خلفيات متعددة: لون ثابت، تدرج لوني، صورة، أو فيديو MP4 وYouTube وVimeo، مع إمكانية استخدام صورة بديلة للفيديو.
* مؤثرات بصرية تفاعلية: Network Particles وFloating Particles وMouse Spotlight وAurora وAnimated Gradient.
* تحكم كامل في ألوان النصوص والخلفيات والأزرار وأيقونات التواصل.
* تخصيص الخطوط باستخدام Google Fonts، مع التحكم في أوزان الخطوط وأحجام العناوين والنصوص والأزرار.
* معاينة مباشرة للتصميم على الكمبيوتر والتابلت والهاتف، بما في ذلك التغييرات غير المحفوظة.
* تصميم متجاوب بالكامل ودعم اتجاهي RTL وLTR وجاهزية الترجمة.
* إرسال استجابة HTTP 503 للزوار ومحركات البحث أثناء الصيانة، مع ترويسات Retry-After وnoindex.
* دعم إعدادات تقليل الحركة لتوفير تجربة أكثر ملاءمة للزوار.

= طريقة الاستخدام =

1. ثبّت الإضافة وفعّلها من لوحة تحكم ووردبريس.
2. فعّل Maintenance Mode من تبويب General واحفظ الإعدادات.
3. خصّص المحتوى والتصميم، أو اختر صفحة منشورة لاستخدامها كصفحة صيانة.
4. انسخ رابط المعاينة الخاص وشاركه مع العميل عند الحاجة.
5. عند الانتهاء من التطوير، عطّل وضع الصيانة ليصبح الموقع متاحاً للزوار.

= ملاحظات =

* رابط معاينة العميل لا يتطلب حساب ووردبريس.
* إعادة إنشاء الرابط تلغي الرابط السابق وجلسات المعاينة المرتبطة به.
* قد تتطلب إضافات التخزين المؤقت أو خدمات CDN إعداد استثناءات خاصة لضمان عمل وضع الصيانة وروابط المعاينة بصورة صحيحة.
* الإضافة لا تحذف ملفات الوسائط من مكتبة ووردبريس عند حذفها.
