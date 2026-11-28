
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
<div class="container">

<header>
  <h1>💰 Monthly Budget Calculator</h1>
  <p>Plan your expenses. Manage your money wisely.</p>
</header>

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

function addExpense(categoryId) {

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
    .addEventListener("input", calculate);

  row.querySelector(".expense-title")
    .addEventListener("input", calculate);

  row.querySelector(".expense-amount").focus();

  calculate();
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

    if (income === 0) {
      status = "Enter your income first.";
    } else if (subtotal > targetAmount) {
      status = "⚠️ Over budget by " + formatRM(difference);
    } else if (subtotal < targetAmount) {
      status = "✓ Remaining allocation: " +
        formatRM(Math.abs(difference));
    } else {
      status = "✓ Exactly within budget.";
    }

    document.getElementById(cat.id + "-status").textContent =
      status;

    analysis.push({
      name: cat.name,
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

  const exceeded = analysis.filter(
    item => item.actual > item.target
  );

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
      <strong>${exceeded.length} out of ${categories.length}</strong>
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

// INCOME LISTENER

document.getElementById("income")
  .addEventListener("input", calculate);

// RESET EVERYTHING

function resetCalculator() {

  if (!confirm("Are you sure you want to clear all income and expenses?")) {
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

// INITIAL CALCULATION

calculate();

</script>
</body>
</html>
