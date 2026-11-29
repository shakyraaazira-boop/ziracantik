# ziracantik_bukanURLjahat
bkn slh guna !!!
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>EXAM TKJ 2026</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#f3f6fc;color:#172033;font-family:Arial,sans-serif}
main{max-width:720px;margin:24px auto;padding:16px}.card{background:#fff;border-radius:18px;padding:22px;box-shadow:0 8px 28px #17203312}
h1{font-size:25px;margin:0 0 6px}.muted{color:#687386;font-size:14px}.top{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;margin:18px 0}
.tag{background:#eaf0ff;color:#2454b8;padding:7px 11px;border-radius:20px;font-size:12px;font-weight:bold}
.question{border-top:1px solid #e8ebf1;padding:18px 0}.question:first-of-type{border-top:0}
h3{font-size:16px;line-height:1.45;margin:0 0 12px}
label{display:flex;gap:10px;align-items:flex-start;padding:11px;border:1px solid #e3e7ef;border-radius:10px;margin:7px 0;cursor:pointer}
label:has(input:checked){border-color:#3769d6;background:#f2f6ff}
input{margin-top:3px;accent-color:#3769d6}
button{border:0;border-radius:11px;padding:14px 18px;font-weight:bold;font-size:15px;cursor:pointer}
.primary{background:#245bd1;color:white;width:100%;margin-top:14px}.secondary{background:#e9edf5;color:#172033;width:100%;margin-top:10px}
#result{display:none;margin-top:18px;padding:16px;background:#eef7f0;border-radius:12px}
.good{color:#16743a}.bad{color:#b42318}.explain{font-size:13px;color:#586273;margin-top:5px}
</style>
</head>
<body><main><section class="card">
<h1>EXAM TKJ 2026</h1><div class="muted">Simulasi ujian TJKT kelas XI · 5 soal pilihan ganda</div>
<div class="top"><span class="tag">PILIHAN GANDA A–E</span><span class="muted" id="progress">0/5 dijawab</span></div>
<form id="quiz">
<div class="question"><h3>1. Perangkat jaringan yang berfungsi menghubungkan dua jaringan berbeda adalah ...</h3>
<label><input type="radio" name="q0" value="0"> A. Switch</label><label><input type="radio" name="q0" value="1"> B. Router</label><label><input type="radio" name="q0" value="2"> C. Hub</label><label><input type="radio" name="q0" value="3"> D. Repeater</label><label><input type="radio" name="q0" value="4"> E. NIC</label></div>
<div class="question"><h3>2. Layanan yang memberikan IP Address secara otomatis kepada client adalah ...</h3>
<label><input type="radio" name="q1" value="0"> A. DNS</label><label><input type="radio" name="q1" value="1"> B. HTTP</label><label><input type="radio" name="q1" value="2"> C. DHCP</label><label><input type="radio" name="q1" value="3"> D. FTP</label><label><input type="radio" name="q1" value="4"> E. SMTP</label></div>
<div class="question"><h3>3. Subnet mask 255.255.255.0 memiliki prefix ...</h3>
<label><input type="radio" name="q2" value="0"> A. /8</label><label><input type="radio" name="q2" value="1"> B. /16</label><label><input type="radio" name="q2" value="2"> C. /24</label><label><input type="radio" name="q2" value="3"> D. /25</label><label><input type="radio" name="q2" value="4"> E. /32</label></div>
<div class="question"><h3>4. Perintah untuk mengecek koneksi antara dua perangkat jaringan adalah ...</h3>
<label><input type="radio" name="q3" value="0"> A. ipconfig</label><label><input type="radio" name="q3" value="1"> B. ping</label><label><input type="radio" name="q3" value="2"> C. mkdir</label><label><input type="radio" name="q3" value="3"> D. format</label><label><input type="radio" name="q3" value="4"> E. copy</label></div>
<div class="question"><h3>5. Kabel UTP kategori 5e umumnya mendukung kecepatan hingga ...</h3>
<label><input type="radio" name="q4" value="0"> A. 10 Mbps</label><label><input type="radio" name="q4" value="1"> B. 100 Mbps</label><label><input type="radio" name="q4" value="2"> C. 1 Gbps</label><label><input type="radio" name="q4" value="3"> D. 10 Gbps</label><label><input type="radio" name="q4" value="4"> E. 100 Gbps</label></div>
<button class="primary" type="submit">Kumpulkan Jawaban</button>
</form><div id="result" aria-live="polite"></div><button class="secondary" id="retry" style="display:none">Ulangi Ujian</button>
</section></main>
<script>
const answers=[1,2,2,1,2];
const explanations=[
"Router menghubungkan jaringan yang berbeda.",
"DHCP memberikan konfigurasi IP Address secara otomatis kepada client.",
"Subnet mask 255.255.255.0 memiliki 24 bit network, sehingga prefix-nya /24.",
"Perintah ping digunakan untuk menguji konektivitas jaringan.",
"Kabel Cat 5e umumnya mendukung Gigabit Ethernet (1 Gbps) hingga 100 meter."
];
const form=document.getElementById('quiz'),result=document.getElementById('result'),retry=document.getElementById('retry');
function progress(){let n=answers.filter((_,i)=>form.querySelector(`input[name=q${i}]:checked`)).length;document.getElementById('progress').textContent=n+'/5 dijawab'}
form.addEventListener('change',progress);
form.addEventListener('submit',e=>{e.preventDefault();let score=0,html='';answers.forEach((a,i)=>{let chosen=form.querySelector(`input[name=q${i}]:checked`);let ok=chosen&&Number(chosen.value)===a;if(ok)score++;html+=`<p class="${ok?'good':'bad'}"><b>Nomor ${i+1}: ${ok?'Benar':'Belum tepat'}</b><div class="explain">${explanations[i]} Jawaban: ${String.fromCharCode(65+a)}.</div></p>`});result.innerHTML=`<h2>Nilai: ${score*20}/100</h2><p>${score} dari 5 jawaban benar.</p>${html}`;result.style.display='block';retry.style.display='block';form.querySelectorAll('input').forEach(x=>x.disabled=true);form.querySelector('button[type=submit]').disabled=true;result.scrollIntoView({behavior:'smooth'})});
retry.addEventListener('click',()=>{form.reset();form.querySelectorAll('input').forEach(x=>x.disabled=false);form.querySelector('button[type=submit]').disabled=false;result.style.display='none';retry.style.display='none';progress();window.scrollTo({top:0,behavior:'smooth'})});
</script></body></html>
