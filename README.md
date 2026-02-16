# Youngtal-chess-web-2Player-
chess-web
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<title>Chess Compact Board</title>
<style>
body{
 background:#222;
 color:white;
 display:flex;
 justify-content:center;
 align-items:center;
 height:100vh;
 font-family:Arial;
}
#menu{text-align:center;}
button{
 padding:12px 30px;
 font-size:18px;
 margin:10px;
 cursor:pointer;
 border:none;
 border-radius:6px;
}
.play{background:#4caf50;color:white;}
.exit{background:#f44336;color:white;}
#game{display:none;}
#board{
 display:grid;
 grid-template-columns:repeat(8,52px);
 border:4px solid #444;
}
.cell{
 width:52px;height:52px;
 font-size:32px;
 display:flex;
 justify-content:center;
 align-items:center;
 cursor:pointer;
 position:relative;
}
.white{background:#f0d9b5;}
.black{background:#b58863;}
.selected{outline:3px solid red;}
.move::after{
 content:"";
 width:14px;height:14px;
 border-radius:50%;
 background:rgba(0,0,0,0.35);
 position:absolute;
}
.white-piece{color:#fff;}
.black-piece{color:#000;}
</style>
</head>
<body>

<div id="menu">
 <h1>♟ Chess Game</h1>
 <button class="play" onclick="startGame()">Play</button>
 <button class="exit" onclick="exitGame()">Exit</button>
</div>

<div id="game">
 <h3 id="status">ตา: ขาว</h3>
 <div id="board"></div>
 <br>
 <button class="exit" onclick="exitGame()">Exit</button>
</div>

<script>
const icons={
 r:"♜",n:"♞",b:"♝",q:"♛",k:"♚",p:"♟",
 R:"♖",N:"♘",B:"♗",Q:"♕",K:"♔",P:"♙"
};

let board, turn, selected, legal;

const boardEl=document.getElementById("board");
const statusEl=document.getElementById("status");

function resetGame(){
 board=[
  ["r","n","b","q","k","b","n","r"],
  ["p","p","p","p","p","p","p","p"],
  ["","","","","","","",""],
  ["","","","","","","",""],
  ["","","","","","","",""],
  ["","","","","","","",""],
  ["P","P","P","P","P","P","P","P"],
  ["R","N","B","Q","K","B","N","R"]
 ];
 turn="white";
 selected=null;
 legal=[];
 statusEl.textContent="ตา: ขาว";
 draw();
}

function startGame(){
 document.getElementById("menu").style.display="none";
 document.getElementById("game").style.display="block";
 resetGame();
}
function exitGame(){
 document.getElementById("game").style.display="none";
 document.getElementById("menu").style.display="block";
}

function draw(){
 boardEl.innerHTML="";
 for(let r=0;r<8;r++){
  for(let c=0;c<8;c++){
   const d=document.createElement("div");
   d.className="cell "+((r+c)%2?"black":"white");
   const p=board[r][c];
   if(p){
    const s=document.createElement("span");
    s.textContent=icons[p];
    s.className=p===p.toUpperCase()?"white-piece":"black-piece";
    d.appendChild(s);
   }
   d.onclick=()=>clickCell(r,c);
   boardEl.appendChild(d);
  }
 }
}

function isOwn(p){return turn==="white"?p===p.toUpperCase():p===p.toLowerCase();}
function isEnemy(p){return turn==="white"?p===p.toLowerCase():p===p.toUpperCase();}
function opponent(){return turn==="white"?"black":"white";}

function clickCell(r,c){
 clearHL();
 if(selected && legal.some(m=>m.r===r&&m.c===c)){
  move(selected.r,selected.c,r,c);
  turn=opponent();
  statusEl.textContent="ตา: "+(turn==="white"?"ขาว":"ดำ");
  selected=null; legal=[];
  draw(); return;
 }
 if(board[r][c] && isOwn(board[r][c])){
  selected={r,c};
  legal=getLegalMoves(r,c);
  highlight(r,c);
 }
}

function move(sr,sc,tr,tc){
 board[tr][tc]=board[sr][sc];
 board[sr][sc]="";
}

function getLegalMoves(r,c){
 return getPseudoMoves(r,c);
}

function getPseudoMoves(r,c){
 const p=board[r][c];
 let m=[];
 const a=Math.abs;

 /* ===== PAWN (ถูกกติกา 100%) ===== */
 if(p.toLowerCase()==="p"){
  const dir = p==="P" ? -1 : 1;
  const startRow = p==="P" ? 6 : 1;

  // เดินหน้า 1 ช่อง
  if(board[r+dir]?.[c] === ""){
   m.push({r:r+dir, c});

   // เดิน 2 ช่องเฉพาะตาแรก
   if(r===startRow && board[r+dir*2]?.[c]===""){
    m.push({r:r+dir*2, c});
   }
  }

  // กินเฉพาะทแยง
  for(let dc of [-1,1]){
   if(board[r+dir]?.[c+dc] && isEnemy(board[r+dir][c+dc])){
    m.push({r:r+dir, c:c+dc});
   }
  }
 }

 /* ROOK / BISHOP / QUEEN */
 if("rbq".includes(p.toLowerCase())){
  const dirs={
   r:[[1,0],[-1,0],[0,1],[0,-1]],
   b:[[1,1],[1,-1],[-1,1],[-1,-1]],
   q:[[1,0],[-1,0],[0,1],[0,-1],[1,1],[1,-1],[-1,1],[-1,-1]]
  }[p.toLowerCase()];
  for(const[dR,dC] of dirs){
   let nr=r+dR,nc=c+dC;
   while(nr>=0&&nr<8&&nc>=0&&nc<8){
    if(board[nr][nc]==="") m.push({r:nr,c:nc});
    else{if(isEnemy(board[nr][nc]))m.push({r:nr,c:nc});break;}
    nr+=dR; nc+=dC;
   }
  }
 }

 /* KNIGHT */
 if(p.toLowerCase()==="n"){
  for(let dr of [-2,-1,1,2])
   for(let dc of [-2,-1,1,2])
    if(a(dr)+a(dc)===3){
     let nr=r+dr,nc=c+dc;
     if(board[nr]?.[nc]!==undefined && (!board[nr][nc]||isEnemy(board[nr][nc])))
      m.push({r:nr,c:nc});
    }
 }

 /* KING */
 if(p.toLowerCase()==="k"){
  for(let dr=-1;dr<=1;dr++)
   for(let dc=-1;dc<=1;dc++){
    let nr=r+dr,nc=c+dc;
    if(board[nr]?.[nc]!==undefined && (!board[nr][nc]||isEnemy(board[nr][nc])))
     m.push({r:nr,c:nc});
   }
 }

 return m;
}

function highlight(r,c){
 document.querySelectorAll(".cell").forEach((e,i)=>{
  const rr=Math.floor(i/8),cc=i%8;
  if(rr===r&&cc===c) e.classList.add("selected");
  legal.forEach(m=>{if(m.r===rr&&m.c===cc)e.classList.add("move");});
 });
}
function clearHL(){
 document.querySelectorAll(".cell").forEach(e=>e.classList.remove("selected","move"));
}
</script>
</body>
</html>
