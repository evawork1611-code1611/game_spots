[卡片翻翻樂.html](https://github.com/user-attachments/files/36915234/default.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#174a55">
  <title>臺灣小吃翻牌配對</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #19383d;
      --teal: #174a55;
      --orange: #d97745;
      --cream: #fbf8f1;
    }

    * { box-sizing: border-box; }

    body {
      min-height: 100vh;
      margin: 0;
      padding: 28px 16px 40px;
      background: radial-gradient(circle at top, #fffdf8, var(--cream) 65%);
      color: var(--ink);
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    .game {
      width: min(100%, 520px);
      margin: 0 auto;
    }

    header { text-align: center; }

    .eyebrow {
      margin: 0;
      color: var(--orange);
      font-size: 13px;
      font-weight: 800;
      letter-spacing: .16em;
    }

    h1 {
      margin: 6px 0 4px;
      color: var(--teal);
      font-size: clamp(27px, 7vw, 36px);
    }

    .subtitle { margin: 0; color: #647476; }

    .scoreboard {
      display: flex;
      justify-content: center;
      gap: 12px;
      margin: 22px 0 14px;
    }

    .score {
      min-width: 130px;
      padding: 10px 16px;
      border: 1px solid #e8e0d2;
      border-radius: 14px;
      background: #fff;
      text-align: center;
      box-shadow: 0 5px 16px #19383d0a;
    }

    .score span { display: block; color: #657476; font-size: 13px; }
    .score strong { display: block; color: var(--teal); font-size: 23px; }

    .board {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: clamp(8px, 2.5vw, 12px);
      perspective: 900px;
    }

    .card {
      position: relative;
      aspect-ratio: 1 / 1;
      padding: 0;
      border: 0;
      border-radius: 15px;
      background: transparent;
      cursor: pointer;
      -webkit-tap-highlight-color: transparent;
      perspective: 700px;
    }

    .card-inner {
      position: absolute;
      inset: 0;
      display: grid;
      place-items: center;
      border: 2px solid transparent;
      border-radius: inherit;
      background: var(--teal);
      color: #fff;
      font-size: clamp(21px, 7vw, 30px);
      box-shadow: 0 5px 12px #19383d22;
      transition: transform .24s ease, background .24s ease, border-color .24s ease;
      backface-visibility: hidden;
    }

    .card-inner::before { content: "✦"; }
    .card-face {
      position: absolute;
      inset: 0;
      display: grid;
      place-items: center;
      padding: 4px;
      border: 2px solid #f0dfc8;
      border-radius: inherit;
      background: #fff;
      color: var(--ink);
      font-size: clamp(12px, 3.6vw, 16px);
      font-weight: 800;
      line-height: 1.25;
      opacity: 0;
      transform: rotateY(180deg);
      transition: transform .24s ease, opacity .12s ease;
      backface-visibility: hidden;
    }

    .card.is-open .card-inner { transform: rotateY(180deg); }
    .card.is-open .card-face { opacity: 1; transform: rotateY(0); }
    .card.is-matched { cursor: default; }
    .card.is-matched .card-face { border-color: #9ac9ac; background: #edf8ef; color: #286343; }
    .card:focus-visible { outline: 3px solid var(--orange); outline-offset: 3px; }

    .message {
      min-height: 28px;
      margin: 16px 0 12px;
      color: var(--teal);
      font-weight: 700;
      text-align: center;
    }

    .restart {
      display: block;
      min-height: 48px;
      margin: 0 auto;
      padding: 11px 26px;
      border: 0;
      border-radius: 999px;
      background: var(--orange);
      color: #fff;
      font: inherit;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 5px 12px #b9582c30;
    }

    .restart:hover { background: #bf6034; }
    .restart:focus-visible { outline: 3px solid var(--teal); outline-offset: 3px; }
    .hint { margin: 15px 0 0; color: #718082; font-size: 13px; text-align: center; }

    @media (max-width: 360px) {
      body { padding-right: 12px; padding-left: 12px; }
      .score { min-width: 118px; padding-right: 10px; padding-left: 10px; }
      .card { border-radius: 11px; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <main class="game">
    <header>
      <p class="eyebrow">TAIWAN SNACKS · MEMORY GAME</p>
      <h1>臺灣小吃翻牌配對</h1>
      <p class="subtitle">翻開兩張牌，找出 8 組美味小吃！</p>
    </header>

    <section class="scoreboard" aria-label="遊戲紀錄">
      <div class="score"><span>翻牌次數</span><strong id="moves">0</strong></div>
      <div class="score"><span>最佳紀錄</span><strong id="best">—</strong></div>
    </section>

    <section class="board" id="board" aria-label="配對遊戲牌面"></section>
    <p class="message" id="message" role="status" aria-live="polite">點一張牌開始遊戲！</p>
    <button class="restart" id="restart" type="button">重新開始</button>
    <p class="hint">最佳紀錄會保存在這台裝置的瀏覽器裡。</p>
  </main>

  <script>
    // 這 8 種臺灣小吃各會出現兩次，合計 16 張牌。
    const snacks = ["珍珠奶茶", "蚵仔煎", "牛肉麵", "雞排", "臭豆腐", "刈包", "滷肉飯", "蔥油餅"];
    const board = document.getElementById("board");
    const movesDisplay = document.getElementById("moves");
    const bestDisplay = document.getElementById("best");
    const message = document.getElementById("message");
    const restartButton = document.getElementById("restart");
    const bestStorageKey = "taiwanSnackMemoryBest";

    let firstCard = null;
    let secondCard = null;
    let lockBoard = false;
    let moves = 0;
    let matchedPairs = 0;
    let mismatchTimer = null;

    // 將陣列以 Fisher–Yates 演算法打亂，讓每次開局牌序不同。
    function shuffle(cards) {
      for (let i = cards.length - 1; i > 0; i--) {
        const randomIndex = Math.floor(Math.random() * (i + 1));
        [cards[i], cards[randomIndex]] = [cards[randomIndex], cards[i]];
      }
      return cards;
    }

    // 讀取並顯示先前保存在瀏覽器中的最佳翻牌次數。
    function showBestRecord() {
      const best = localStorage.getItem(bestStorageKey);
      bestDisplay.textContent = best ? `${best} 次` : "—";
    }

    // 建立 16 張牌並重置這一局的遊戲狀態。
    function startGame() {
      if (mismatchTimer !== null) {
        clearTimeout(mismatchTimer);
        mismatchTimer = null;
      }

      const cards = shuffle([...snacks, ...snacks]);
      board.replaceChildren();
      firstCard = null;
      secondCard = null;
      lockBoard = false;
      moves = 0;
      matchedPairs = 0;
      movesDisplay.textContent = "0";
      message.textContent = "點一張牌開始遊戲！";

      cards.forEach((snack, index) => {
        const card = document.createElement("button");
        card.type = "button";
        card.className = "card";
        card.dataset.snack = snack;
        card.setAttribute("aria-label", `第 ${index + 1} 張牌，尚未翻開`);
        card.setAttribute("aria-pressed", "false");
        card.innerHTML = '<span class="card-inner" aria-hidden="true"></span>' +
          `<span class="card-face" aria-hidden="true">${snack}</span>`;
        card.addEventListener("click", () => flipCard(card, index));
        board.appendChild(card);
      });

      showBestRecord();
    }

    // 翻開選取的牌；已有兩張牌正在確認時，暫時忽略其他點擊。
    function flipCard(card, index) {
      if (lockBoard || card.classList.contains("is-open") || card.classList.contains("is-matched")) return;

      card.classList.add("is-open");
      card.setAttribute("aria-pressed", "true");
      card.setAttribute("aria-label", `第 ${index + 1} 張牌：${card.dataset.snack}`);

      if (!firstCard) {
        firstCard = card;
        message.textContent = "再翻一張牌看看！";
        return;
      }

      secondCard = card;
      moves += 1;
      movesDisplay.textContent = String(moves);
      checkMatch();
    }

    // 兩張相同就保留；不同則稍作停留後蓋回去。
    function checkMatch() {
      if (firstCard.dataset.snack === secondCard.dataset.snack) {
        firstCard.classList.add("is-matched");
        secondCard.classList.add("is-matched");
        firstCard.setAttribute("aria-label", `已配對：${firstCard.dataset.snack}`);
        secondCard.setAttribute("aria-label", `已配對：${secondCard.dataset.snack}`);
        firstCard = null;
        secondCard = null;
        matchedPairs += 1;

        if (matchedPairs === snacks.length) finishGame();
        else message.textContent = "配對成功！繼續找下一組。";
        return;
      }

      lockBoard = true;
      message.textContent = "不一樣，再試一次！";
      mismatchTimer = setTimeout(() => {
        [firstCard, secondCard].forEach((card) => {
          const cardIndex = Array.from(board.children).indexOf(card);
          card.classList.remove("is-open");
          card.setAttribute("aria-pressed", "false");
          card.setAttribute("aria-label", `第 ${cardIndex + 1} 張牌，尚未翻開`);
        });
        firstCard = null;
        secondCard = null;
        lockBoard = false;
        mismatchTimer = null;
        message.textContent = "換你了，再翻兩張牌！";
      }, 850);
    }

    // 全部配對完成時，更新最佳紀錄（以較少翻牌次數為佳）。
    function finishGame() {
      const previousBest = Number(localStorage.getItem(bestStorageKey));
      if (!previousBest || moves < previousBest) {
        localStorage.setItem(bestStorageKey, String(moves));
        message.textContent = `太棒了！你用 ${moves} 次完成配對，創下新紀錄！`;
      } else {
        message.textContent = `全部配對成功！這次共翻了 ${moves} 次。`;
      }
      showBestRecord();
    }

    // 按下重新開始後，重新洗牌並開始新的一局。
    restartButton.addEventListener("click", startGame);
    startGame();
  </script>
</body>
</html>
