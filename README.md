# Cinema House — كتالوج عمرو

ده مستودع قائمة الأفلام والمسلسلات بتاعة تطبيق **Cinema House** على شاشات سامسونج.
التطبيق بيقرأ ملف `catalog.json` من هنا أول ما يفتح، فأي فيلم تضيفه يظهر عند الناس من غير نسخة تطبيق جديدة.

- رابط القائمة: https://adamamr400.github.io/cinema-house/catalog.json
- رابط احتياطي شغال فورًا: https://raw.githubusercontent.com/adamamr400/cinema-house/main/catalog.json

## تفعيل GitHub Pages (مرة واحدة بس)
1. افتح المستودع على GitHub وادخل **Settings**.
2. من الشمال اختار **Pages**.
3. تحت **Build and deployment** اختار **Deploy from a branch**.
4. الفرع **main** والمجلد **/ (root)** ثم **Save**.
5. بعد دقيقة أو اتنين الرابط اللي فوق هيشتغل.

## تحديث القائمة (كل مرة)
1. افتح أداة `catalog-editor.html` وضيف/عدّل الأفلام والمسلسلات.
2. نزّل ملف `catalog.json` منها.
3. هنا في المستودع: افتح ملف `catalog.json` ثم أيقونة القلم، امسح القديم والصق الجديد، ثم **Commit changes**.
   أو: **Add file ← Upload files** وارفع الملف فوق القديم ثم **Commit changes**.
4. افتح التطبيق على الشاشة، هتلاقي الجديد في المقدمة.

ملحوظة: روابط التشغيل لازم تكون مباشرة (mp4 أو m3u8)، رابط صفحة مشاهدة مش هيشتغل جوه التطبيق.
