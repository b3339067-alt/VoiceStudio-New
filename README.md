# Voice Studio Pro - Android Native Audio Recorder & Effects Studio
تطبيق أندرويد أصلي (Kotlin) لتسجيل الصوت بميكروفون الهاتف الحقيقي ومعالجة رقمية حية، بالإضافة إلى استوديو المؤثرات وتحسين الصوت (Voice Effects / Audio Enhancement):

## ميزات التطبيق:
1. تسجيل بميكروفون الهاتف الفعلي (AudioRecord VOICE_RECOGNITION).
2. معالجات عتادية مدمجة (NoiseSuppressor, AcousticEchoCanceler, AutomaticGainControl).
3. شاشة الموجة الصوتية الحية (WaveformView.kt):
   - تعتمد على عينات AudioRecord الحقيقية بدون بيانات عشوائية.
   - الصمت = خط قرب المنتصف، الكلام الهادئ = موجة صغيرة، الكلام العالي = موجة أكبر ديناميكية.
   - حساب مستوى الصوت بوحدة dB وعرض أعلى ذروة (Peak Hold).
   - تحكم كامل بالمزلجات: الحساسية (Sensitivity)، النعومة (Smoothing)، التكبير والعرض (Zoom).
   - زر التجميد (Freeze) لتجميد العرض فقط مع استمرار التسجيل.
   - زر إعادة الضبط (Reset) لإرجاع الإعدادات للوضع الافتراضي.
4. استوديو المؤثرات الصوتية وتحسين الصوت (AudioEnhancer.kt):
   - Noise Reduction مع تحكم كامل بالشدة (0-100%).
   - Equalizer ثلاثي النطاقات (Bass 130Hz, Mid 1100Hz, Treble 6500Hz).
   - Voice Compressor لموازنة درجات الصوت التلقائية.
   - Speech Clarity / Presence لتعزيز وضوح مخارج الحروف.
   - Studio Reverb اختياري لمحاكاة عمق غرفة الاستوديو.
   - استماع ومقارنة A/B فورية (زر Original وزر Enhanced).
   - حفظ النسخة المُحسّنة كملف WAV جديد عالي النقاء.
5. ترجمة ودبلجة الصوت للغات الأجنبية (VoiceTranslator.kt):
   - تحويل الصوت المسجل بالعربية إلى الإنجليزية والفرنسية والإسبانية والألمانية والتركية وغيرها (أكثر من 12 لغة أجنبية).
   - تفريغ الكلام المسموع والترجمة الفورية السياقية.
   - نطق صوتي ودبلجة بالذكاء الاصطناعي بنبرات استوديو متعددة.
   - استماع فوري للصوت المترجم وحفظه كملف WAV جديد في ذاكرة الهاتف.
6. مغير طابع ونبرة الصوت الاحترافي (VoiceChanger.kt):
   - معالجة صوتية حقيقية 100% تعتمد على صوت الميكروفون الفعلي.
   - Pitch Shifting حقيقي عبر Time-Domain Granular Overlap-Add بدون تسريع أو إبطاء سرعة الكلام.
   - Formant Shifting لتغيير رنين تجاويف الحنجرة وتغيير طابع الصوت البشري تشريحياً.
   - Parametric EQ ثلاثي النطاقات (الدفء Warmth، الحضور، والسطوع Brightness).
   - Dynamic Voice Compressor لتثبيت الديناميكيات والشدة.
   - Harmonic Saturation / Soft Tube Clipping لإضافة دفء أو خشونة مميزة.
   - مزلجات التحكم الكامل: Pitch, Formant, Smoothness, Warmth, Brightness, Depth, Effect Amount.
   - قوالب جاهزة بنقرة واحدة: Natural, Soft, Smooth, Warm, Deep, Clear, Rough.
   - مقارنة فورية A/B بين الصوت الأصلي (Original) والمعالج (Modified).
   - حفظ المقاطع المعالجة كملفات WAV جديدة عالية الدقة.
7. لوحة إحصائيات الجلسة الحالية (Session Statistics Dashboard):
   - حساب إجمالي وقت التسجيل المتراكم أثناء الجلسة بدقة.
   - رصد عدد المقاطع الصوتية المسجلة والمحفوظة.
   - حساب مساحة التخزين التقديرية الحقيقية (KB / MB) لصيغة 16-bit WAV PCM.
8. نظام الحذف التلقائي المحلي وإدارة التخزين (AutoDeleteManager.kt):
   - فحص وتنظيف التسجيلات القديمة والملفات المؤقتة محلياً 100% دون إنترنت.
   - حذف الملفات المنتهية الصلاحية (مثلاً بعد 24 ساعة أو عند انتهاء الجلسة).
   - حماية ذاكرة الهاتف بفرض حد أقصى لمساحة التخزين التراكمية.
9. خصوصية مطلقة وعمل أوفلاين 100%:
   - التطبيق خالٍ تماماً من صلاحية INTERNET في AndroidManifest.xml.
   - جميع عمليات المعالجة الصوتية تتم محلياً على معالج الهاتف ولا ترسل أي ملف إلى أي خادم.

## خطوات بناء APK من الهاتف فقط (بدون حاسوب عبر GitHub Actions):
1. أنشئ حساباً ومستودعاً مجانياً (Repository) على موقع github.com من متصفح الهاتف.
2. فك ضغط ملف VoiceStudioRecorder-Android-Project.zip وارفع محتويات مجلد VoiceStudioRecorder إلى المستودع (وتأكد من وجود ملف .github/workflows/build-apk.yml).
3. افتح تبويب Actions في المستودع على GitHub واضغط على "Build Android APK" ثم "Run workflow" (أو انتظر التشغيل التلقائي بعد الرفع).
4. بعد دقيقتين تقريباً، ستظهر علامة صح خضراء؛ انزل للأسفل عند قسم Artifacts واضغط على VoiceStudioRecorder-APK لتحميل ملف app-debug.apk مباشرة على هاتفك وتثبيته!

## خطوات بناء APK عبر Android Studio (في حال توفر حاسوب):
1. افتح Android Studio واختر "Open" ثم اختر مجلد VoiceStudioRecorder.
2. انتظر ثوانٍ حتى تنتهي مزامنة Gradle Sync.
3. اضغط من القائمة العلوية على:
   Build -> Build Bundle(s) / APK(s) -> Build APK(s)
4. سيظهر إشعار في الأسفل "APK(s) generated successfully" مع رابط "locate".
5. انقل ملف app-debug.apk إلى هاتفك وثبته مباشرة!
