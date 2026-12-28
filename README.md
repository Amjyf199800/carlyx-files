# carlyx-files
ملفات النماذج الاختيارية التي يحمّلها التطبيق. لا يوجد هنا التطبيق ولا كوده.

- الملف الأكبر من 90 ميجا مقسّم إلى قطع (`.p0`، `.p1`…)، والتطبيق يجمعها ويتأكد من بصمتها.
- نموذج رسم السيارة (`text.gguf` و`klein-q4.gguf` و`klein-q8.gguf`) ليس هنا لأن حجمه يتجاوز ما يقبله المستودع، ويُحمَّل من مصدره الأصلي.

| الملف | ما هو | المصدر والرخصة |
|---|---|---|
| carlyx-cut.pack | القص الذكي | YOLOX وEfficientSAM وU2-Net-P وغيرها: التفاصيل في LICENSES.txt |
| carlyx-spin.pack | صور لف السيارات | من إنتاج التطبيق |
| ear-1.onnx | السمع الخفيف | LICENSES.txt |
| nano-tokenizer.json, encoder.int8.onnx, decoder.int8.onnx (و‎.data) | السمع القوي: Cohere Transcribe 2 Nano | Apache 2.0 |
| isnet.onnx | القص الدقيق: IS-Net | Apache 2.0 |
| vae.safetensors | جزء من نموذج الرسم FLUX.2 klein | Apache 2.0 |
