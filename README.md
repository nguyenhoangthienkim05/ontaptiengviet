# ontaptiengviet
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Buổi 3 — Tiếng Việt được ghép như thế nào?</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
@import url('https://fonts.googleapis.com/css2?family=Itim&family=Be+Vietnam+Pro:wght@400;500;600;700;800&display=swap');

:root{
  --board:#1E3A2F;
  --board-2:#234A3A;
  --chalk:#F5F1E6;
  --chalk-dim:#C9D3C9;
  --amdau:#F2C14E;
  --van:#5FC9A8;
  --thanh:#F28C8C;
  --info:#7EC8E3;
}

*{box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  margin:0;
  background:var(--board);
  color:var(--chalk);
  font-family:'Be Vietnam Pro', sans-serif;
  overflow-x:hidden;
}

/* chalkboard texture */
body::before{
  content:"";
  position:fixed;
  inset:0;
  background-image:
    radial-gradient(circle at 20% 30%, rgba(255,255,255,0.02) 0, transparent 45%),
    radial-gradient(circle at 80% 70%, rgba(255,255,255,0.025) 0, transparent 50%),
    repeating-linear-gradient(45deg, rgba(255,255,255,0.008) 0 2px, transparent 2px 4px);
  pointer-events:none;
  z-index:0;
}

h1,h2,h3,.chalkfont{
  font-family:'Itim', cursive;
  font-weight:400;
  letter-spacing:0.3px;
}

section{
  position:relative;
  z-index:1;
  max-width:820px;
  margin:0 auto;
  padding:70px 24px;
}

.eyebrow{
  font-size:13px;
  letter-spacing:3px;
  text-transform:uppercase;
  color:var(--chalk-dim);
  margin-bottom:10px;
  font-weight:600;
}

h1{font-size:44px; margin:0 0 6px; color:var(--chalk);}
h2{font-size:32px; margin:0 0 4px;}
p{line-height:1.7; font-size:16.5px; color:var(--chalk-dim);}
strong{color:var(--chalk); font-weight:700;}

/* chalk divider */
.divider{
  width:100%;
  height:14px;
  margin:8px auto 30px;
  opacity:0.55;
}

/* HERO */
.hero{
  min-height:92vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  text-align:center;
}
.hero p.sub{
  max-width:520px;
  margin:14px auto 40px;
  font-size:18px;
}
.word-picker{
  display:flex;
  gap:10px;
  justify-content:center;
  flex-wrap:wrap;
  margin-bottom:44px;
}
.wp-btn{
  background:transparent;
  border:2px dashed var(--chalk-dim);
  color:var(--chalk);
  font-family:'Itim',cursive;
  font-size:20px;
  padding:8px 18px;
  border-radius:10px;
  cursor:pointer;
  transition:all .2s ease;
}
.wp-btn:hover, .wp-btn.active{
  border-style:solid;
  border-color:var(--amdau);
  background:rgba(242,193,78,0.08);
  transform:translateY(-2px);
}

.block-stage{
  display:flex;
  justify-content:center;
  align-items:flex-end;
  gap:18px;
  min-height:170px;
  flex-wrap:wrap;
}
.block{
  opacity:0;
  transform:translateY(24px) scale(0.85);
  transition:all .45s cubic-bezier(.34,1.56,.64,1);
  min-width:110px;
  padding:18px 14px;
  border-radius:14px;
  text-align:center;
  font-family:'Itim',cursive;
  font-size:26px;
  box-shadow:0 6px 0 rgba(0,0,0,0.18);
}
.block.show{opacity:1; transform:translateY(0) scale(1);}
.block .lbl{
  display:block;
  font-family:'Be Vietnam Pro',sans-serif;
  font-size:11px;
  letter-spacing:2px;
  text-transform:uppercase;
  font-weight:700;
  margin-bottom:6px;
  opacity:0.75;
}
.block.amdau{background:var(--amdau); color:#3a2a06;}
.block.van{background:var(--van); color:#0d3327;}
.block.thanh{background:var(--thanh); color:#3d0f0f;}

/* tone strip */
.tone-strip{
  display:flex;
  justify-content:center;
  gap:14px;
  flex-wrap:wrap;
  margin-top:10px;
}
.tone-tile{
  background:var(--board-2);
  border:1px solid rgba(255,255,255,0.12);
  border-radius:12px;
  padding:14px 10px;
  min-width:78px;
  text-align:center;
  cursor:pointer;
  transition:.2s;
}
.tone-tile:hover{border-color:var(--info); transform:translateY(-3px);}
.tone-tile .syll{font-family:'Itim',cursive; font-size:24px; color:var(--chalk);}
.tone-tile .tname{font-size:11px; color:var(--chalk-dim); margin-top:4px;}
.tone-meaning{
  font-size:12.5px; color:var(--info); margin-top:6px; min-height:16px;
}

/* generic card */
.card{
  background:var(--board-2);
  border:1px solid rgba(255,255,255,0.1);
  border-radius:16px;
  padding:22px 24px;
  margin:16px 0;
}

/* flip word cards */
.word-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
  gap:14px;
  margin-top:22px;
}
.flip-card{
  perspective:1000px;
  height:130px;
  cursor:pointer;
}
.flip-inner{
  position:relative; width:100%; height:100%;
  transition:transform .5s;
  transform-style:preserve-3d;
}
.flip-card.flipped .flip-inner{transform:rotateY(180deg);}
.flip-front,.flip-back{
  position:absolute; inset:0;
  backface-visibility:hidden;
  border-radius:14px;
  display:flex; flex-direction:column; align-items:center; justify-content:center;
  padding:10px;
  text-align:center;
}
.flip-front{
  background:var(--board-2);
  border:2px dashed var(--chalk-dim);
  font-family:'Itim',cursive; font-size:24px;
}
.flip-front span.tap{font-family:'Be Vietnam Pro'; font-size:11px; color:var(--chalk-dim); margin-top:6px;}
.flip-back{
  background:#fff8ea;
  color:#1E3A2F;
  transform:rotateY(180deg);
  font-size:13.5px;
  line-height:1.5;
  gap:2px;
}
.flip-back b{color:#7a5200;}

/* rule table */
.rule-cols{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:16px;
  margin-top:18px;
}
.rule-col h3{font-size:18px; margin:0 0 10px;}
.rule-col.left h3{color:var(--amdau);}
.rule-col.right h3{color:var(--van);}
.rule-row{
  display:flex; justify-content:space-between;
  padding:8px 0;
  border-bottom:1px dashed rgba(255,255,255,0.12);
  font-size:15px;
}
.rule-row b{font-family:'Itim',cursive; font-size:18px;}

/* quiz blanks */
.quiz-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
  gap:14px;
  margin-top:20px;
}
.quiz-item{
  background:var(--board-2);
  border-radius:12px;
  padding:14px;
  text-align:center;
}
.quiz-word{font-family:'Itim',cursive; font-size:22px; margin-bottom:10px;}
.quiz-word .blank{color:var(--amdau); border-bottom:2px solid var(--amdau); padding:0 4px;}
.quiz-choices{display:flex; gap:8px; justify-content:center;}
.qchoice{
  background:transparent;
  border:1.5px solid var(--chalk-dim);
  color:var(--chalk);
  padding:6px 14px;
  border-radius:8px;
  cursor:pointer;
  font-family:'Be Vietnam Pro';
  font-weight:600;
}
.qchoice:hover{border-color:var(--info);}
.qchoice.correct{background:var(--van); border-color:var(--van); color:#0d3327;}
.qchoice.wrong{background:var(--thanh); border-color:var(--thanh); color:#3d0f0f;}
.qfeedback{margin-top:8px; font-size:13px; min-height:16px; color:var(--info);}

/* passage + chips */
.passage{
  font-size:16.5px;
  line-height:2.1;
  color:var(--chalk-dim);
  background:var(--board-2);
  border-radius:16px;
  padding:24px;
  margin-top:18px;
}
.chip{
  display:inline-block;
  cursor:pointer;
  border-bottom:2px dotted var(--info);
  color:var(--chalk);
  font-weight:600;
  padding:0 2px;
  position:relative;
}
.chip.tagged.ghep{border-bottom-color:var(--amdau); color:var(--amdau);}
.chip.tagged.lay{border-bottom-color:var(--van); color:var(--van);}
.tooltip{
  display:none;
  position:absolute;
  bottom:130%; left:50%; transform:translateX(-50%);
  background:#fff8ea; color:#1E3A2F;
  padding:10px 12px; border-radius:10px;
  font-size:12.5px; width:220px; line-height:1.5;
  box-shadow:0 8px 20px rgba(0,0,0,0.3);
  z-index:5;
}
.chip.tagged .tooltip{display:block;}

/* phan xa game */
.pr-cols{display:flex; gap:30px; justify-content:center; flex-wrap:wrap; margin-top:20px;}
.pr-col h3{text-align:center; font-size:16px;}
.pr-chips{display:flex; flex-direction:column; gap:8px;}
.pr-chip{
  background:transparent;
  border:1.5px solid var(--chalk-dim);
  color:var(--chalk);
  font-family:'Itim',cursive;
  font-size:20px;
  padding:8px 22px;
  border-radius:10px;
  cursor:pointer;
}
.pr-chip.sel{border-color:var(--info); background:rgba(126,200,227,0.12);}
.pr-result{
  text-align:center;
  margin-top:26px;
  min-height:70px;
}
.pr-word{font-family:'Itim',cursive; font-size:34px;}
.pr-status{font-size:14px; margin-top:6px;}
.pr-status.ok{color:var(--van);}
.pr-status.discover{color:var(--info);}

/* progress rail */
.rail{
  position:fixed; right:18px; top:50%; transform:translateY(-50%);
  display:flex; flex-direction:column; gap:14px; z-index:10;
}
.rail a{
  width:10px; height:10px; border-radius:50%;
  background:rgba(255,255,255,0.25);
  display:block;
}
.rail a.active{background:var(--amdau); box-shadow:0 0 0 4px rgba(242,193,78,0.2);}
@media (max-width:700px){.rail{display:none;}}

.closing{
  text-align:center;
  padding-bottom:110px;
}
.print-btn{
  margin-top:24px;
  background:var(--amdau);
  color:#3a2a06;
  border:none;
  padding:14px 30px;
  border-radius:30px;
  font-family:'Itim',cursive;
  font-size:18px;
  cursor:pointer;
}
.print-only{display:none;}

/* ===== PRINT ===== */
@media print{
  body{background:#fff !important; color:#111 !important;}
  body::before{display:none;}
  .rail, .word-picker, .print-btn, .qfeedback, .pr-cols, .pr-result, .card, .hero .block-stage, .tone-strip, .flip-card, .chip .tooltip{display:none !important;}
  .print-only{display:block !important;}
  section{page-break-after:always; padding:20px 0;}
  h1,h2,h3{color:#111 !important;}
  p{color:#222 !important;}
  .rule-cols{color:#111;}
  .rule-row{border-color:#ccc;}
}
</style>
</head>
<body>

<div class="rail" id="rail"></div>

<!-- HERO -->
<section class="hero" id="s0">
  <div class="eyebrow">Buổi 3 · Tiếng Việt</div>
  <h1>Tiếng Việt được ghép<br>như thế nào?</h1>
  <p class="sub">Con không cần học thuộc từng từ — chỉ cần hiểu được <strong>công thức</strong> đằng sau. Chọn một từ bên dưới để xem nó được "lắp" từ những mảnh nào nhé!</p>

  <div class="word-picker" id="wordPicker"></div>
  <div class="block-stage" id="blockStage"></div>
</section>

<!-- SECTION 1: CẤU TẠO TIẾNG -->
<section id="s1">
  <div class="eyebrow">Phần 1</div>
  <h2>Một "tiếng" gồm 3 mảnh ghép</h2>
  <p>Mỗi tiếng Việt = <strong style="color:var(--amdau)">Âm đầu</strong> + <strong style="color:var(--van)">Vần</strong> + <strong style="color:var(--thanh)">Thanh điệu</strong>. Đổi bất kỳ mảnh nào, nghĩa của từ cũng đổi theo!</p>

  <div class="card">
    <p style="margin-top:0"><strong>Thử nghe 6 thanh điệu của tiếng "ma" — bấm vào từng ô:</strong></p>
    <div class="tone-strip" id="toneStrip"></div>
    <div class="tone-meaning" id="toneMeaning"></div>
  </div>

  <p style="margin-top:26px"><strong>Bây giờ đến lượt con!</strong> Bấm vào từng thẻ để lật xem đáp án phân tích:</p>
  <div class="word-grid" id="wordGrid"></div>
</section>

<!-- SECTION 2: QUY TAC -->
<section id="s2">
  <div class="eyebrow">Phần 2</div>
  <h2>Quy tắc bí mật: k / c / q · g / gh · ng / ngh</h2>
  <p>Chỉ cần nhớ <strong>một câu thần chú</strong>: đứng trước <strong style="color:var(--amdau)">e, ê, i</strong> thì dùng k / gh / ngh — còn lại thì dùng c / g / ng.</p>

  <div class="card">
    <div class="rule-cols">
      <div class="rule-col left">
        <h3>Trước e · ê · i</h3>
        <div class="rule-row"><span>kẻ, kê, kim</span><b>k</b></div>
        <div class="rule-row"><span>ghế, ghi, ghé</span><b>gh</b></div>
        <div class="rule-row"><span>nghe, nghĩ, nghi</span><b>ngh</b></div>
      </div>
      <div class="rule-col right">
        <h3>Trước âm khác</h3>
        <div class="rule-row"><span>cá, cô, cua</span><b>c</b></div>
        <div class="rule-row"><span>gà, gõ, gù</span><b>g</b></div>
        <div class="rule-row"><span>nga, ngô, ngủ</span><b>ng</b></div>
      </div>
    </div>
  </div>

  <p style="margin-top:26px"><strong>Con thử điền xem:</strong> bấm chữ đúng cho mỗi từ nhé.</p>
  <div class="quiz-grid" id="quizGrid"></div>
</section>

<!-- SECTION 3: TU LOAI -->
<section id="s3">
  <div class="eyebrow">Phần 3</div>
  <h2>Từ đơn · Từ ghép · Từ láy</h2>
  <p><strong style="color:var(--amdau)">Từ ghép</strong>: hai tiếng ghép vì <em>nghĩa</em> liên quan. &nbsp;·&nbsp; <strong style="color:var(--van)">Từ láy</strong>: hai tiếng ghép vì <em>âm</em> giống nhau.</p>

  <p style="margin-top:22px">Đọc lại đoạn "Bản xô-nát Ánh trăng" và bấm vào các từ được gạch chân để xem con đoán đúng không:</p>

  <div class="passage" id="passage"></div>
</section>

<!-- SECTION 4: PHAN XA -->
<section id="s4">
  <div class="eyebrow">Phần 4</div>
  <h2>Trò chơi phản xạ: Họ âm — Họ vần</h2>
  <p>Chọn 1 <strong style="color:var(--amdau)">âm đầu</strong> và 1 <strong style="color:var(--van)">vần</strong> — xem chúng ghép lại thành từ gì nhé!</p>

  <div class="pr-cols">
    <div class="pr-col">
      <h3 style="color:var(--amdau)">Âm đầu</h3>
      <div class="pr-chips" id="prAmdau"></div>
    </div>
    <div class="pr-col">
      <h3 style="color:var(--van)">Vần</h3>
      <div class="pr-chips" id="prVan"></div>
    </div>
  </div>

  <div class="pr-result">
    <div class="pr-word" id="prWord">?</div>
    <div class="pr-status" id="prStatus"></div>
  </div>
</section>

<!-- CLOSING -->
<section class="closing" id="s5">
  <div class="eyebrow">Kết thúc buổi học</div>
  <h2>Hôm nay con học được gì?</h2>
  <p>Con hãy thử tự nói lại: một tiếng gồm mấy phần? Quy tắc k/g/ng là gì? Từ ghép khác từ láy ở đâu?</p>
  <button class="print-btn" onclick="window.print()">🖨️ In tài liệu cho buổi học</button>
  <p style="font-size:13px; margin-top:16px; color:var(--chalk-dim)">Bản in sẽ gồm: bảng cấu tạo tiếng, bảng quy tắc k/g/ng, và đoạn văn luyện chính tả.</p>

  <!-- PRINT-ONLY WORKSHEET -->
  <div class="print-only">
    <h2>PHIẾU BÀI TẬP — BUỔI 3</h2>
    <p><strong>Họ và tên bé:</strong> ……………………………………… <strong>Ngày:</strong> ……………………</p>

    <h3>1. Phân tích cấu tạo tiếng (Âm đầu — Vần — Thanh điệu)</h3>
    <table border="1" cellpadding="8" style="border-collapse:collapse; width:100%; font-size:14px;">
      <tr><th>Tiếng</th><th>Âm đầu</th><th>Vần</th><th>Thanh điệu</th></tr>
      <tr><td>nhạc</td><td></td><td></td><td></td></tr>
      <tr><td>đường</td><td></td><td></td><td></td></tr>
      <tr><td>chuông</td><td></td><td></td><td></td></tr>
      <tr><td>khúc</td><td></td><td></td><td></td></tr>
      <tr><td>tình</td><td></td><td></td><td></td></tr>
    </table>

    <h3 style="margin-top:26px">2. Điền k / c / q, g / gh, ng / ngh</h3>
    <p>…...ế (ghế) &nbsp;&nbsp; …...à (gà) &nbsp;&nbsp; …...ĩ (nghĩ) &nbsp;&nbsp; …...ô (ngô) &nbsp;&nbsp; …...im (kim) &nbsp;&nbsp; …...on (con)</p>

    <h3 style="margin-top:26px">3. Tìm từ láy, từ ghép trong đoạn văn</h3>
    <p>Từ láy: …………………………………………………………………………………</p>
    <p>Từ ghép: …………………………………………………………………………………</p>

    <h3 style="margin-top:26px">4. Đoạn văn luyện chính tả nghe–viết</h3>
    <p style="font-style:italic; line-height:2;">
      "Nghe thấy thế, người đàn ông gõ cửa vào nhà và xin phép được chơi đàn. Cô gái đứng dậy nhường đàn. Lúc này người khách mới nhận ra cô bị mù. Niềm xúc động trào lên trong lòng, từ tay ông, những nốt nhạc kì diệu, lấp lánh vang lên."
    </p>
    <div style="border-top:1px solid #999; margin-top:40px; padding-top:6px;">
      <div style="height:32px; border-bottom:1px dashed #999;"></div>
      <div style="height:32px; border-bottom:1px dashed #999;"></div>
      <div style="height:32px; border-bottom:1px dashed #999;"></div>
      <div style="height:32px; border-bottom:1px dashed #999;"></div>
      <div style="height:32px; border-bottom:1px dashed #999;"></div>
    </div>
  </div>
</section>

<script>
// ---------- DATA ----------
const words = {
  "trăng": {amdau:"tr", van:"ăng", thanh:"ngang"},
  "sáng":  {amdau:"s",  van:"áng", thanh:"sắc"},
  "gió":   {amdau:"gi", van:"ó",   thanh:"sắc"},
  "ánh":   {amdau:"(không có)", van:"anh", thanh:"sắc"},
  "đàn":   {amdau:"đ",  van:"an",  thanh:"huyền"},
};
const gridWords = {
  "nhạc":   {amdau:"nh", van:"ac",   thanh:"nặng"},
  "đường":  {amdau:"đ",  van:"ương", thanh:"huyền"},
  "chuông": {amdau:"ch", van:"uông", thanh:"ngang"},
  "khúc":   {amdau:"kh", van:"úc",   thanh:"sắc"},
  "tình":   {amdau:"t",  van:"inh",  thanh:"huyền"},
};
const tones = [
  {s:"ma", n:"ngang", m:"con ma — nhân vật trong chuyện cổ tích"},
  {s:"mà", n:"huyền", m:'"nhưng mà" — dùng để nối câu'},
  {s:"má", n:"sắc", m:"gọi mẹ, hoặc phần trên má"},
  {s:"mả", n:"hỏi", m:"ngôi mộ"},
  {s:"mã", n:"ngã", m:"con ngựa (Hán Việt), hoặc \"mã số\""},
  {s:"mạ", n:"nặng", m:"cây lúa non mới cấy"},
];
const quizData = [
  {word:"...ế", answer:"ghế", correct:"gh", choices:["gh","g"]},
  {word:"...à", answer:"gà", correct:"g", choices:["g","gh"]},
  {word:"...ĩ", answer:"nghĩ", correct:"ngh", choices:["ngh","ng"]},
  {word:"...ô", answer:"ngô", correct:"ng", choices:["ng","ngh"]},
  {word:"...im", answer:"kim", correct:"k", choices:["k","c"]},
  {word:"...on", answer:"con", correct:"c", choices:["c","k"]},
];
const passageChips = {
  "ánh trăng": {type:"ghep", why:"Từ GHÉP — \"ánh\" và \"trăng\" khác âm, ghép vì nghĩa liên quan (ánh sáng của trăng)."},
  "dạt dào": {type:"lay", why:"Từ LÁY — hai tiếng có âm đầu \"d\" giống nhau."},
  "xúc động": {type:"ghep", why:"Từ GHÉP — hai tiếng khác âm, ghép vì nghĩa (xúc cảm + rung động)."},
  "lấp lánh": {type:"lay", why:"Từ LÁY — hai tiếng có âm đầu \"l\" giống nhau."},
  "dương cầm": {type:"ghep", why:"Từ GHÉP — tên gọi của đàn piano, hai tiếng khác âm ghép theo nghĩa."},
};
const passageText = `Nghe thấy thế, người đàn ông gõ cửa vào nhà và xin phép được chơi đàn. Niềm xúc động trào lên trong lòng, từ tay ông, những nốt nhạc kì diệu, lấp lánh vang lên. Rồi dưới ánh trăng huyền ảo, tràn ngập, Bét-tô-ven đã đánh một bản đàn tuỳ hứng trên cây dương cầm cũ, âm thanh tuôn chảy dạt dào.`;

const prAmdauList = ["tr","s","ch","nh","đ","v"];
const prVanList = ["ăng","ang","anh","ông","on","ơi"];
const validCombos = new Set(["trăng","tranh","trang","trông","sang","sông","son","chơi","nhanh","đang","đông","vang","vơi"]);

// ---------- HERO ----------
const wordPicker = document.getElementById('wordPicker');
const blockStage = document.getElementById('blockStage');
Object.keys(words).forEach((w,i)=>{
  const b = document.createElement('button');
  b.className = 'wp-btn' + (i===0?' active':'');
  b.textContent = w;
  b.onclick = ()=>{ document.querySelectorAll('.wp-btn').forEach(x=>x.classList.remove('active')); b.classList.add('active'); showBlocks(w); };
  wordPicker.appendChild(b);
});
function showBlocks(w){
  const d = words[w];
  blockStage.innerHTML = `
    <div class="block amdau"><span class="lbl">Âm đầu</span>${d.amdau}</div>
    <div class="block van"><span class="lbl">Vần</span>${d.van}</div>
    <div class="block thanh"><span class="lbl">Thanh điệu</span>${d.thanh}</div>`;
  requestAnimationFrame(()=>{
    document.querySelectorAll('.block').forEach((el,i)=> setTimeout(()=>el.classList.add('show'), i*130));
  });
}
showBlocks(Object.keys(words)[0]);

// ---------- TONE STRIP ----------
const toneStrip = document.getElementById('toneStrip');
const toneMeaning = document.getElementById('toneMeaning');
tones.forEach(t=>{
  const el = document.createElement('div');
  el.className = 'tone-tile';
  el.innerHTML = `<div class="syll">${t.s}</div><div class="tname">${t.n}</div>`;
  el.onclick = ()=>{ toneMeaning.textContent = `${t.s} → ${t.m}`; };
  toneStrip.appendChild(el);
});

// ---------- WORD GRID (FLIP) ----------
const wordGrid = document.getElementById('wordGrid');
Object.entries(gridWords).forEach(([w,d])=>{
  const card = document.createElement('div');
  card.className = 'flip-card';
  card.innerHTML = `
    <div class="flip-inner">
      <div class="flip-front">${w}<span class="tap">(bấm để xem)</span></div>
      <div class="flip-back">
        <div><b>Âm đầu:</b> ${d.amdau}</div>
        <div><b>Vần:</b> ${d.van}</div>
        <div><b>Thanh:</b> ${d.thanh}</div>
      </div>
    </div>`;
  card.onclick = ()=> card.classList.toggle('flipped');
  wordGrid.appendChild(card);
});

// ---------- QUIZ ----------
const quizGrid = document.getElementById('quizGrid');
quizData.forEach(q=>{
  const item = document.createElement('div');
  item.className = 'quiz-item';
  const choiceHtml = q.choices.map(c=>`<button class="qchoice" data-c="${c}">${c}</button>`).join('');
  item.innerHTML = `
    <div class="quiz-word">${q.word.replace('...', `<span class="blank">${'　'}</span>`)}</div>
    <div class="quiz-choices">${choiceHtml}</div>
    <div class="qfeedback"></div>`;
  const fb = item.querySelector('.qfeedback');
  item.querySelectorAll('.qchoice').forEach(btn=>{
    btn.onclick = ()=>{
      const isRight = btn.dataset.c === q.correct;
      item.querySelectorAll('.qchoice').forEach(b=>b.classList.remove('correct','wrong'));
      btn.classList.add(isRight?'correct':'wrong');
      fb.textContent = isRight ? `Đúng rồi! → ${q.answer}` : 'Thử lại nhé — nghĩ xem âm sau là e/ê/i hay không?';
    };
  });
  quizGrid.appendChild(item);
});

// ---------- PASSAGE CHIPS ----------
const passageEl = document.getElementById('passage');
let html = passageText;
Object.entries(passageChips).forEach(([phrase,info])=>{
  html = html.replace(phrase, `<span class="chip" data-phrase="${phrase}">${phrase}</span>`);
});
passageEl.innerHTML = html;
passageEl.querySelectorAll('.chip').forEach(chip=>{
  chip.onclick = ()=>{
    const info = passageChips[chip.dataset.phrase];
    const already = chip.classList.contains('tagged');
    document.querySelectorAll('.tooltip').forEach(t=>t.remove());
    if(already){ chip.classList.remove('tagged','ghep','lay'); return; }
    chip.classList.add('tagged', info.type==='ghep'?'ghep':'lay');
    const tip = document.createElement('span');
    tip.className='tooltip';
    tip.textContent = info.why;
    chip.appendChild(tip);
  };
});

// ---------- PHAN XA GAME ----------
const prAmdauEl = document.getElementById('prAmdau');
const prVanEl = document.getElementById('prVan');
const prWord = document.getElementById('prWord');
const prStatus = document.getElementById('prStatus');
let selAm = null, selVan = null;
prAmdauList.forEach(a=>{
  const b = document.createElement('button');
  b.className='pr-chip'; b.textContent=a;
  b.onclick=()=>{ document.querySelectorAll('#prAmdau .pr-chip').forEach(x=>x.classList.remove('sel')); b.classList.add('sel'); selAm=a; updatePR(); };
  prAmdauEl.appendChild(b);
});
prVanList.forEach(v=>{
  const b = document.createElement('button');
  b.className='pr-chip'; b.textContent=v;
  b.onclick=()=>{ document.querySelectorAll('#prVan .pr-chip').forEach(x=>x.classList.remove('sel')); b.classList.add('sel'); selVan=v; updatePR(); };
  prVanEl.appendChild(b);
});
function updatePR(){
  if(!selAm || !selVan){ return; }
  const combo = selAm + selVan;
  prWord.textContent = combo;
  if(validCombos.has(combo)){
    prStatus.textContent = '✓ Đúng là một từ có nghĩa!';
    prStatus.className = 'pr-status ok';
  } else {
    prStatus.textContent = 'Con thử đọc to xem — có phải từ không? Hỏi gia sư nhé!';
    prStatus.className = 'pr-status discover';
  }
}

// ---------- SCROLL RAIL ----------
const sections = ['s0','s1','s2','s3','s4','s5'];
const rail = document.getElementById('rail');
sections.forEach(id=>{
  const a = document.createElement('a');
  a.href = '#'+id;
  rail.appendChild(a);
});
const railLinks = rail.querySelectorAll('a');
const obs = new IntersectionObserver(entries=>{
  entries.forEach(e=>{
    if(e.isIntersecting){
      const idx = sections.indexOf(e.target.id);
      railLinks.forEach(l=>l.classList.remove('active'));
      if(railLinks[idx]) railLinks[idx].classList.add('active');
    }
  });
},{threshold:0.5});
sections.forEach(id=>{ const el=document.getElementById(id); if(el) obs.observe(el); });
</script>
</body>
</html>
