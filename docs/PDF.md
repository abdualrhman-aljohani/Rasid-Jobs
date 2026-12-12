# قارئ PDF المحلي

أُرفقت ملفات PDF.js من حزمة pdfjs-dist بالإصدار 5.6.205. الرخصة Apache-2.0 موجودة باسم pdf-LICENSE.txt بجانب الملفات في كلا المشروعين. لإعادة توليدها من جذر مشروع مؤقت فيه esbuild ونسخة الحزمة المذكورة شغّل الأمرين ثم انسخ الناتج ورخصة الحزمة إلى Rasid-Jobs/app/ui وRasidAndroid/app/src/main/assets.

```sh
esbuild node_modules/pdfjs-dist/legacy/build/pdf.min.mjs --format=iife --global-name=pdfjsLib --target=chrome109 --minify --define:import.meta.url=document.baseURI --outfile=pdf-core.js
esbuild node_modules/pdfjs-dist/legacy/build/pdf.worker.min.mjs --format=iife --global-name=pdfjsWorker --target=chrome109 --minify --define:import.meta.url=document.baseURI --outfile=pdf-thread.js
```
