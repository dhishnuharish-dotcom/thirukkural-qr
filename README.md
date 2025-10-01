<!DOCTYPE html>
<html lang="ta">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>திருக்குறள் + QR</title>
  <style>
    /* Basic styling: adapted from your king11.html */
    *{box-sizing:border-box;margin:0;padding:0}
    body{font-family:'Latha','Nirmala UI',sans-serif;background:linear-gradient(135deg,#f5f7fa,#c3cfe2);color:#222;padding:18px}
    .wrap{max-width:980px;margin:18px auto;background:#fff;border-radius:12px;box-shadow:0 8px 30px rgba(0,0,0,.08);overflow:hidden}
    header{background:linear-gradient(90deg,#2E86AB,#A23B72);color:#fff;padding:22px;text-align:center}
    h1{font-size:1.8rem}
    .top-row{display:flex;gap:12px;flex-wrap:wrap;align-items:center;padding:18px}
    .left{flex:1;min-width:260px}
    .right{width:320px;min-width:240px;padding:12px}
    label{display:block;margin-bottom:6px;font-weight:700;color:#2E86AB}
    input[type=number], input[type=url]{width:100%;padding:10px;border:2px solid #e3e3e3;border-radius:8px;font-size:1rem}
    .btn{display:inline-block;padding:10px 14px;border-radius:8px;border:none;cursor:pointer;font-weight:700;margin-top:8px}
    .btn-primary{background:#2E86AB;color:#fff}
    .btn-accent{background:#A23B72;color:#fff}
    .btn-ghost{background:#f0f0f0;color:#222}
    .result{padding:20px;border-top:1px solid #efefef}
    .kural-number{color:#2E86AB;font-weight:800;margin-bottom:10px}
    .kural-line{color:#A23B72;font-weight:800;font-size:1.4rem;margin:8px 0}
    .kural-expl{background:#fbfbfb;padding:12px;border-radius:8px;border-right:4px solid #2E86AB;text-align:right;direction:rtl;margin-top:12px}
    .qr-area{text-align:center;padding:10px;border-radius:10px;border:1px dashed #ddd;background:#fff}
    .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px;justify-content:center}
    footer{padding:12px;text-align:center;background:#2c3e50;color:#fff}
    @media(max-width:820px){.top-row{flex-direction:column}.right{width:100%}}
  </style>
  <!-- QRCode.js CDN (small library) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>திருக்குறள் தேடுபொறி + QR</h1>
      <div style="opacity:.9">Scan the QR to open this website on a phone</div>
    </header>

    <div class="top-row">
      <div class="left">
        <!-- Simple search UI (keeps your existing functionality) -->
        <label for="kuralNumber">குறள் எண்ணை உள்ளிடுக (1–1330):</label>
        <div style="display:flex;gap:8px;align-items:center">
          <input id="kuralNumber" type="number" min="1" max="1330" value="1" />
          <button class="btn btn-primary" id="searchBtn">தேடு</button>
          <button class="btn btn-accent" id="randomBtn">ஏதோ ஒரு குறள்</button>
        </div>

        <div class="result" id="kuralResult">
          <div class="kural-number">குறள் எண்: <span id="kn">1</span></div>
          <div class="kural-line" id="kl1">அகர முதல எழுத்தெல்லாம் ஆதி</div>
          <div class="kural-line" id="kl2">பகவன் முதற்றே உலகு</div>
          <div class="kural-expl" id="kexp">அகரம் எழுத்துக்களுக்கு முதன்மை; ஆதிபகவன் உலகில் வாழும் உயிர்களுக்கு முதன்மை.</div>
        </div>
      </div>

      <div class="right">
        <label for="siteUrl">Website URL for QR (default: this page)</label>
        <input id="siteUrl" type="url" placeholder="https://yourdomain.com/index.html" />
        <div style="font-size:.9rem;margin-top:8px;color:#555">
          By default the QR will encode the current page URL (useful after you host it). Or paste any URL and click Generate.
        </div>

        <div style="margin-top:12px" class="qr-area">
          <div id="qrcode"></div>
          <div class="controls">
            <button class="btn btn-primary" id="genBtn">Generate QR</button>
            <button class="btn btn-ghost" id="downloadBtn">Download PNG</button>
            <button class="btn btn-ghost" id="printBtn">Print</button>
          </div>
        </div>

        <div style="margin-top:12px;font-size:.9rem;color:#333">
          <strong>Important:</strong>
          <ul style="padding-left:18px;margin-top:6px">
            <li>Host this file (GitHub Pages / Netlify / any static host) and use the hosted URL for the QR to open on phones.</li>
            <li>If you test locally (file://) many phone QR scanners won't open local files — host it online first.</li>
          </ul>
        </div>
      </div>
    </div>

    <footer>
      Host on GitHub Pages for free: create a repo, push this file as index.html, enable Pages (branch: main) — then use that URL in the QR.
    </footer>
  </div>

  <script>
    /********* Minimal sample DB (you can replace with your full 1330 entries) *********/
    const thirukkuralDatabase = [
      {number:1, line1:"அகர முதல எழுத்தெல்லாம் ஆதி", line2:"பகவன் முதற்றே உலகு", explanation:"அகரம் எழுத்துக்களுக்கு முதன்மை; ஆதிபகவன் உலகில் வாழும் உயிர்களுக்கு முதன்மை."},
      {number:2, line1:"கற்றதனால் ஆய பயனென்கொல் வாலறிவன்", line2:"நற்றாள் தொழாஅர் எனின்", explanation:"கல்வியின் பயன்..." },
      {number:3, line1:"மலர்மிசை ஏகினான் மாணடி சேர்ந்தார்", line2:"நிலமிசை நீடுவாழ் வார்", explanation:"..." },
      {number:4, line1:"வேண்டுதல் வேண்டாமை இலானடி சேர்ந்தார்க்கு", line2:"யாண்டும் இடும்பை இல", explanation:"..." },
      {number:5, line1:"இருள்சேர் இருவினையும் சேரா இறைவன்", line2:"பொருள் சேர புகழ்புரிந்தார்", explanation:"..." },
      {number:6, line1:"பொறிவாயில் ஐந்தவித்தான் ...", line2:"...", explanation:"..." },
      {number:7, line1:"தனக்குவமை இல்லாதான் ...", line2:"...", explanation:"..." },
      {number:8, line1:"இறைவன் ...", line2:"...", explanation:"..." },
      {number:9, line1:"கோளில் பொறியில் ...", line2:"...", explanation:"..." },
      {number:10, line1:"பிறவிப் பெருங்கடல் நீந்துவர் நீந்தார்", line2:"இறைவன் அடிசேரா தார்", explanation:"கடவுளின் திருவடியைச் சேர்ந்தவர்கள் பிறவிக் கடலை நீந்து விடுவார்கள்."}
      // add the whole dataset 1..1330 here when ready
    ];

    // ---- Kural display logic ----
    let currentKural = thirukkuralDatabase[0];
    function renderKural(k){
      document.getElementById('kn').textContent = k.number;
      document.getElementById('kl1').textContent = k.line1;
      document.getElementById('kl2').textContent = k.line2;
      document.getElementById('kexp').textContent = k.explanation;
    }

    document.getElementById('searchBtn').addEventListener('click', ()=>{
      const n = parseInt(document.getElementById('kuralNumber').value,10);
      if(!n || n<1 || n>1330){ alert('Enter a valid number 1 - 1330'); return; }
      const found = thirukkuralDatabase.find(x=>x.number===n);
      if(found) { currentKural = found; renderKural(found); }
      else { alert('This demo contains items 1–10. Replace database with full file for all 1330.'); }
    });

    document.getElementById('randomBtn').addEventListener('click', ()=>{
      const idx = Math.floor(Math.random() * thirukkuralDatabase.length);
      const item = thirukkuralDatabase[idx];
      document.getElementById('kuralNumber').value = item.number;
      currentKural = item; renderKural(item);
    });

    // ---- QR code logic ----
    let qrcodeEl = document.getElementById('qrcode');
    let qr; // QRCode instance

    function clearQRCode(){
      qrcodeEl.innerHTML = '';
      qr = null;
    }

    function generateQR(text){
      clearQRCode();
      qr = new QRCode(qrcodeEl, {
        text: text,
        width: 240,
        height: 240,
        colorDark : "#000000",
        colorLight : "#ffffff",
        correctLevel : QRCode.CorrectLevel.H
      });
    }

    // default: use current page URL (works after hosting)
    function defaultUrl(){
      // If you open as file:// and want to test, paste the hosted URL in input.
      return location.href;
    }

    document.getElementById('genBtn').addEventListener('click', ()=>{
      let u = document.getElementById('siteUrl').value.trim();
      if(!u) u = defaultUrl();
      // ensure protocol present
      if(!/^[a-zA-Z]+:\/\//.test(u)) u = 'https://' + u;
      generateQR(u);
    });

    // generate immediately on load (default)
    window.addEventListener('load', ()=>{
      // show current page url in input as hint (but blank to encourage hosted URL)
      document.getElementById('siteUrl').placeholder = defaultUrl();
      generateQR(defaultUrl());
      renderKural(currentKural);
    });

    // Download PNG of the QR
    document.getElementById('downloadBtn').addEventListener('click', ()=>{
      if(!qr){ alert('Generate the QR first'); return; }
      // QRCode.js renders a <img> or <canvas> depending on browser; find canvas or img
      const img = qrcodeEl.querySelector('img');
      if(img){
        // image src is data URL
        const a = document.createElement('a');
        a.href = img.src;
        a.download = 'qrcode.png';
        a.click();
        return;
      }
      const canvas = qrcodeEl.querySelector('canvas');
      if(canvas){
        const a = document.createElement('a');
        a.href = canvas.toDataURL('image/png');
        a.download = 'qrcode.png';
        a.click();
        return;
      }
      alert('Unable to export QR on this browser.');
    });

    // Print QR (open print dialog for only the QR)
    document.getElementById('printBtn').addEventListener('click', ()=>{
      const html = qrcodeEl.innerHTML;
      const w = window.open('', '_blank', 'width=400,height=600');
      w.document.write('<html><head><title>Print QR</title></head><body style="display:flex;align-items:center;justify-content:center;padding:30px">' + html + '</body></html>');
      w.document.close();
      w.focus();
      setTimeout(()=>w.print(), 300);
    });
  </script>
</body>
</html>
