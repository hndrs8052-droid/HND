<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Game13 BY HND </title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f2f2f2;
    text-align: center;
    margin: 0; padding: 0;
  }
  #board {
    display: grid;
    grid-template-columns: repeat(10, 60px);
    grid-template-rows: repeat(10, 60px);
    gap: 2px;
    width: max-content;
    margin: 20px auto;
    background: #333;
    padding: 5px;
    border-radius: 8px;
  }
  .cell {
    background: white;
    border: 1px solid #666;
    color: black;
    font-weight: bold;
    position: relative;
    font-size: 14px;
    user-select: none;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    padding: 2px 4px;
  }
  .challenge {
    background: #c8e6c9;
  }
  .trap {
    background: #ffcdd2;
  }
  .player {
    position: absolute;
    font-size: 22px;
    bottom: 4px;
    right: 4px;
    user-select: none;
  }
  #info {
    margin-top: 10px;
    font-size: 18px;
  }
  #dice {
    font-size: 50px;
    margin: 15px;
  }
  button {
    font-size: 16px;
    padding: 10px 18px;
    margin: 0 10px 20px 10px;
    cursor: pointer;
  }
</style>
</head>
<body>

<h1>Game13 BY HND</h1>

<div id="board"></div>

<div id="info">
  <div>Giliran: <span id="turn">Player 1 👨</span></div>
  <div>Dadu: <span id="dice">-</span></div>
  <button id="rollBtn">Lempar Dadu</button>
  <button id="resetBtn">Ulangi Game</button>
</div>

<script>
  const boardSize = 100;
  const boardElement = document.getElementById("board");
  const turnDisplay = document.getElementById("turn");
  const diceDisplay = document.getElementById("dice");
  const rollBtn = document.getElementById("rollBtn");
  const resetBtn = document.getElementById("resetBtn");

  // Fungsi shuffle untuk acak array
  function shuffle(array) {
    for(let i=array.length-1; i>0; i--){
      const j = Math.floor(Math.random()*(i+1));
      [array[i], array[j]] = [array[j], array[i]];
    }
    return array;
  }

  let challenges = {};
  let traps = {};

  // Generate 40 challenge dan 15 trap acak di posisi valid
  function generateSpecialCells() {
    const availablePositions = [];
    for(let i=2; i<100; i++) availablePositions.push(i);
    shuffle(availablePositions);
    challenges = {};
    traps = {};

    const challengeTexts = [
      "Minum 1 teguk", "Nyanyi lagu", "Joget 10 detik", "Push up 5x", "Cerita rahasia",
      "Beri pijatan", "Tiru gaya hewan", "Ucapkan kata romantis", "Cerita lucu", "Pilih pemain minum",
      "Tutup mata 1 giliran", "Bertanya pribadi", "Ulangi kata lawan", "Pilih lagu", "Tebak kata",
      "Tulis pantun", "Lompat 3 kali", "Baca puisi", "Bersenandung", "Berjalan mundur 2 langkah",
      "Tepuk tangan", "Beri jempol lawan", "Jalan-jalan kecil", "Lakukan salam unik", "Tunjukkan ekspresi lucu",
      "Jangan bicara giliran ini", "Berdiri dengan satu kaki", "Jaga rahasia", "Mainkan alat musik", "Tanya lawan satu pertanyaan",
      "Berikan pujian", "Beri kode diam", "Lakukan gerakan ninja", "Berpose foto lucu", "Beri pelukan",
      "Pilih teman minum", "Lakukan gerakan unik", "Berteriak 'Hooraa!'", "Tukar tempat 1 langkah", "Berikan hadiah imajinasi"
    ];

    for(let i=0; i<40; i++){
      challenges[availablePositions[i]] = challengeTexts[i];
    }

    const trapPositions = availablePositions.slice(40, 55);
    const trapActions = [
      {text:"Mundur 2 langkah", steps:-2},
      {text:"Mundur 3 langkah", steps:-3},
      {text:"Mundur 4 langkah", steps:-4},
      {text:"Mundur 5 langkah", steps:-5},
      {text:"Maju 2 langkah", steps:2},
      {text:"Maju 3 langkah", steps:3},
      {text:"Maju 4 langkah", steps:4},
      {text:"Maju 5 langkah", steps:5},
      {text:"Mundur 6 langkah", steps:-6},
      {text:"Mundur 7 langkah", steps:-7},
      {text:"Maju 6 langkah", steps:6},
      {text:"Maju 7 langkah", steps:7},
      {text:"Mundur 8 langkah", steps:-8},
      {text:"Mundur 9 langkah", steps:-9},
      {text:"Maju 8 langkah", steps:8}
    ];

    for(let i=0; i<15; i++){
      traps[trapPositions[i]] = trapActions[i];
    }
  }

  // Buat papan zig-zag klasik
  function buildBoard(){
    boardElement.innerHTML = "";
    let reverse = false;
    for(let row=9; row>=0; row--){
      let rowCells = [];
      for(let col=0; col<10; col++){
        let number = row*10 + (reverse ? (10-col) : (col+1));
        const cell = document.createElement("div");
        cell.className = "cell";
        cell.textContent = number;

        if(challenges[number]){
          cell.classList.add("challenge");
          const desc = document.createElement("div");
          desc.style.fontSize = "10px";
          desc.style.marginTop = "2px";
          desc.textContent = challenges[number];
          cell.appendChild(desc);
        } else if(traps[number]){
          cell.classList.add("trap");
          const desc = document.createElement("div");
          desc.style.fontSize = "10px";
          desc.style.marginTop = "2px";
          desc.textContent = traps[number].text;
          cell.appendChild(desc);
        }
        rowCells.push(cell);
      }
      if(reverse) rowCells.reverse();
      rowCells.forEach(c => boardElement.appendChild(c));
      reverse = !reverse;
    }
  }

  // Pemain data
  const players = [
    {pos: 0, emoji:"👨"},
    {pos: 0, emoji:"👩"}
  ];
  let currentPlayer = 0;
  let turnCount = [0,0];
  let stoppedAt7 = [false,false];
  let canRoll = true;

  // Update posisi pemain di papan
  function updatePlayers(){
    document.querySelectorAll(".player").forEach(e => e.remove());
    players.forEach((player, idx) => {
      if(player.pos > 0){
        let posIndex = player.pos - 1;
        let row = 9 - Math.floor(posIndex/10);
        let col = posIndex % 10;
        if(((9 - row) % 2) === 1) col = 9 - col;
        let cellIndex = row*10 + col;
        const cell = boardElement.children[cellIndex];
        if(cell){
          const pElem = document.createElement("div");
          pElem.className = "player";
          pElem.textContent = player.emoji;
          if(players[0].pos === players[1].pos){
            pElem.style.bottom = idx===0 ? "4px" : "24px";
            pElem.style.right = idx===0 ? "4px" : "24px";
          }
          cell.appendChild(pElem);
        }
      }
    });
  }

  function sleep(ms){return new Promise(resolve=>setTimeout(resolve,ms));}

  // Gerakan player maju atau mundur animasi per langkah
  async function movePlayer(playerIdx, steps){
    let player = players[playerIdx];
    let dir = steps > 0 ? 1 : -1;
    for(let i=0; i<Math.abs(steps); i++){
      let nextPos = player.pos + dir;
      if(nextPos < 1) nextPos = 1;
      if(nextPos > 100) nextPos = 100;
      player.pos = nextPos;
      updatePlayers();
      await sleep(300);
    }
  }

  // Proses jebakan & tantangan
  async function processSpecial(playerIdx){
    let pos = players[playerIdx].pos;

    if(traps[pos]){
      alert(`Player ${playerIdx+1} kena jebakan: ${traps[pos].text}`);
      let steps = traps[pos].steps;
      await movePlayer(playerIdx, steps);
      await sleep(300);
    }

    if(challenges[pos]){
      alert(`Player ${playerIdx+1} dapat tantangan: ${challenges[pos]}`);
    }
  }

  // Giliran main
  async function playerTurn(){
    if(!canRoll) return;
    canRoll = false;
    let player = players[currentPlayer];
    turnCount[currentPlayer]++;

    // Cek apakah pemain harus berhenti di kolom 7 pada giliran ke-2 atau ke-3 jika belum pernah berhenti
    if(!stoppedAt7[currentPlayer] && (turnCount[currentPlayer] === 2 || turnCount[currentPlayer] === 3)){
      let dist = 7 - player.pos;
      let roll = Math.floor(Math.random()*6)+1;
      diceDisplay.textContent = roll;

      if(roll > dist){
        alert(`Player ${currentPlayer+1} harus berhenti di kolom 7 dulu, tidak boleh melewati!`);
        await movePlayer(currentPlayer, dist);
        stoppedAt7[currentPlayer] = true;
        updatePlayers();
        canRoll = true;
        turnDisplayFunc();
        return;
      } else if(roll === dist){
        await movePlayer(currentPlayer, roll);
        stoppedAt7[currentPlayer] = true;
        updatePlayers();
        alert(`Player ${currentPlayer+1} berhenti di kolom 7!`);
        canRoll = true;
        turnDisplayFunc();
        return;
      } else {
        await movePlayer(currentPlayer, roll);
        updatePlayers();
        canRoll = true;
        turnDisplayFunc();
        return;
      }
    }

    // Setelah berhenti di 7, lempar dadu normal
    let roll = Math.floor(Math.random()*6)+1;
    diceDisplay.textContent = roll;
    await movePlayer(currentPlayer, roll);
    if(player.pos > 100) player.pos = 100;
    updatePlayers();

    await processSpecial(currentPlayer);

    // Cek menang
    if(player.pos === 100){
      alert(`Player ${currentPlayer+1} menang!`);
      rollBtn.disabled = true;
      return;
    }

    currentPlayer = (currentPlayer + 1) % 2;
    canRoll = true;
    turnDisplayFunc();
  }

  // Update tampilan giliran
  function turnDisplayFunc(){
    turnDisplay.textContent = `Player ${currentPlayer+1} ${players[currentPlayer].emoji}`;
  }

  // Reset game
  function resetGame(){
    players[0].pos = 0;
    players[1].pos = 0;
    currentPlayer = 0;
    turnCount = [0,0];
    stoppedAt7 = [false,false];
    rollBtn.disabled = false;
    diceDisplay.textContent = "-";
    generateSpecialCells();
    buildBoard();
    updatePlayers();
    turnDisplayFunc();
  }

  rollBtn.addEventListener("click", playerTurn);
  resetBtn.addEventListener("click", resetGame);

  // Init game
  generateSpecialCells();
  buildBoard();
  updatePlayers();
  turnDisplayFunc();

</script>

</body>
</html>
