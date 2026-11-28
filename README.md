
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Monthly Budget Calculator</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  padding: 18px;
  font-family: Arial, sans-serif;
  background: #f3f0fa;
  color: #343047;
}

.container {
  max-width: 750px;
  margin: auto;
}

header {
  background: #66528e;
  color: white;
  padding: 28px 20px;
  border-radius: 18px;
  text-align: center;
  margin-bottom: 20px;
}

header h1 { margin: 0 0 8px; font-size: 25px; }
header p { margin: 0; font-size: 14px; }

.card {
  background: white;
  padding: 20px;
  border-radius: 15px;
  margin-bottom: 15px;
  box-shadow: 0 3px 12px #0000000b;
}

h2 {
  font-size: 18px;
  margin-top: 0;
  color: #66528e;
}

label {
  display: block;
  font-size: 13px;
  font-weight: bold;
  margin-bottom: 6px;
}

input {
  width: 100%;
  padding: 11px;
  border: 1px solid #d9d2e6;
  border-radius: 9px;
  font-size: 15px;
  outline: none;
}

input:focus { border-color: #8066b0; }

.income {
  border: 2px solid #a18acb;
  background: #faf8ff;
}

.category {
  border-left: 5px solid #8066a8;
}

.category-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 18px;
}

.category-heading h2 {
  margin: 0;
  line-height: 1.4;
}

.target {
  background: #eee8f7;
  color: #66528e;
  font-size: 12px;
  padding: 7px 10px;
  border-radius: 20px;
  white-space: nowrap;
}

.expense-item {
  display: grid;
  grid-template-columns: 1fr 125px 35px;
  gap: 8px;
  margin-bottom: 10px;
  align-items: end;
}

.expense-item input { min-width: 0; }

.delete-btn {
  width: 35px;
  height: 39px;
  padding: 0;
  margin: 0;
  background: #f8e5e8;
  color: #b54e60;
  font-size: 20px;
  border-radius: 8px;
}

.delete-btn:hover { background: #f3d3d9; }

.add-btn {
  width: 100%;
  background: #eee8f7;
  color: #66528e;
  padding: 11px;
  font-size: 13px;
  margin-top: 5px;
}

.add-btn:hover { background: #ddd3ee; }

.empty-message {
  font-size: 13px;
  color: #999;
  font-style: italic;
  margin: 12px 0;
}

.result {
  background: #f8f6fb;
  padding: 13px;
  border-radius: 9px;
  margin-top: 16px;
  font-size: 14px;
  line-height: 1.9;
}

.bar-bg {
  height: 9px;
  background: #e8e3ef;
  border-radius: 20px;
  overflow: hidden;
  margin: 8px 0;
}

.bar {
  height: 100%;
  width: 0%;
  background: #8066a8;
  border-radius: 20px;
  transition: width .3s;
}

.status { font-weight: bold; }

.summary {
  background: #66528e;
  color: white;
}

.summary h2 { color: white; }

.summary-row {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 0;
  border-bottom: 1px solid #ffffff40;
  font-size: 14px;
}

.summary-row strong { text-align: right; }

.balance {
  background: #eee8f7;
  color: #49366f;
  padding: 20px;
  border-radius: 12px;
  text-align: center;
  margin-top: 15px;
}

.balance h3 { margin: 0 0 10px; }

.big {
  font-size: 29px;
  font-weight: bold;
}

.analysis-item {
  padding: 10px 0;
  border-bottom: 1px solid #eee;
  font-size: 14px;
  line-height: 1.6;
}

button {
  border: none;
  border-radius: 9px;
  cursor: pointer;
  font-weight: bold;
}

.reset-btn {
  width: 100%;
  padding: 14px;
  background: #8066a8;
  color: white;
  font-size: 16px;
}

.reset-btn:hover { background: #66528e; }

.note {
  font-size: 12px;
  color: #777;
  line-height: 1.6;
}

/* MONTHS & HISTORY */
.month-card {
  display: flex;
  gap: 12px;
  align-items: end;
}

.month-card > div { flex: 1; }

.saved-note {
  font-size: 12px;
  color: #6c8f5e;
  margin: 8px 0 0;
}

.history-item {
  border: 1px solid #e8e3ef;
  border-radius: 12px;
  padding: 13px;
  margin-bottom: 10px;
  font-size: 14px;
}

.history-item.current {
  border: 2px solid #a18acb;
  background: #faf8ff;
}

.history-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 6px;
}

.pill {
  font-size: 11px;
  font-weight: bold;
  padding: 4px 9px;
  border-radius: 20px;
  white-space: nowrap;
}

.pill.ok { background: #e3f4e0; color: #3f7a34; }
.pill.over { background: #f8e5e8; color: #b54e60; }
.pill.progress { background: #eee8f7; color: #66528e; }

.history-numbers {
  color: #6b6580;
  font-size: 13px;
  line-height: 1.6;
}

.history-actions {
  display: flex;
  gap: 8px;
  margin-top: 10px;
}

.small-btn {
  flex: 1;
  padding: 9px;
  font-size: 13px;
  background: #eee8f7;
  color: #66528e;
}

.small-btn.danger {
  background: #f8e5e8;
  color: #b54e60;
}

.backup-row {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.backup-row .small-btn {
  text-align: center;
  margin: 0;
  display: block;
  cursor: pointer;
  border-radius: 9px;
  font-weight: bold;
}

/* CELEBRATION STICKER */
#confetti {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 999;
}

.sticker-pop {
  position: fixed;
  left: 50%;
  top: 45%;
  z-index: 1000;
  pointer-events: none;
  text-align: center;
  opacity: 0;
  transform: translate(-50%, -50%) scale(0) rotate(-20deg);
  transition: transform .45s cubic-bezier(.2, 1.6, .4, 1), opacity .3s;
}

.sticker-pop.show {
  opacity: 1;
  transform: translate(-50%, -50%) scale(1) rotate(-5deg);
}

.sticker-pop img {
  max-width: 200px;
  max-height: 200px;
  object-fit: contain;
  filter: drop-shadow(0 8px 18px rgba(0, 0, 0, .3));
}

.default-sticker {
  font-size: 110px;
  line-height: 1;
}

.sticker-pop.over.show {
  animation: shake .5s .45s;
}

.sticker-pop.over .msg {
  color: #b54e60;
}

@keyframes shake {
  0%, 100% { transform: translate(-50%, -50%) rotate(-5deg); }
  20% { transform: translate(-56%, -50%) rotate(-9deg); }
  40% { transform: translate(-44%, -50%) rotate(-1deg); }
  60% { transform: translate(-54%, -50%) rotate(-8deg); }
  80% { transform: translate(-46%, -50%) rotate(-2deg); }
}

.sticker-pop .msg {
  display: inline-block;
  background: white;
  color: #66528e;
  padding: 9px 16px;
  border-radius: 20px;
  margin-top: 10px;
  font-weight: bold;
  font-size: 15px;
  max-width: 85vw;
  box-shadow: 0 4px 14px #00000026;
}

@media(max-width: 480px) {
  body { padding: 11px; }
  .card { padding: 15px; }
  header h1 { font-size: 21px; }

  .expense-item {
    grid-template-columns: 1fr 90px 32px;
    gap: 5px;
  }

  .delete-btn { width: 32px; }
}
</style>
</head>

<body>
<canvas id="confetti"></canvas>
<div class="sticker-pop" id="stickerPop">
  <div id="stickerPopArt"></div>
  <div class="msg" id="stickerMsg"></div>
</div>

<div class="container">

<header>
  <h1>💰 Monthly Budget Calculator</h1>
  <p>Plan your expenses. Manage your money wisely.</p>
</header>

<!-- MONTH PICKER -->
<div class="card income">
  <div class="month-card">
    <div>
      <label for="month">📅 Budget Month</label>
      <input type="month" id="month">
    </div>
  </div>
  <p class="saved-note" id="saveNote">✓ Saved automatically on this device</p>
</div>

<!-- MONTHLY INCOME -->
<div class="card income">
  <h2>💵 Monthly Income</h2>
  <label>Total Allowance / Income (RM)</label>
  <input type="number" id="income"
    placeholder="Enter your monthly income"
    min="0" step="0.01">
</div>

<!-- FIXED MAIN CATEGORIES -->
<div id="categories"></div>

<!-- FINANCIAL SUMMARY -->
<div class="card summary">
  <h2>📊 Financial Summary</h2>

  <div class="summary-row">
    <span>Total Income</span>
    <strong id="totalIncome">RM0.00</strong>
  </div>

  <div class="summary-row">
    <span>Total Expenses & Savings</span>
    <strong id="totalExpenses">RM0.00</strong>
  </div>

  <div class="summary-row">
    <span>Total Percentage Used</span>
    <strong id="totalPercent">0%</strong>
  </div>

  <div class="summary-row">
    <span>Remaining Percentage</span>
    <strong id="remainingPercent">0%</strong>
  </div>

  <div class="balance">
    <h3>💜 Remaining Balance</h3>
    <div class="big" id="balance">RM0.00</div>
    <p id="balanceStatus">Enter your income to begin.</p>
  </div>
</div>

<!-- BUDGET ANALYSIS -->
<div class="card">
  <h2>📋 Budget Analysis</h2>
  <div id="analysis">
    Enter your financial information to see your analysis.
  </div>
  <p class="note">
    Actual percentages are calculated based on your total
    monthly income. Savings are counted as allocated money.
  </p>
</div>

<!-- PREVIOUS MONTHS -->
<div class="card">
  <h2>📚 Saved Months</h2>
  <div id="history"></div>

  <p class="note">
    Months are saved in this browser on this device. Use a
    backup to move them to another phone or browser.
  </p>

  <div class="backup-row">
    <button class="small-btn" onclick="exportBackup()">
      ⬇️ Download Backup
    </button>
    <label class="small-btn" for="backupInput">
      ⬆️ Restore Backup
    </label>
    <input type="file" id="backupInput"
      accept="application/json,.json" hidden>
  </div>
</div>

<button class="reset-btn" onclick="resetCalculator()">
  ↻ Reset Calculator
</button>

<p class="note" style="text-align:center">
  Personal Monthly Financial Management Calculator
</p>

</div>

<script>

// FIXED MAIN CATEGORIES
// Names and percentages cannot be changed or deleted.

const categories = [
  {
    id: "housing",
    name: "🏠 Rent / Housing Installment",
    target: 30
  },
  {
    id: "food",
    name: "🛒 Groceries / Food",
    target: 35
  },
  {
    id: "transport",
    name: "🚗 Transportation",
    target: 5
  },
  {
    id: "loan",
    name: "💳 Loans / Debt Repayment",
    target: 15
  },
  {
    id: "savings",
    name: "🐷 Savings",
    target: 15
  }
];

// One rule for "over budget", used everywhere.
// Compared in sen so RM350.00 of a RM350.00 limit is NOT over.
// Saving more than the savings target is never "over budget".
function isOverBudget(cat, subtotal, income) {
  if (cat.id === "savings") return false;
  return Math.round(subtotal * 100) > Math.round(income * cat.target);
}

function formatRM(value) {
  return "RM" + value.toLocaleString("en-MY", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  });
}

// CREATE ALL FIXED CATEGORIES

const categoryArea = document.getElementById("categories");

categories.forEach(cat => {

  const card = document.createElement("div");
  card.className = "card category";
  card.id = "card-" + cat.id;

  card.innerHTML = `
    <div class="category-heading">
      <h2>${cat.name}</h2>
      <span class="target">${cat.target}% Budget</span>
    </div>

    <div id="${cat.id}-items">
      <p class="empty-message">
        No expenses added yet.
      </p>
    </div>

    <button class="add-btn"
      onclick="addExpense('${cat.id}')">
      + Add Another Expense
    </button>

    <div class="result">
      <div>Category Total:
        <strong id="${cat.id}-total">RM0.00</strong>
      </div>

      <div>Budget Allocation:
        <strong id="${cat.id}-target">RM0.00</strong>
      </div>

      <div>Actual Percentage Used:
        <strong id="${cat.id}-percent">0%</strong>
      </div>

      <div class="bar-bg">
        <div class="bar" id="${cat.id}-bar"></div>
      </div>

      <div class="status" id="${cat.id}-status">
        Enter your income to begin.
      </div>
    </div>
  `;

  categoryArea.appendChild(card);

});

// ADD CUSTOM EXPENSE UNDER A FIXED CATEGORY

function addExpense(categoryId, title = "", amount = "", fromLoad = false) {

  const list = document.getElementById(
    categoryId + "-items"
  );

  // Remove empty message
  const emptyMessage = list.querySelector(".empty-message");
  if (emptyMessage) emptyMessage.remove();

  const row = document.createElement("div");
  row.className = "expense-item";

  row.innerHTML = `
    <div>
      <label>Expense Title</label>
      <input type="text"
        class="expense-title"
        placeholder="e.g. Spotify, Gym, Netflix">
    </div>

    <div>
      <label>Amount (RM)</label>
      <input type="number"
        class="expense-amount"
        placeholder="0.00"
        min="0"
        step="0.01">
    </div>

    <button class="delete-btn"
      onclick="deleteExpense(this)"
      title="Delete expense">
      ×
    </button>
  `;

  list.appendChild(row);

  row.querySelector(".expense-amount")
    .addEventListener("input", amountChanged);

  row.querySelector(".expense-title")
    .addEventListener("input", calculate);

  row.querySelector(".expense-title").value = title;
  row.querySelector(".expense-amount").value = amount;

  if (!fromLoad) {
    row.querySelector(".expense-amount").focus();
    calculate();
  }
}

// DELETE INDIVIDUAL EXPENSE

function deleteExpense(button) {

  const list = button.closest(".expense-item").parentElement;
  button.closest(".expense-item").remove();

  if (!list.querySelector(".expense-item")) {
    list.innerHTML = `
      <p class="empty-message">
        No expenses added yet.
      </p>
    `;
  }

  calculate();
}

// CALCULATE ALL CATEGORIES

function calculate() {

  const income = Math.max(
    0,
    Number(document.getElementById("income").value) || 0
  );

  let total = 0;
  let analysis = [];

  categories.forEach(cat => {

    const rows = document.querySelectorAll(
      "#" + cat.id + "-items .expense-item"
    );

    let subtotal = 0;

    rows.forEach(row => {

      const amount = Math.max(
        0,
        Number(row.querySelector(".expense-amount").value) || 0
      );

      subtotal += amount;

    });

    total += subtotal;

    const targetAmount = income * cat.target / 100;

    const actualPercent = income > 0
      ? subtotal / income * 100
      : 0;

    const difference = subtotal - targetAmount;

    document.getElementById(cat.id + "-total").textContent =
      formatRM(subtotal);

    document.getElementById(cat.id + "-target").textContent =
      formatRM(targetAmount);

    document.getElementById(cat.id + "-percent").textContent =
      actualPercent.toFixed(2) + "%";

    document.getElementById(cat.id + "-bar").style.width =
      Math.min(actualPercent / cat.target * 100, 100) + "%";

    let status;
    const subtotalSen = Math.round(subtotal * 100);
    const targetSen = Math.round(income * cat.target);
    const over = income > 0 && isOverBudget(cat, subtotal, income);

    if (income === 0) {
      status = "Enter your income first.";
    } else if (over) {
      status = "⚠️ Over budget by " + formatRM(difference);
    } else if (subtotalSen > targetSen) {
      status = "🎉 Saved " + formatRM(difference) +
        " more than your target!";
    } else if (subtotalSen < targetSen) {
      status = "✓ Remaining allocation: " +
        formatRM(Math.abs(difference));
    } else {
      status = "✓ Exactly within budget.";
    }

    document.getElementById(cat.id + "-status").textContent =
      status;

    analysis.push({
      name: cat.name,
      over: over,
      actual: actualPercent,
      target: cat.target,
      subtotal: subtotal
    });

  });

  // OVERALL CALCULATIONS

  const balance = income - total;

  const usedPercent = income > 0
    ? total / income * 100
    : 0;

  const remainingPercent = income > 0
    ? balance / income * 100
    : 0;

  document.getElementById("totalIncome").textContent =
    formatRM(income);

  document.getElementById("totalExpenses").textContent =
    formatRM(total);

  document.getElementById("totalPercent").textContent =
    usedPercent.toFixed(2) + "%";

  document.getElementById("remainingPercent").textContent =
    remainingPercent.toFixed(2) + "%";

  document.getElementById("balance").textContent =
    formatRM(balance);

  // REMAINING BALANCE STATUS

  const balanceStatus =
    document.getElementById("balanceStatus");

  if (income === 0) {
    balanceStatus.textContent =
      "Enter your monthly income.";
  } else if (balance < 0) {
    balanceStatus.textContent =
      "⚠️ You exceeded your income by " +
      formatRM(Math.abs(balance));
  } else if (balance === 0) {
    balanceStatus.textContent =
      "All your income has been allocated.";
  } else {
    balanceStatus.textContent =
      "✓ You still have money remaining!";
  }

  // CELEBRATION CHECK

  const overNames = analysis
    .filter(item => item.over)
    .map(item => item.name);

  // "within", "over", or "none" (nothing to judge yet)
  let budgetState = "none";
  let overReason = "";

  if (income > 0 && total > 0) {
    if (balance < 0) {
      budgetState = "over";
      overReason = "⚠️ Over your income by " + formatRM(Math.abs(balance));
    } else if (overNames.length > 0) {
      budgetState = "over";
      overReason = "⚠️ Over budget: " + overNames.join(", ");
    } else {
      budgetState = "within";
    }
  }

  scheduleCelebration(budgetState, overReason);

  saveCurrentMonth();

  // BUDGET ANALYSIS

  const analysisElement =
    document.getElementById("analysis");

  if (income === 0) {
    analysisElement.textContent =
      "Enter your income to view your analysis.";
    return;
  }

  const highest = [...analysis].sort(
    (a, b) => b.actual - a.actual
  )[0];

  const exceeded = analysis.filter(item => item.over);
  const spendingCount =
    categories.filter(cat => cat.id !== "savings").length;

  analysisElement.innerHTML = `
    <div class="analysis-item">
      📌 Total income used:
      <strong>${usedPercent.toFixed(2)}%</strong>
    </div>

    <div class="analysis-item">
      📌 Highest spending category:
      <strong>${highest.name}</strong><br>
      ${formatRM(highest.subtotal)}
      (${highest.actual.toFixed(2)}%)
    </div>

    <div class="analysis-item">
      📌 Categories exceeding their budget:
      <strong>${exceeded.length} out of ${spendingCount}</strong>
    </div>

    <div class="analysis-item">
      📌 ${
        balance >= 0
        ? "Remaining money: " + formatRM(balance)
        : "Budget deficit: " + formatRM(Math.abs(balance))
      }
    </div>
  `;

}

// CELEBRATION: CONFETTI + STICKER

let wantSticker = false;
let celebrationTimer = null;
let confettiFrame = null;
let stickerTimer = null;
let skipCelebration = false;

// Stickers live in the same GitHub folder as this page:
//   sticker       → within budget (with confetti)
//   sticker-over  → over budget
// Each can be .png, .jpg or .jpeg.
// If a file isn't there, an emoji is used instead.
const STICKERS = {
  within: {
    name: "sticker",
    file: null,
    emoji: "🥳",
    message: "🎉 You're within budget!",
  },
  over: {
    name: "sticker-over",
    file: null,
    emoji: "😱",
    message: "⚠️ Oops, you're over budget!"
  }
};

const STICKER_TYPES = ["png", "jpg", "jpeg", "PNG", "JPG", "JPEG"];

Object.values(STICKERS).forEach(sticker => {
  // Try each file type until one loads
  const tryNext = index => {
    if (index >= STICKER_TYPES.length) return;
    const path = sticker.name + "." + STICKER_TYPES[index];
    const test = new Image();
    test.onload = () => { sticker.file = path; };
    test.onerror = () => tryNext(index + 1);
    test.src = path;
  };
  tryNext(0);
});

// Called when an amount or the income is typed in
function amountChanged() {
  wantSticker = true;
  calculate();
}

// After you stop typing an amount, show the right sticker:
// within budget → confetti + sticker, over → over sticker.
// Editing a title or opening a saved month shows nothing.
function scheduleCelebration(state, overReason) {
  if (skipCelebration) {
    skipCelebration = false;
    wantSticker = false;
    clearTimeout(celebrationTimer);
    return;
  }

  if (!wantSticker) return;
  wantSticker = false;

  clearTimeout(celebrationTimer);
  celebrationTimer = setTimeout(() => {
    if (state === "within") celebrate();
    if (state === "over") showSticker("over", overReason);
  }, 900);
}

function celebrate() {
  launchConfetti();
  showSticker("within");
}

function showSticker(type, customMessage) {
  const pop = document.getElementById("stickerPop");
  const art = document.getElementById("stickerPopArt");
  const sticker = STICKERS[type];

  art.innerHTML = sticker.file
    ? `<img src="${sticker.file}" alt="My sticker">`
    : `<div class="default-sticker">${sticker.emoji}</div>`;

  document.getElementById("stickerMsg").textContent =
    customMessage || sticker.message;

  clearTimeout(stickerTimer);
  pop.classList.remove("show", "over");
  void pop.offsetWidth; // restart the pop animation
  if (type === "over") pop.classList.add("over");
  pop.classList.add("show");

  stickerTimer = setTimeout(
    () => pop.classList.remove("show"),
    2800
  );
}

function launchConfetti() {
  if (window.matchMedia &&
      matchMedia("(prefers-reduced-motion: reduce)").matches) {
    return;
  }

  const canvas = document.getElementById("confetti");
  const ctx = canvas.getContext("2d");
  const dpr = window.devicePixelRatio || 1;
  const w = window.innerWidth;
  const h = window.innerHeight;

  canvas.width = w * dpr;
  canvas.height = h * dpr;
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

  const colors = [
    "#66528e", "#a18acb", "#f7c948",
    "#ff8fab", "#5fd3b5", "#ffffff"
  ];

  const pieces = Array.from({ length: 170 }, () => ({
    x: w / 2 + (Math.random() - 0.5) * 80,
    y: h * 0.4,
    vx: (Math.random() - 0.5) * 16,
    vy: -6 - Math.random() * 14,
    size: 6 + Math.random() * 6,
    rot: Math.random() * Math.PI,
    spin: (Math.random() - 0.5) * 0.3,
    color: colors[Math.floor(Math.random() * colors.length)]
  }));

  cancelAnimationFrame(confettiFrame);
  const start = performance.now();

  function frame(now) {
    const t = now - start;
    ctx.clearRect(0, 0, w, h);
    ctx.globalAlpha = Math.max(0, 1 - Math.max(0, t - 2500) / 1000);

    pieces.forEach(p => {
      p.vy += 0.35;
      p.vx *= 0.99;
      p.vy *= 0.99;
      p.x += p.vx;
      p.y += p.vy;
      p.rot += p.spin;

      ctx.save();
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rot);
      ctx.fillStyle = p.color;
      ctx.fillRect(-p.size / 2, -p.size * 0.7, p.size, p.size * 1.4);
      ctx.restore();
    });

    if (t < 3500) {
      confettiFrame = requestAnimationFrame(frame);
    } else {
      ctx.clearRect(0, 0, w, h);
    }
  }

  confettiFrame = requestAnimationFrame(frame);
}

// INCOME LISTENER

document.getElementById("income")
  .addEventListener("input", amountChanged);

// RESET EVERYTHING

function resetCalculator() {

  if (!confirm("Clear this month's income and expenses?")) {
    return;
  }

  document.getElementById("income").value = "";

  categories.forEach(cat => {
    document.getElementById(cat.id + "-items").innerHTML = `
      <p class="empty-message">
        No expenses added yet.
      </p>
    `;
  });

  calculate();
}

// SAVED MONTHS

const MONTHS_KEY = "budgetCalculatorMonths";
const MONTH_FORMAT = /^\d{4}-\d{2}$/;
const monthInput = document.getElementById("month");
let isLoading = false;

const EMPTY_LIST = `
  <p class="empty-message">
    No expenses added yet.
  </p>
`;

function readMonths() {
  try {
    return JSON.parse(localStorage.getItem(MONTHS_KEY)) || {};
  } catch (e) {
    return {};
  }
}

function writeMonths(months) {
  try {
    localStorage.setItem(MONTHS_KEY, JSON.stringify(months));
    return true;
  } catch (e) {
    return false;
  }
}

function thisMonthKey() {
  const d = new Date();
  return d.getFullYear() + "-" +
    String(d.getMonth() + 1).padStart(2, "0");
}

function monthLabel(key) {
  const [y, m] = key.split("-").map(Number);
  return new Date(y, m - 1, 1).toLocaleDateString("en-MY", {
    month: "long",
    year: "numeric"
  });
}

function collectData() {
  const data = {
    income: document.getElementById("income").value,
    items: {}
  };

  categories.forEach(cat => {
    data.items[cat.id] = [
      ...document.querySelectorAll("#" + cat.id + "-items .expense-item")
    ].map(row => ({
      title: row.querySelector(".expense-title").value,
      amount: row.querySelector(".expense-amount").value
    }));
  });

  return data;
}

function hasContent(data) {
  return data.income !== "" ||
    Object.values(data.items).some(list => list.length > 0);
}

function saveCurrentMonth() {
  if (isLoading) return;

  const key = monthInput.value;
  if (!MONTH_FORMAT.test(key)) return;

  const months = readMonths();
  const data = collectData();

  if (hasContent(data)) months[key] = data;
  else delete months[key];

  const note = document.getElementById("saveNote");

  if (!writeMonths(months)) {
    note.textContent = "⚠️ Couldn't save. Your browser may be blocking storage.";
  } else if (hasContent(data)) {
    note.textContent = "✓ " + monthLabel(key) + " saved automatically on this device";
  } else {
    note.textContent = "Nothing entered for " + monthLabel(key) + " yet.";
  }

  renderHistory();
}

function loadMonth(key) {
  isLoading = true;

  const data = readMonths()[key] || { income: "", items: {} };

  document.getElementById("income").value = data.income || "";

  categories.forEach(cat => {
    const list = document.getElementById(cat.id + "-items");
    list.innerHTML = EMPTY_LIST;

    ((data.items && data.items[cat.id]) || []).forEach(item =>
      addExpense(cat.id, item.title || "", item.amount || "", true)
    );
  });

  isLoading = false;
  skipCelebration = true;
  calculate();
}

function summarizeMonth(data) {
  const income = Math.max(0, Number(data.income) || 0);
  let total = 0;
  let overCount = 0;

  categories.forEach(cat => {
    const subtotal = ((data.items && data.items[cat.id]) || [])
      .reduce((sum, item) => sum + Math.max(0, Number(item.amount) || 0), 0);

    total += subtotal;

    if (income > 0 && isOverBudget(cat, subtotal, income)) {
      overCount++;
    }
  });

  return { income, total, balance: income - total, overCount };
}

function renderHistory() {
  const months = readMonths();
  const keys = Object.keys(months)
    .filter(key => MONTH_FORMAT.test(key))
    .sort()
    .reverse();

  const box = document.getElementById("history");

  if (keys.length === 0) {
    box.innerHTML = `<p class="empty-message">No saved months yet.</p>`;
    return;
  }

  box.innerHTML = keys.map(key => {
    const s = summarizeMonth(months[key]);
    let pill;

    if (s.income === 0) {
      pill = `<span class="pill progress">No income yet</span>`;
    } else if (s.balance < 0 || s.overCount > 0) {
      const what = s.overCount > 0
        ? s.overCount + " over budget"
        : "Over income";
      pill = `<span class="pill over">⚠️ ${what}</span>`;
    } else if (s.total > 0) {
      pill = `<span class="pill ok">✓ Within budget</span>`;
    } else {
      pill = `<span class="pill progress">No expenses yet</span>`;
    }

    const isCurrent = key === monthInput.value;

    return `
      <div class="history-item ${isCurrent ? "current" : ""}">
        <div class="history-top">
          <strong>${monthLabel(key)}${isCurrent ? " (open)" : ""}</strong>
          ${pill}
        </div>
        <div class="history-numbers">
          Income: ${formatRM(s.income)}<br>
          Spent & saved: ${formatRM(s.total)}<br>
          ${s.balance >= 0 ? "Left over" : "Deficit"}: ${formatRM(Math.abs(s.balance))}
        </div>
        <div class="history-actions">
          <button class="small-btn" onclick="editMonth('${key}')">✏️ Open & Edit</button>
          <button class="small-btn danger" onclick="deleteMonth('${key}')">🗑 Delete</button>
        </div>
      </div>
    `;
  }).join("");
}

function editMonth(key) {
  monthInput.value = key;
  loadMonth(key);
  window.scrollTo({ top: 0, behavior: "smooth" });
}

function deleteMonth(key) {
  if (!confirm("Delete " + monthLabel(key) + "? This can't be undone.")) {
    return;
  }

  const months = readMonths();
  delete months[key];
  writeMonths(months);

  if (key === monthInput.value) loadMonth(key);
  else renderHistory();
}

monthInput.addEventListener("change", () => {
  if (MONTH_FORMAT.test(monthInput.value)) {
    loadMonth(monthInput.value);
  }
});

// BACKUP: DOWNLOAD & RESTORE

function exportBackup() {
  const blob = new Blob(
    [JSON.stringify({ app: "budget-calculator", version: 1, months: readMonths() }, null, 2)],
    { type: "application/json" }
  );

  const link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = "budget-backup-" + thisMonthKey() + ".json";
  document.body.appendChild(link);
  link.click();
  link.remove();
  setTimeout(() => URL.revokeObjectURL(link.href), 1000);
}

document.getElementById("backupInput")
  .addEventListener("change", event => {

    const file = event.target.files[0];
    event.target.value = "";
    if (!file) return;

    const reader = new FileReader();

    reader.onload = () => {
      const note = document.getElementById("saveNote");

      try {
        const parsed = JSON.parse(reader.result);
        const incoming = parsed.months || parsed;
        const valid = {};

        Object.keys(incoming).forEach(key => {
          if (MONTH_FORMAT.test(key) && incoming[key] &&
              typeof incoming[key] === "object") {
            valid[key] = incoming[key];
          }
        });

        const count = Object.keys(valid).length;

        if (count === 0) {
          note.textContent = "⚠️ That file has no saved months in it.";
          return;
        }

        if (!confirm("Restore " + count + " month(s) from this backup? " +
                     "Months with the same name will be replaced.")) {
          return;
        }

        writeMonths({ ...readMonths(), ...valid });
        loadMonth(monthInput.value);
        note.textContent = "✓ Restored " + count + " month(s) from backup";
      } catch (e) {
        note.textContent = "⚠️ That doesn't look like a budget backup file.";
      }
    };

    reader.readAsText(file);
  });

// START: OPEN THIS MONTH

monthInput.value = thisMonthKey();
loadMonth(monthInput.value);

</script>
</body>
</html>
