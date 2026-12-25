# Word-Blast-
Game to help people who are learning Mandarin 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1">
<title>字塊爆破 Word Blast</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#1d2b53;color:#fff;font-family:system-ui,"Noto Sans TC","PingFang TC",sans-serif;text-align:center}
main{width:min(100vw,400px);margin:auto;padding:8px}
h1{font-size:1.3rem;margin:4px;color:#ffd166}
#board{display:grid;grid-template-columns:repeat(8,1fr);gap:3px;background:#101a38;padding:5px;border-radius:10px}
.cell{aspect-ratio:1;border-radius:6px;background:#2b3a67;display:flex;align-items:center;justify-content:center;font-size:clamp(18px,6vw,26px);user-select:none}
.full{background:#ffe8b0;color:#222}
.ghost{background:#7f8fc4;color:#fff}
.boom{background:#5ee08a;color:#123}
#tray{display:flex;justify-content:space-around;align-items:center;height:150px;touch-action:none}
.piece{display:grid;gap:2px;cursor:grab;padding:8px;touch-action:none}
.piece .cell{width:28px;height:28px;font-size:18px}
#drag{position:fixed;pointer-events:none;opacity:.85}
#msg{min-height:3em;color:#8ecae6}
button{font:inherit;padding:8px 16px;border:0;border-radius:8px;background:#ffd166;cursor:pointer}
details{text-align:left;margin-top:8px}
</style>
</head>
<body>
<main>
<h1>字塊爆破 Word Blast</h1>
<div id="setup">Loading Python…</div>
<div id="game" hidden>
<div>Score <b id="score">0</b> · Best <b id="best">0</b></div>
<p id="msg"></p>
<div id="board"></div>
<div id="tray"></div>
<button id="new">New game</button>
<details open><summary>Words to make (→ or ↓)</summary><div id="list"></div></details>
<button id="change">Change level</button>
</div>
</main>
<script type="text/python" id="py">
import json

# The questions asked before the game starts
QUESTIONS = [
    {"key": "level", "text": "What is your Mandarin level?",
     "options": ["Beginner", "Intermediate", "Advanced"]},
    {"key": "topic", "text": "What do you want to practice?",
     "options": ["Food and drink", "Daily life"]},
]

# [word, pinyin, meaning]. Add your own words here.
WORDS = {
    "Food and drink": {
        "Beginner": [["牛奶","niúnǎi","milk"],["牛肉","niúròu","beef"],["奶茶","nǎichá","milk tea"],["紅茶","hóngchá","black tea"],["雞肉","jīròu","chicken"]],
        "Intermediate": [["豆漿","dòujiāng","soy milk"],["豆腐","dòufu","tofu"],["蛋餅","dànbǐng","egg crepe"],["雞蛋","jīdàn","egg"],["果汁","guǒzhī","juice"],["果醬","guǒjiàng","jam"],["漿果","jiāngguǒ","berry"]],
        "Advanced": [["滷味","lǔwèi","braised snacks"],["滷蛋","lǔdàn","braised egg"],["味噌","wèicēng","miso"],["香菜","xiāngcài","coriander"],["香腸","xiāngcháng","sausage"],["腸粉","chángfěn","rice noodle roll"],["米粉","mǐfěn","rice vermicelli"],["菜脯","càifǔ","dried radish"]],
    },
    "Daily life": {
        "Beginner": [["學生","xuéshēng","student"],["學校","xuéxiào","school"],["大學","dàxué","university"],["老師","lǎoshī","teacher"],["大人","dàrén","adult"]],
        "Intermediate": [["車站","chēzhàn","station"],["公車","gōngchē","bus"],["公園","gōngyuán","park"],["火車","huǒchē","train"],["火鍋","huǒguō","hotpot"],["車票","chēpiào","ticket"]],
        "Advanced": [["發票","fāpiào","receipt"],["發燒","fāshāo","fever"],["燒餅","shāobǐng","baked flatbread"],["押金","yājīn","deposit"],["租金","zūjīn","rent"],["房租","fángzū","rent for a home"],["房東","fángdōng","landlord"]],
    },
}

TIPS = {
    "Beginner": "Tip: say each word aloud when it explodes.",
    "Intermediate": "Tip: try using each word in a sentence.",
    "Advanced": "Tip: the meanings are hidden. Recall them before you look.",
}

def get_questions():
    return json.dumps(QUESTIONS)

def setup(level, topic):
    return json.dumps({
        "words": WORDS[topic][level],
        "show_help": level != "Advanced",
        "tip": TIPS[level],
    })
</script>
<script type="module">
import {loadMicroPython} from "https://cdn.jsdelivr.net/npm/@micropython/micropython-webassembly-pyscript@1.24.1/micropython.mjs";
// The words come from the Python code above.
let WORDS=[], showHelp=true, tip="";
const SHAPES=[[[0,0]],[[0,0],[0,1]],[[0,0],[1,0]],[[0,0],[0,1],[0,2]],[[0,0],[1,0],[2,0]],[[0,0],[1,0],[1,1]],[[0,1],[1,0],[1,1]],[[0,0],[0,1],[1,0],[1,1]]];
const N=8, $=id=>document.getElementById(id);
let grid,pieces,score,best=0,drag=null,busy=false;
try{best=+localStorage.getItem("wb-best")||0}catch{}
const rand=a=>a[Math.floor(Math.random()*a.length)];
let chars=[];   // common characters appear more often

const cells=Array.from({length:64},()=>$("board").appendChild(Object.assign(document.createElement("div"),{className:"cell"})));

function makePiece(){return rand(SHAPES).map(([r,c])=>({r,c,ch:rand(chars)}))}
function newGame(){
  if(busy)return;
  grid=Array.from({length:N},()=>Array(N).fill(""));score=0;
  pieces=[0,1,2].map(makePiece);
  $("msg").textContent="Drag a piece onto the board. "+tip;draw();
}
function draw(){
  grid.flat().forEach((ch,i)=>{cells[i].textContent=ch;cells[i].className="cell"+(ch?" full":"")});
  $("score").textContent=score;$("best").textContent=best;
  $("tray").innerHTML="";
  pieces.forEach((p,i)=>{
    const el=p?pieceEl(p):document.createElement("div");
    if(p)el.onpointerdown=e=>startDrag(e,i);
    $("tray").appendChild(el);
  });
}
function pieceEl(p,size){
  const el=document.createElement("div");el.className="piece";
  el.style.gridTemplateColumns=`repeat(${Math.max(...p.map(b=>b.c))+1},${size?size+"px":"28px"})`;
  p.forEach(b=>{
    const d=document.createElement("div");d.className="cell full";d.textContent=b.ch;
    d.style.gridArea=`${b.r+1}/${b.c+1}`;
    if(size){d.style.width=d.style.height=size+"px"}
    el.appendChild(d);
  });
  return el;
}
const fits=(p,r,c)=>p.every(b=>r+b.r>=0&&r+b.r<N&&c+b.c>=0&&c+b.c<N&&!grid[r+b.r][c+b.c]);
const canPlace=p=>grid.some((row,r)=>row.some((_,c)=>fits(p,r,c)));

function startDrag(e,i){
  if(busy||drag)return;
  e.preventDefault();
  const size=cells[0].getBoundingClientRect().width;
  const el=pieceEl(pieces[i],size);el.id="drag";document.body.appendChild(el);
  drag={i,el,size,spot:null};moveDrag(e);
}
function moveDrag(e){
  if(!drag)return;
  const p=pieces[drag.i], w=drag.el.offsetWidth, h=drag.el.offsetHeight;
  const x=e.clientX-w/2, y=e.clientY-h-30;   // keep the piece above the finger
  drag.el.style.left=x+"px";drag.el.style.top=y+"px";
  const a=cells[0].getBoundingClientRect(), step=cells[1].getBoundingClientRect().left-a.left;
  const c=Math.round((x+8-a.left)/step), r=Math.round((y+8-a.top)/step);
  drag.spot=fits(p,r,c)?[r,c]:null;
  grid.flat().forEach((ch,k)=>{cells[k].textContent=ch;cells[k].className="cell"+(ch?" full":"")});
  if(drag.spot)p.forEach(b=>{const t=cells[(r+b.r)*N+c+b.c];t.textContent=b.ch;t.className="cell ghost"});
}
function endDrag(){
  if(!drag)return;
  const {i,el,spot}=drag;el.remove();drag=null;
  spot?place(i,...spot):draw();
}
// finds words and full lines; returns cells to clear
function findClears(){
  const gone=new Set(), found=[];
  for(let r=0;r<N;r++)for(let c=0;c<N;c++){
    for(const [dr,dc] of [[0,1],[1,0]]){
      const next=grid[r+dr]?.[c+dc];
      const w=WORDS.find(w=>grid[r][c]&&next&&w[0]===grid[r][c]+next);
      if(w){found.push(w);gone.add(r*N+c);gone.add((r+dr)*N+c+dc)}
    }
  }
  let lines=0;
  for(let a=0;a<N;a++){
    if(grid[a].every(Boolean)){lines++;for(let b=0;b<N;b++)gone.add(a*N+b)}
    if(grid.every(row=>row[a])){lines++;for(let b=0;b<N;b++)gone.add(b*N+a)}
  }
  return {gone,found,lines};
}
function place(i,r,c){
  pieces[i].forEach(b=>grid[r+b.r][c+b.c]=b.ch);
  score+=pieces[i].length;pieces[i]=null;
  if(pieces.every(p=>!p))pieces=[0,1,2].map(makePiece);
  const {gone,found,lines}=findClears();
  draw();
  if(!gone.size)return finish();
  busy=true;
  score+=found.length*20+lines*10;
  gone.forEach(k=>cells[k].className="cell boom");
  $("msg").textContent=found.length?found.map(w=>`${w[0]} ${w[1]} = ${w[2]}`).join(" · "):"Line cleared!";
  if(found.length&&"speechSynthesis" in window){
    speechSynthesis.cancel();
    const u=new SpeechSynthesisUtterance(found.map(w=>w[0]).join("，"));u.lang="zh-TW";speechSynthesis.speak(u);
  }
  setTimeout(()=>{gone.forEach(k=>grid[Math.floor(k/N)][k%N]="");busy=false;draw();finish()},600);
}
function finish(){
  if(score>best){best=score;try{localStorage.setItem("wb-best",best)}catch{}}
  $("best").textContent=best;$("score").textContent=score;
  if(!pieces.some(p=>p&&canPlace(p)))$("msg").textContent=`Game over! Final score: ${score}`;
}
addEventListener("pointermove",moveDrag);
addEventListener("pointerup",endDrag);
addEventListener("pointercancel",()=>{if(drag){drag.el.remove();drag=null;draw()}});
$("new").onclick=newGame;

let py;
function ask(questions,answers={},n=0){
  const q=questions[n];
  if(!q)return begin(answers);
  $("setup").innerHTML=`<p>${q.text}</p>`;
  q.options.forEach(o=>{
    const b=document.createElement("button");b.textContent=o;
    b.style.cssText="display:block;width:100%;margin:8px 0";
    b.onclick=()=>ask(questions,{...answers,[q.key]:o},n+1);
    $("setup").appendChild(b);
  });
}
function begin(a){
  const cfg=JSON.parse(py.globals.get("setup")(a.level,a.topic));
  WORDS=cfg.words;showHelp=cfg.show_help;tip=cfg.tip;
  chars=WORDS.flatMap(w=>[...w[0]]);
  $("list").innerHTML=WORDS.map(w=>showHelp?`<div><b>${w[0]}</b> ${w[1]}: ${w[2]}</div>`:`<div><b>${w[0]}</b></div>`).join("");
  $("setup").hidden=true;$("game").hidden=false;newGame();
}
const questions=()=>JSON.parse(py.globals.get("get_questions")());
$("change").onclick=()=>{if(busy)return;$("game").hidden=true;$("setup").hidden=false;ask(questions())};
try{
  py=await loadMicroPython();
  py.runPython($("py").textContent);
  ask(questions());
}catch(e){$("setup").textContent="Python could not load. Check your internet connection and reload.";console.error(e)}
</script>
</body>
</html>
