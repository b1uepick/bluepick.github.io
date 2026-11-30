<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>도배 벽지 소요량 계산기</title>
<style>
:root{--bg:#f6f5f2;--card:#fff;--text:#222;--muted:#777;--line:#e4e1da;--accent:#2f6f5e;--accent-soft:#e3f0ec;--danger:#c0392b;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17191a;--card:#222527;--text:#eee;--muted:#9a9a9a;--line:#383c3f;--accent:#6fc2a9;--accent-soft:#25382f;--danger:#ff7b6b}}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--text);font-family:-apple-system,"Apple SD Gothic Neo","Malgun Gothic","Noto Sans KR",sans-serif;line-height:1.5}
.wrap{max-width:640px;margin:0 auto;padding:20px 16px 48px}
h1{font-size:22px;margin:8px 0 4px}
.sub{color:var(--muted);font-size:14px;margin:0 0 18px}
.tabs{display:flex;gap:6px;margin-bottom:12px}
.tab{flex:1;padding:11px 4px;border:1px solid var(--line);background:var(--card);color:var(--text);border-radius:10px;font-size:15px;cursor:pointer}
.tab.on{background:var(--accent);color:#fff;border-color:var(--accent);font-weight:700}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px}
.hint{font-size:13px;color:var(--muted);margin:0 0 12px}
.row{display:grid;grid-template-columns:24px 1fr 1fr 80px 36px;gap:6px;align-items:center;margin-bottom:8px}
.head{font-size:12px;color:var(--muted);margin-bottom:4px}
.idx{color:var(--muted);font-size:13px;text-align:center}
input{width:100%;padding:10px;font-size:16px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--text);min-width:0}
input:focus{outline:2px solid var(--accent);border-color:transparent}
.sum{font-size:14px;text-align:right;color:var(--muted)}
.sum b{color:var(--text)}
.del{border:none;background:none;color:var(--danger);font-size:20px;cursor:pointer}
.add{width:100%;margin-top:6px;padding:11px;border:1px dashed var(--accent);background:var(--accent-soft);color:var(--accent);border-radius:10px;font-size:15px;cursor:pointer}
.result{margin-top:14px;padding:14px;border-radius:12px;background:var(--accent-soft)}
.result .line{display:flex;justify-content:space-between;font-size:15px;padding:3px 0}
.result .big{font-size:26px;font-weight:800;color:var(--accent)}
.all{margin-top:18px}
.all h2{font-size:16px;margin:0 0 8px}
table{width:100%;border-collapse:collapse;font-size:14px}
th,td{padding:8px 4px;border-bottom:1px solid var(--line);text-align:right}
th:first-child,td:first-child{text-align:left}
th{color:var(--muted);font-weight:500;font-size:12px}
.reset{display:block;margin:0 0 10px auto;padding:9px 18px;background:var(--danger);border:none;color:#fff;border-radius:10px;cursor:pointer;font-size:14px;font-weight:700}
.reset:active{opacity:.8}
</style>
</head>
<body>
<div class="wrap">
  <h1>도배 벽지 소요량 계산기</h1>
  <p class="sub">치수(cm) × 폭수(장)를 입력하면 총 cm와 소요 롤 수가 자동 계산돼요.</p>
  <div class="tabs" id="tabs"></div>
  <button class="reset" id="reset">전체 초기화</button>
  <div class="card">
    <p class="hint" id="hint"></p>
    <div class="row head"><span></span><span>사이즈(cm)</span><span>폭수(장)</span><span style="text-align:right">합계(cm)</span><span></span></div>
    <div id="rows"></div>
    <button class="add" id="addBtn">+ 줄 추가</button>
    <div class="result">
      <div class="line"><span>총 길이</span><span><b id="totCm">0</b> cm (<span id="totM">0</span> m)</span></div>
      <div class="line"><span>나누는 기준</span><span id="div"></span></div>
      <div class="line"><span>계산값 (평)</span><span id="exact">0</span></div>
      <div class="line"><span>10평 기준</span><span class="big" id="roll10">0롤</span></div>
      <div class="line"><span>5평 기준</span><span class="big" id="roll5">0롤</span></div>
    </div>
  </div>
  <div class="card all">
    <h2>전체 요약</h2>
    <table><thead><tr><th>분류</th><th>총 cm</th><th>기준</th><th>계산값</th><th>10평 기준</th><th>5평 기준</th></tr></thead><tbody id="sumBody"></tbody></table>
  </div>
</div>
<script>
var CATS=[
  {key:"silk",name:"실크",m:31},
  {key:"wide",name:"합지광폭",m:35},
  {key:"narrow",name:"합지소폭",m:70}
];
var DEFAULT_ROWS=10;
function makeRows(){var a=[];for(var i=0;i<DEFAULT_ROWS;i++){a.push({s:"",n:""});}return a;}
var state={cur:"silk",data:{}};
CATS.forEach(function(c){state.data[c.key]=makeRows();});
try{var saved=localStorage.getItem("wp-calc");if(saved){var p=JSON.parse(saved);if(p&&p.data){state=p;CATS.forEach(function(c){var a=state.data[c.key]=state.data[c.key]||[];while(a.length<DEFAULT_ROWS){a.push({s:"",n:""});}});}}}catch(e){}
function save(){try{localStorage.setItem("wp-calc",JSON.stringify(state));}catch(e){}}
function num(v){var x=parseFloat(v);return isNaN(x)?0:x;}
function fmt(x,d){return x.toLocaleString("ko-KR",{maximumFractionDigits:d});}
function cat(){return CATS.filter(function(c){return c.key===state.cur;})[0];}
function py(ex){return Math.ceil(ex*10-1e-9);}
function total(key){return state.data[key].reduce(function(a,r){return a+num(r.s)*num(r.n);},0);}

function renderTabs(){
  var t=document.getElementById("tabs");t.innerHTML="";
  CATS.forEach(function(c){
    var b=document.createElement("button");
    b.className="tab"+(c.key===state.cur?" on":"");
    b.textContent=c.name;
    b.onclick=function(){state.cur=c.key;save();renderAll();};
    t.appendChild(b);
  });
}
function renderRows(){
  var box=document.getElementById("rows");box.innerHTML="";
  var rows=state.data[state.cur];
  rows.forEach(function(r,i){
    var d=document.createElement("div");d.className="row";
    d.innerHTML='<span class="idx">'+(i+1)+'</span>'+
      '<input type="number" inputmode="decimal" placeholder="예: 250" value="'+r.s+'">'+
      '<input type="number" inputmode="decimal" placeholder="예: 3" value="'+r.n+'">'+
      '<span class="sum"><b>'+fmt(num(r.s)*num(r.n),1)+'</b></span>'+
      '<button class="del" title="삭제">×</button>';
    var ins=d.querySelectorAll("input"),sum=d.querySelector(".sum b");
    function upd(){r.s=ins[0].value;r.n=ins[1].value;sum.textContent=fmt(num(r.s)*num(r.n),1);save();renderResult();}
    ins[0].oninput=upd;ins[1].oninput=upd;
    ins[0].onkeydown=function(e){if(e.key==="Enter"){ins[1].focus();}};
    ins[1].onkeydown=function(e){if(e.key==="Enter"){addRow(true);}};
    d.querySelector(".del").onclick=function(){
      if(rows.length>1){rows.splice(i,1);}else{r.s="";r.n="";}
      save();renderAll();
    };
    box.appendChild(d);
  });
}
function addRow(focus){
  state.data[state.cur].push({s:"",n:""});save();renderRows();renderResult();
  if(focus){var all=document.querySelectorAll("#rows .row");var last=all[all.length-1];if(last){last.querySelector("input").focus();}}
}
function renderResult(){
  var c=cat(),cm=total(c.key),ex=cm/(c.m*100);
  document.getElementById("totCm").textContent=fmt(cm,1);
  document.getElementById("totM").textContent=fmt(cm/100,2);
  document.getElementById("div").textContent=c.m+"m ("+fmt(c.m*100,0)+"cm)";
  document.getElementById("exact").textContent=fmt(py(ex),0)+" 평";
  document.getElementById("roll10").textContent="("+fmt(Math.ceil(py(ex)/10),0)+"롤)";
  document.getElementById("roll5").textContent="("+fmt(Math.ceil(py(ex)/5),0)+"롤)";
  document.getElementById("hint").textContent=c.name+" · 총 cm ÷ "+c.m+"m 로 계산합니다.";
  var body=document.getElementById("sumBody");body.innerHTML="";
  CATS.forEach(function(k){
    var t=total(k.key),e=t/(k.m*100);
    var tr=document.createElement("tr");
    tr.innerHTML="<td>"+k.name+"</td><td>"+fmt(t,1)+"</td><td>"+k.m+"m</td><td>"+fmt(py(e),0)+" 평</td><td><b>("+Math.ceil(py(e)/10)+"롤)</b></td><td><b>("+Math.ceil(py(e)/5)+"롤)</b></td>";
    body.appendChild(tr);
  });
}
function renderAll(){renderTabs();renderRows();renderResult();}
document.getElementById("addBtn").onclick=function(){addRow(true);};
document.getElementById("reset").onclick=function(){
  {
    CATS.forEach(function(c){state.data[c.key]=makeRows();});
    save();renderAll();
  }
};
renderAll();
</script>
</body>
</html>
