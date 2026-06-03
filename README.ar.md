# NoRefER
هذا مستودع لإعادة إنتاج النتائج المقدَّمة في ورقة NoRefER البحثية.

- **نقاط حفظ النموذج** متاحة في الرابط أدناه:

  https://drive.google.com/file/d/1KgMiU_9asfDEKLTkc8sqagG1fIk84nV_/view?usp=sharing

- **مجموعات بيانات الاختبار** مرفوعة كملفات csv. تُستخدم هذه الملفات للنتائج المُبلَّغ عنها في الورقة البحثية.

- **الشيفرة البرمجية لنتائج NoRefER-Self و NoeRefER-Semi** متوفرة في main_noref.py. لتشغيل الشيفرة، يُرجى تحديد النموذج واسم الملف في الأمر الخاص بك.

  <code>python main_noref.py --filename filename.csv --modelname model_checkpoint.ckpt</code>

  مثال:

  <code>python main_noref.py --filename en-common.csv --modelname self_super.ckpt</code>

- **الشيفرة البرمجية لنتائج خط الأساس** وحساب الحيرة (perplexity) متوفرة أيضًا في perplexity_noref.py. تحتاج فقط إلى تحديد اسم الملف لتشغيل هذه الشيفرة.

  مثال:

  <code>python perplexity_noref.py --filename en-common.csv</code>

# الأوراق البحثية
مزيد من التفاصيل متاحة في الأوراق البحثية التالية. يسعدنا الاستشهاد بعملنا إذا وجدتموه مفيدًا لأبحاثكم.

<!-- ملاحظات الترجمة: [أُبقي على "NoRefER" و"NoRefER-Self" و"NoeRefER-Semi" كأسماء علمية للنظام] | [أُبقي على أسماء الملفات ومعاملات سطر الأوامر بالإنجليزية] | [kept EN: perplexity — مصطلح تقني متخصص مع إضافة الترجمة التوضيحية "الحيرة"] | [أُبقي على https://drive.google.com/file/d/1KgMiU_9asfDEKLTkc8sqagG1fIk84nV_/view?usp=sharing كمرجع رابط دون ترجمة] -->