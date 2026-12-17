# VisionStudio

## Offline Android Computer Vision & Image Processing Suite

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.20-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Compile SDK](https://img.shields.io/badge/Compile%20SDK-35-3DDC84?logo=android&logoColor=white)](https://developer.android.com/about/versions/15)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Enabled-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![CameraX](https://img.shields.io/badge/CameraX-1.4.1-4285F4)](https://developer.android.com/camerax)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.10.0-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-2.17.0-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/lite)

**VisionStudio** هو تطبيق Android تعليمي وعملي لمعالجة الصور والفيديو وتشغيل نماذج Computer Vision محلياً على الجهاز. يجمع المشروع بين خوارزميات **OpenCV** التقليدية، ومعالجة الكاميرا الحية باستخدام **CameraX**، وكشف الوجوه والعيون باستخدام **Haar Cascades**، وكشف الأجسام باستخدام نموذج **YOLO/TFLite** دون الحاجة إلى خادم أو اتصال بالإنترنت أثناء التشغيل.

> المشروع **Offline-first**: يعتمد التشغيل على الأصول والنماذج المضمنة داخل التطبيق. لا يرفع الصور أو الفيديو إلى خدمة سحابية ضمن مسار التشغيل الحالي.

<div dir="rtl">

## حالة المشروع

**الحالة الحالية:** Prototype قابل للتشغيل ونسخة تعليمية متقدمة قيد التحسين.

التطبيق يحتوي فعلياً على:

- شاشة رئيسية للتنقل بين وظائف المشروع.
- معالجة الصور الثابتة باستخدام OpenCV.
- معاينة الكاميرا الحية مع تطبيق الفلاتر إطاراً بإطار.
- معالجة فيديو محلي مع معاينة وتصدير MP4.
- كشف الوجوه والعيون باستخدام Haar Cascade.
- كشف الأجسام محلياً باستخدام YOLO بصيغة TFLite مع تنفيذ NMS داخل التطبيق.
- دعم واجهة RTL باللغة العربية.

لا يُقصد بالتطبيق أن يكون نظاماً طبياً أو أمنياً أو نظام قيادة ذاتية أو أداة إنتاجية حرجة. نتائج النماذج تعليمية وتجريبية ويجب التحقق منها قبل استخدامها في أي قرار عملي.

## المميزات

### 1. معالجة الصور الثابتة

يوفر التطبيق مجموعة من عمليات Image Processing، منها:

- التحويل إلى Grayscale.
- Negative وBinary Threshold.
- Otsu Thresholding.
- Average Blur وGaussian Blur وMedian Blur.
- Bilateral Filtering.
- Sharpening.
- Sobel وLaplacian وCanny Edge Detection.
- Histogram Equalization.
- Morphological Opening وClosing.
- Brightness وContrast.
- Rotate وFlip وResize وCenter Crop.

يمكن تغيير شدة بعض العمليات من خلال عناصر التحكم في الواجهة، ثم حفظ الصورة الناتجة في معرض الجهاز.

### 2. الكاميرا الحية باستخدام CameraX

تتيح شاشة الكاميرا:

- استخدام الكاميرا الأمامية أو الخلفية.
- معالجة Preview مباشرة.
- تطبيق فلاتر OpenCV على الإطارات.
- التحكم في شدة الفلتر.
- التحكم في الفاصل بين الإطارات المعالجة لتقليل الحمل على الجهاز.
- إيقاف أو تشغيل المعالجة المباشرة.
- تصحيح اتجاه الصورة ومراعاة انعكاس الكاميرا الأمامية.
- حفظ لقطة JPEG في:

```text
Pictures/VisionStudio/
```

### 3. معالجة الفيديو

تتيح شاشة الفيديو:

- اختيار فيديو من الجهاز.
- عرض الإطار الأول للتحقق من الملف.
- معاينة الفيديو مع الفلتر المحدد.
- التنقل في الفيديو باستخدام Timeline.
- إيقاف واستئناف المعاينة.
- تصدير الفيديو المعالج بصيغة MP4 باستخدام Android MediaCodec وMediaMuxer.
- حفظ النتائج في:

```text
Movies/VisionStudio/
```

يتم تقليل دقة الفيديو المصدر عند الحاجة إلى حد أقصى قدره 1280×720 أثناء التصدير لتقليل استهلاك الذاكرة وتحسين التوافق مع الأجهزة.

### 4. كشف الوجوه والعيون

يستخدم التطبيق ملفات OpenCV Haar Cascade المضمنة في `assets` من أجل:

- كشف الوجوه باستخدام `haarcascade_frontalface_default.xml`.
- كشف العيون باستخدام `haarcascade_eye.xml`.
- رسم مربعات حول الوجوه والعيون.
- عرض عدد الوجوه والعيون المكتشفة.

Haar Cascades مناسبة للتعلم والتجارب السريعة، لكنها ليست بديلاً عن Face Detector حديث في البيئات الصعبة أو الصور ذات الإضاءة الضعيفة.

### 5. كشف الأجسام محلياً باستخدام YOLO/TFLite

يستخدم التطبيق نموذجاً بصيغة `FLOAT32 TFLite` مهيأً للعمل محلياً:

- Input shape: `[1, 3, 640, 640]`.
- Input layout: `CHW`.
- Normalization: قسمة قيم RGB على `255`.
- Output shape: `[1, 84, 8400]`.
- عدد فئات COCO: `80`.
- Confidence threshold افتراضي: `0.25`.
- IoU threshold الافتراضي لـ NMS: `0.45`.
- عدد خيوط TensorFlow Lite: `4`.
- تنفيذ Non-Maximum Suppression يدوياً داخل Kotlin.

النموذج مدرب على فئات COCO فقط، لذلك لا ينبغي توقع أداء موثوق على أجسام غير موجودة ضمن هذه الفئات.

## لقطات الشاشة

أضف لقطات الشاشة الحقيقية للتطبيق داخل المسار التالي قبل نشر النسخة النهائية:

```text
assets/screenshots/
```

ثم استخدم هذا القسم لعرضها:

```markdown
![الشاشة الرئيسية](assets/screenshots/home.png)
![معالجة الكاميرا](assets/screenshots/camera.png)
![كشف الأجسام](assets/screenshots/object-detection.png)
![معالجة الفيديو](assets/screenshots/video.png)
```

لا تستخدم صوراً توضيحية أو Mockups مكان Screenshots الفعلية عند إعداد Release نهائي.

## بنية المشروع

```text
VisionStudio-Android-ImageProcessing/
├── android-app/
│   ├── app/
│   │   ├── src/main/java/com/visionstudio/app/
│   │   │   ├── MainActivity.kt              # نقطة دخول التطبيق
│   │   │   ├── CameraActivity.kt            # CameraX والمعالجة الحية
│   │   │   ├── VideoActivity.kt             # اختيار ومعاينة الفيديو
│   │   │   ├── ImageProcessor.kt             # عمليات OpenCV
│   │   │   ├── VideoProcessor.kt             # تصدير MP4 باستخدام MediaCodec
│   │   │   └── Detectors.kt                  # Haar وYOLO/TFLite
│   │   ├── src/main/assets/
│   │   │   ├── yolo_model.tflite
│   │   │   ├── coco_labels.txt
│   │   │   ├── haarcascade_eye.xml
│   │   │   ├── haarcascade_frontalface_default.xml
│   │   │   └── course_labs/
│   │   └── src/main/res/                    # Layouts, themes, icons وresources
│   ├── build.gradle.kts
│   └── settings.gradle.kts
├── models/
│   ├── Haar_Cascades/                       # نماذج Haar الأصلية
│   └── LiteRT/                              # نموذج TFLite وCOCO labels وmetadata
├── notebooks/
│   ├── 00_Project_Introduction.ipynb
│   ├── 01_Image_IO_Color_Conversion.ipynb
│   ├── 02_Geometric_Transformations.ipynb
│   ├── 03_Image_Filters_Enhancement.ipynb
│   ├── 04_Edge_Shape_Detection.ipynb
│   ├── 05_Image_Segmentation_Morphology.ipynb
│   ├── 06_Video_Processing.ipynb
│   ├── 07_Live_Camera_Processing.ipynb
│   ├── 08_Face_Eye_Detection.ipynb
│   ├── 09_Offline_YOLO_Object_Detection.ipynb
│   └── 10_VisionStudio_Integrated_Demo.ipynb
├── sample-data/input/                       # صور اختبار صغيرة
├── .gitignore
└── README.md
```

## المتطلبات

### متطلبات التطوير

- Android Studio حديث يدعم Android Gradle Plugin `8.6.1`.
- JDK `17`.
- Android SDK Platform `35`.
- جهاز Android أو Emulator يدعم API `26` أو أحدث.
- جهاز ARM64 عند استخدام النسخة الحالية، لأن `abiFilters` مضبوطة على `arm64-v8a`.
- كاميرا اختيارية لاختبار ميزات CameraX؛ يمكن استخدام الصور والفيديو دون كاميرا.

### إعدادات التطبيق الحالية

| الإعداد | القيمة |
|---|---|
| `applicationId` | `com.visionstudio.app` |
| `minSdk` | `26` |
| `targetSdk` | `35` |
| `compileSdk` | `35` |
| `versionCode` | `11` |
| `versionName` | `2.0` |
| ABI | `arm64-v8a` |
| Java/Kotlin JVM target | `17` |
| Android Gradle Plugin | `8.6.1` |
| Kotlin | `2.0.20` |
| OpenCV | `4.10.0` |
| TensorFlow Lite | `2.17.0` |
| CameraX | `1.4.1` |

## التشغيل من Android Studio

1. انسخ المستودع:

```bash
git clone https://github.com/abdulwahabamernew-art/VisionStudio-Android-ImageProcessing.git
cd VisionStudio-Android-ImageProcessing
```

2. افتح مجلد `android-app` مباشرة في Android Studio، وليس مجلد المستودع الأب.

3. انتظر انتهاء Gradle Sync وتنزيل Dependencies.

4. استخدم جهاز Android فعلياً أو Emulator يعمل بنظام API 26 أو أحدث.

5. شغّل Configuration باسم `app`.

6. امنح التطبيق إذن الكاميرا عند تجربة Live Camera.

يحتوي المستودع على **Gradle Wrapper** داخل `android-app/gradlew`، لذلك يمكن بناء المشروع باستخدام نسخة Gradle المحددة في المستودع دون تثبيت Gradle بشكل منفصل.

## بناء APK

من Android Studio استخدم:

```text
Build → Make Project
Build → Build APK(s)
```

من مجلد `android-app`:

```bash
cd android-app
./gradlew assembleDebug
```

ينتج ملف Debug APK عادة داخل:

```text
android-app/app/build/outputs/apk/debug/
```

### توقيع Release

لا تضع ملفات keystore أو كلمات المرور داخل Git. إعداد التوقيع الحالي يقرأ القيم من Environment Variables:

```text
VS_KEYSTORE_PATH
VS_STORE_PASSWORD
VS_KEY_ALIAS
VS_KEY_PASSWORD
```

احتفظ بملف `keystore` في مكان خاص وآمن، واستخدم GitHub Secrets أو متغيرات بيئة محلية عند بناء Release.

## الصلاحيات والخصوصية

يطلب التطبيق الصلاحيات التالية بحسب الوظيفة المستخدمة:

- `CAMERA`: لتشغيل CameraX.
- `READ_MEDIA_IMAGES`: لاختيار الصور.
- `READ_MEDIA_VIDEO`: لاختيار الفيديو.

تتم معالجة الصور والفيديو محلياً داخل الجهاز. لا يحتوي مسار التشغيل الحالي على رفع تلقائي للوسائط إلى الإنترنت أو إلى خادم خارجي.

## ملاحظات الأداء

- معالجة كل إطار من الكاميرا قد تستهلك CPU وذاكرة، خصوصاً عند استخدام فلاتر متعددة أو أجهزة منخفضة المواصفات.
- يمكن زيادة `frame interval` لتقليل عدد الإطارات المعالجة وتحسين سلاسة Preview.
- نموذج YOLO يستخدم دقة 640×640، وقد يكون أبطأ على الأجهزة الضعيفة.
- معالجة الفيديو تتم إطاراً بإطار، لذلك قد تستغرق مدة أطول من مدة الفيديو نفسه.
- التصدير يعتمد على توفر H.264 Encoder يدعم YUV420 في الجهاز.
- لم تُسجل بعد Benchmarks موحدة عبر عدة أجهزة؛ لذلك لا تُعتبر أرقام الأداء الحالية ضماناً عاماً.

## القيود المعروفة

1. التطبيق مخصص حالياً لـ `arm64-v8a` فقط.
2. لا توجد اختبارات Unit/UI Tests مضافة بعد.
3. لا يوجد CI workflow لبناء APK والتحقق منه آلياً.
4. النموذج الحالي YOLO/TFLite يعتمد على COCO، وليس نموذجاً متخصصاً لكل المجالات.
5. لا يحتوي نموذج TFLite على NMS مدمج؛ تتم المعالجة يدوياً داخل التطبيق.
6. Haar Cascade قد يفشل مع الوجوه الصغيرة أو المائلة أو الإضاءة الصعبة.
7. قد تختلف نتائج CameraX وVideo Processing حسب الجهاز وترميز الفيديو.
8. نتائج دفاتر Google Colab تمثل مسار البحث والتعليم، ولا تعني بالضرورة تطابقاً كاملاً مع نتائج Android.
9. يجب إضافة Screenshots وAPK Release وقياسات أداء فعلية قبل اعتبار المشروع إصداراً إنتاجياً كاملاً.

## مسار البحث والتعليم

يحتوي مجلد `notebooks/` على مسار تدريجي يشرح المفاهيم قبل نقلها إلى Android:

1. Image I/O وColor Conversion.
2. Geometric Transformations.
3. Filters وImage Enhancement.
4. Edge وShape Detection.
5. Segmentation وMorphology.
6. Video Processing.
7. Live Camera Processing.
8. Face وEye Detection.
9. Offline YOLO Object Detection.
10. Integrated VisionStudio Demo.

كما يحتوي التطبيق على أمثلة Python تعليمية داخل:

```text
android-app/app/src/main/assets/course_labs/
```

## Roadmap

- [x] إضافة Gradle Wrapper.
- [ ] إضافة Unit Tests لـ `ImageProcessor` و`VideoProcessor` وPost-processing الخاص بـ YOLO.
- [ ] إضافة UI Tests للشاشات الأساسية.
- [ ] إضافة CI للتحقق من البناء والاختبارات.
- [ ] إضافة Screenshots وDemo Video حقيقيين.
- [ ] إضافة شاشة اختيار الصور ومعالجتها بشكل موحد مع الكاميرا.
- [ ] إضافة حفظ ومشاركة نتائج معالجة الصور والفيديو بسهولة أكبر.
- [ ] إضافة قياسات FPS وInference latency وMemory usage على أجهزة مختلفة.
- [ ] مقارنة مخرجات Android مع مخرجات Python/Colab على نفس الصور.
- [ ] دراسة دعم `x86_64` للـ Emulator إن سمحت المكتبات والنماذج بذلك.
- [ ] إضافة خيار Face Blur لحماية الخصوصية.
- [x] إضافة ملف `LICENSE`.
- [ ] توثيق تراخيص النماذج والأصول الخارجية بشكل منفصل.

## المصادر والتراخيص

يستخدم المشروع مكتبات ونماذج خارجية، منها OpenCV وTensorFlow Lite وCameraX وHaar Cascades ونموذج YOLO وCOCO labels. يجب مراجعة شروط ترخيص كل مكتبة ونموذج قبل إعادة التوزيع التجاري.

يصدر كود المشروع نفسه تحت ترخيص **MIT** الموجود في ملف [`LICENSE`](LICENSE). هذا الترخيص لا يلغي أو يستبدل تراخيص المكتبات والنماذج والأصول الخارجية.

## المساهمة

المساهمات مرحب بها، خصوصاً في المجالات التالية:

- تحسين أداء المعالجة على الأجهزة منخفضة المواصفات.
- إضافة اختبارات ومقارنات مرجعية.
- تحسين تجربة الاستخدام وواجهة RTL.
- إضافة نماذج Edge AI مرخصة وموثقة.
- إضافة توثيق عربي وتعليمي لكل خوارزمية.

قبل فتح Pull Request، يرجى وصف التغيير، والجهاز الذي تم الاختبار عليه، وإرفاق Screenshot أو نتيجة اختبار عند الحاجة.

## المؤلف

**بن عامر — Abdulwahab Yahya Mohammed Amer**  
طالب بكالوريوس في الذكاء الاصطناعي وعلوم البيانات، مهتم بـ Computer Vision وDeep Learning وOffline Edge AI وتطوير تطبيقات Android.

- GitHub: [@abdulwahabamernew-art](https://github.com/abdulwahabamernew-art)
- Hugging Face: [Bin-Amer](https://huggingface.co/Bin-Amer)

</div>

---

## English Summary

VisionStudio is an offline-first Android computer-vision and image-processing suite. It combines OpenCV image operations, CameraX live preview processing, local video filtering and MP4 export, Haar face/eye detection, and YOLO/TensorFlow Lite object detection.

The current implementation is an educational and research prototype. It is not a certified medical, security, automotive, or safety-critical system. See the Arabic sections above for setup details, model shapes, limitations, privacy notes, and the roadmap.
