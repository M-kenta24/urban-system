# urban-system
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>三目並べ</title>

<style>
body{
    font-family: Arial, sans-serif;
    text-align:center;
    margin-top:30px;
}

#board{
    display:grid;
    grid-template-columns:repeat(3,100px);
    grid-template-rows:repeat(3,100px);
    gap:5px;
    justify-content:center;
    margin:20px auto;
}

.cell{
    width:100px;
    height:100px;
    font-size:48px;
    border:2px solid black;
    display:flex;
    align-items:center;
    justify-content:center;
    cursor:pointer;
}

#message{
    font-size:24px;
    margin-top:10px;
}

button{
    padding:10px 20px;
    font-size:16px;
}
</style>
</head>

<body>

<h1>三目並べ</h1>

<div id="board"></div>

<div id="message">○ の番です</div>

<button onclick="resetGame()">リセット</button>

<script>
const board = document.getElementById("board");
const message = document.getElementById("message");

let cells = Array(9).fill("");
let currentPlayer = "○";
let gameOver = false;

for(let i=0;i<9;i++){
    const cell = document.createElement("div");
    cell.classList.add("cell");
    cell.dataset.index = i;
    cell.addEventListener("click", handleClick);
    board.appendChild(cell);
}

function handleClick(e){
    const index = e.target.dataset.index;

    if(cells[index] !== "" || gameOver) return;

    cells[index] = currentPlayer;
    e.target.textContent = currentPlayer;

    if(checkWinner()){
        message.textContent = currentPlayer + " の勝ち！";
        gameOver = true;
        return;
    }

    if(cells.every(cell => cell !== "")){
        message.textContent = "引き分け！";
        gameOver = true;
        return;
    }

    currentPlayer = currentPlayer === "○" ? "×" : "○";
    message.textContent = currentPlayer + " の番です";
}

function checkWinner(){
    const patterns = [
        [0,1,2],[3,4,5],[6,7,8],
        [0,3,6],[1,4,7],[2,5,8],
        [0,4,8],[2,4,6]
    ];

    return patterns.some(pattern=>{
        const [a,b,c] = pattern;
        return cells[a] &&
               cells[a] === cells[b] &&
               cells[a] === cells[c];
    });
}

function resetGame(){
    cells = Array(9).fill("");
    currentPlayer = "○";
    gameOver = false;

    document.querySelectorAll(".cell").forEach(cell=>{
        cell.textContent = "";
    });

    message.textContent = "○ の番です";
}
</script>

</body>
</html>
