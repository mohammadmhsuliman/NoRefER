# XAI
هنا نستخدم NORefER كـ**أداة** لـ XAI باستخدام انتباهات الرموز المميزة لهذا النموذج.

- **نقاط حفظ النموذج** متوفرة في الرابط أدناه:

  https://drive.google.com/file/d/1KgMiU_9asfDEKLTkc8sqagG1fIk84nV_/view?usp=sharing

في هذه التجارب استخدمنا معاملات نموذج **NoeRefER-Semi**.

- **مجموعات بيانات الاختبار** مرفوعة كـ[ملفات csv](https://github.com/aixplain/NoRefER/tree/main/dataset). تُستخدم هذه الملفات للنتائج المنشورة في الورقة البحثية. أدناه يمكنك العثور على رابط تنزيل مجموعتي بيانات "LibriSpeech" و"CommonVoice".

  رابط تنزيل **LibriSpeech**: https://huggingface.co/datasets/librispeech_asr
  
  رابط تنزيل **CommonVoice**: https://huggingface.co/mozilla-foundation

- لإعادة إنتاج النتيجة لخط الأساس، شغّل الدفاتر التالية:

  [CTC](https://github.com/aixplain/NoRefER/blob/main/icassp-xai/baseline/CTC/ASR_confidence_estimation.ipynb)

  [Whisper](https://github.com/aixplain/NoRefER/blob/main/icassp-xai/baseline/ASR_whisper/whisper_base.ipynb)

<!-- ملاحظات الترجمة: [token attentions → انتباهات الرموز المميزة: ترجمة وصفية للمصطلح التقني] | [checkpoints → نقاط حفظ: ترجمة وصفية لعدم وجوده في المسرد] | [notebooks → دفاتر: ترجمة شائعة لـ Jupyter notebooks] | [kept EN: XAI — اختصار تقني معروف] | [kept EN: NORefER, NoeRefER-Semi, LibriSpeech, CommonVoice, CTC, Whisper — أسماء علامات تجارية/نماذج] -->