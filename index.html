<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>معدل الأشهر الأربعة</title>
<meta name="theme-color" content="#14532d">
<link rel="manifest" href="manifest.json">
<style>
:root{color-scheme:light}
*{box-sizing:border-box}
body{margin:0;background:#eef4ef;color:#10231a;font:18px/1.6 Tahoma,"Noto Naskh Arabic",sans-serif}
main{max-width:420px;margin:auto;padding:20px}
h1{color:#14532d;font-size:1.5rem;text-align:center}
label{display:flex;align-items:center;justify-content:space-between;gap:12px;border-bottom:1px solid #b7c9bc;padding:10px 0}
input{width:130px;font:inherit;text-align:center;padding:10px;border:2px solid #7a9a85;border-radius:8px;background:#fff;color:inherit}
button{width:100%;margin-top:16px;padding:14px;font:inherit;font-weight:bold;border:2px solid #14532d;border-radius:8px;background:#14532d;color:#fff}
button[type=reset]{background:none;color:#14532d;margin-top:8px}
output{display:block;text-align:center;margin-top:20px;min-height:4.5rem}
output b{display:block;font-size:3rem;color:#14532d}
</style>
</head>
<body>
<main>
<h1>معدل الأشهر الأربعة</h1>
<form id="f">
<label>الشهر الأول<input inputmode="decimal"></label>
<label>الشهر الثاني<input inputmode="decimal"></label>
<label>الشهر الثالث<input inputmode="decimal"></label>
<label>الشهر الرابع<input inputmode="decimal"></label>
<button>احسب المعدل</button>
<button type="reset">مسح</button>
</form>
<output id="o" aria-live="polite"></output>
</main>
<script>
const f=document.getElementById('f'),o=document.getElementById('o');
const west=s=>s.trim().replace(/[٠-٩]/g,d=>'٠١٢٣٤٥٦٧٨٩'.indexOf(d)).replace(/[۰-۹]/g,d=>'۰۱۲۳۴۵۶۷۸۹'.indexOf(d)).replace(/[٫,]/,'.');
const east=n=>n.toLocaleString('ar-EG',{maximumFractionDigits:2,useGrouping:false});
f.onsubmit=e=>{
  e.preventDefault();
  const v=[...f.querySelectorAll('input')].map(i=>west(i.value));
  if(v.some(x=>x===''||!(+x>=0&&+x<=100))){o.textContent='أدخل الدرجات الأربع، كل درجة من ٠ إلى ١٠٠';return}
  const s=v.reduce((a,x)=>a+ +x,0);
  o.innerHTML='المجموع: '+east(s)+'<b>'+east(s/4)+'</b>المعدل';
};
f.onreset=()=>o.textContent='';
if('serviceWorker' in navigator)navigator.serviceWorker.register('sw.js');
</script>
</body>
</html>
