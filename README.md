# tasmee-model

محرّك الاستماع لميزة «سمّع لنفسك» في تطبيق الصفوة للطالب: يستمع لتلاوة الطالب على جواله
ويقابلها بنصّ المصحف — دون إنترنت، والصوت لا يخرج من الجهاز.

النموذج: [deepdml/whisper-small-ar-quran-mix-norm](https://huggingface.co/deepdml/whisper-small-ar-quran-mix-norm)
(رخصة Apache-2.0)، محوَّلٌ إلى ONNX ومضغوطٌ int8، مع ذاكرة KV ورؤوس المحاذاة لتوقيت الكلمات.

| الملفّ | |
|---|---|
| encoder.onnx | الصوت ⇒ مفاتيح الانتباه |
| decoder.onnx | الرموز ⇒ الاحتمالات + الذاكرة + المحاذاة |
| meta.json · mel_filters.bin · vocab.json · merges.txt | الرموز والطيف |
| manifest.json | قائمة الملفّات وأحجامها |

This repository redistributes a converted version of deepdml/whisper-small-ar-quran-mix-norm
(itself fine-tuned from openai/whisper-small) under the Apache License 2.0.
