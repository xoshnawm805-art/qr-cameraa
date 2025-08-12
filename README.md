<!doctype html>

<html lang="ku">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>وێنەگرتنی QR — بارکۆد</title>
  <style>
    :root{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial}
    body{margin:0;background:#0f172a;color:#f8fafc;display:flex;flex-direction:column;min-height:100vh}
    header{padding:12px 16px;background:linear-gradient(90deg,#0ea5a7,#6366f1);box-shadow:0 2px 8px rgba(2,6,23,.6)}
    h1{margin:0;font-size:18px}
    main{flex:1;display:flex;flex-direction:column;gap:12px;padding:14px}
    .card{background:rgba(255,255,255,0.03);border-radius:12px;padding:12px}
    video{width:100%;max-height:60vh;border-radius:8px;background:#000;object-fit:cover}
    canvas{display:none}
    .controls{display:flex;gap:8px;flex-wrap:wrap}
    button{background:#111827;color:white;border:0;padding:10px 12px;border-radius:10px;cursor:pointer}
    .small{font-size:13px;padding:8px 10px}
    img.preview{width:100%;border-radius:8px}
    footer{padding:12px;text-align:center;font-size:13px;color:#cbd5e1}
    .notice{font-size:13px;color:#cbd5e1}
    a.link{color:#7dd3fc}
  </style>
</head>
<body>
  <header>
    <h1>وێنەگرتن — بە QR code سکان بکەن و وێنە نێردرێت</h1>
  </header>
  <main>
    <div class="card">
      <div class="notice">ئەم پەیجە دەتوانێت کامێرای مۆبایل بەکاربهێنێت بۆ گرتنی وێنە. پێش ئەوەی گرتن، پێویستە بەڕێگە بێت.</div>
    </div><div class="card">
  <video id="video" autoplay playsinline></video>
  <canvas id="canvas"></canvas>
  <div style="margin-top:8px" class="controls">
    <button id="startBtn" class="small">دەستپێکردن / دەستپێ بکە</button>
    <button id="captureBtn" class="small">وێنە بکەرەوە</button>
    <button id="autoCaptureBtn" class="small">خودکار 3s (ئەم کارە ناکرێت)</button>
    <button id="stopBtn" class="small">وه‌رگرتن بسپارە</button>
  </div>
</div>

<div id="result" class="card" style="display:none">
  <div style="margin-bottom:8px">وێنەی پێشبینی:</div>
  <img id="preview" class="preview" alt="preview" />
  <div style="margin-top:8px" class="controls">
    <a id="downloadLink" download="photo.png"><button class="small">داگرتن</button></a>
    <button id="uploadBtn" class="small">ناردن بۆ سێرڤەر</button>
    <button id="resetBtn" class="small">دوبارە</button>
  </div>
  <div style="margin-top:8px;font-size:13px;color:#9ca3af">ئەگەر دەتەوێت ناردنی ئۆتۆماتیکی هەبێت، ناونیشانی API ی `UPLOAD_URL` لە بنەڕەتی کۆد گۆڕا.</div>
</div>

<div class="card">
  <strong>رێنمایی:</strong>
  <ol>
    <li>فایلە HTML ئەم پەیجە بکەوە لە هاستێکی وێب (مثلاً GitHub Pages, Netlify, Vercel، یان هاوڵاتی لۆکال لە ڕاوێژەکەت `ngrok`).</li>
    <li>ناونیشانی پەیجە لە QR code یکە دانە و ئەم QR code پێ بگێڕێتەوە.</li>
    <li>کاتێک کەسی QR سکان دەکات، پەیجە بەرز دەبێت و دەتوانێ وێنە تۆمار بکات و داگرتن یان بنارد بۆ سێرڤەر.</li>
  </ol>
</div>

  </main>
  <footer>چاپڵە — ئەم پەیجە هیچ داتاکەی بێڕێگە ناکاتەوە تاکو خۆت نارد</footer>  <script>
    // === ڕێنمایی: ئەمەجا ناونیشانی upload دەبێت گۆڕدرێت بۆ API ی خۆت ===
    const UPLOAD_URL = '/upload'; // گۆڕانکاری بکە بۆ ناونیشانی API ی خۆت (POST)

    const video = document.getElementById('video');
    const canvas = document.getElementById('canvas');
    const startBtn = document.getElementById('startBtn');
    const captureBtn = document.getElementById('captureBtn');
    const stopBtn = document.getElementById('stopBtn');
    const autoCaptureBtn = document.getElementById('autoCaptureBtn');
    const result = document.getElementById('result');
    const preview = document.getElementById('preview');
    const downloadLink = document.getElementById('downloadLink');
    const uploadBtn = document.getElementById('uploadBtn');
    const resetBtn = document.getElementById('resetBtn');

    let stream = null; let autoTimer = null;

    async function startCamera(){
      try{
        stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: 'environment' } }, audio: false });
        video.srcObject = stream;
      }catch(err){
        alert('هەڵە لە بەدەستهێنانی کامێرا: ' + err.message);
      }
    }

    function stopCamera(){
      if(stream){
        stream.getTracks().forEach(t => t.stop());
        stream = null;
        video.srcObject = null;
      }
      if(autoTimer) { clearTimeout(autoTimer); autoTimer = null }
    }

    function capture(){
      if(!stream){ alert('كامێرا کار ناکات — پێشتر دەستپێ بکە'); return }
      const w = video.videoWidth; const h = video.videoHeight;
      canvas.width = w; canvas.height = h; const ctx = canvas.getContext('2d');
      ctx.drawImage(video, 0, 0, w, h);
      const dataUrl = canvas.toDataURL('image/png');
      preview.src = dataUrl; downloadLink.href = dataUrl;
      result.style.display = 'block';
    }

    async function upload(){
      if(!preview.src) return alert('هیچ وێنەیەک نەگرتووە');
      try{
        // POST کردن بەم شێوەیە بۆ API — API ی خۆت باید باوشکێنێ و فایل بپذێتە
        const blob = await (await fetch(preview.src)).blob();
        const fd = new FormData(); fd.append('photo', blob, 'photo.png');
        const res = await fetch(UPLOAD_URL, { method: 'POST', body: fd });
        if(res.ok){
          const json = await res.json();
          alert('وێنە بە سەرکەوتوویی نێردرا — URL: ' + (json.url || '(هیچ URL نەگەیشتە)'))
        }else{
          alert('ناردن سەرکەوتوو نەبوو: ' + res.status);
        }
      }catch(err){ alert('هەڵە لە ناردن: ' + err.message) }
    }

    // event handlers
    startBtn.addEventListener('click', startCamera);
    stopBtn.addEventListener('click', stopCamera);
    captureBtn.addEventListener('click', capture);
    resetBtn.addEventListener('click', ()=>{ result.style.display='none'; preview.src=''; downloadLink.href=''; });

    autoCaptureBtn.addEventListener('click', ()=>{
      if(!stream){ alert('پێویستە لە پێشتر کامێرا دەستپێبکە'); return }
      if(autoTimer){ clearTimeout(autoTimer); autoTimer=null; alert('خودکاری ڕاگیرا'); return }
      autoTimer = setTimeout(()=>{ capture(); autoTimer=null }, 3000);
      alert('وەکو 3 چرکە چارەنووسی خودکار دەکات');
    });

    uploadBtn.addEventListener('click', upload);

    // optional: try to auto-start camera on page load (many browsers پێویستە بە user gesture)
    window.addEventListener('load', ()=>{
      // don't force — ئەگەر دەتەوێت خودکار ببە، لەم خطەی خوارەوە true بکە
      const AUTO_START = false;
      if(AUTO_START) startCamera();
    });

    // clean up when user leaves
    window.addEventListener('beforeunload', stopCamera);
  </script></body>
</html>
