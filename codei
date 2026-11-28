
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Monthly Budget Tracker</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  padding: 18px;
  font-family: Arial, sans-serif;
  background: #f3f0fa;
  color: #343047;
}

.container { max-width: 750px; margin: auto; }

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

input, select {
  width: 100%;
  padding: 11px;
  border: 1px solid #d9d2e6;
  border-radius: 9px;
  font-size: 15px;
  outline: none;
  background: white;
  color: #343047;
}

input:focus, select:focus { border-color: #8066b0; }

.income {
  border: 2px solid #a18acb;
  background: #faf8ff;
}

.category { border-left: 5px solid #8066a8; }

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
}

.empty-message {
  font-size: 13px;
  color: #999;
  font-style: italic;
  margin: 12px 0;
}

button {
  border: none;
  border-radius: 9px;
  cursor: pointer;
  font-weight: bold;
}

.add-btn {
  width: 100%;
  background: #eee8f7;
  color: #66528e;
  padding: 11px;
  font-size: 13px;
  margin-top: 5px;
}

.add-btn:hover { background: #ddd3ee; }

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

.save-btn {
  width: 100%;
  padding: 15px;
  background: #66528e;
  color: white;
  font-size: 16px;
  margin-top: 5px;
}

.save-btn:hover { background: #51406f; }

.secondary-btn {
  width: 100%;
  padding: 12px;
  background: #eee8f7;
  color: #66528e;
  font-size: 14px;
  margin-top: 10px;
}

.secondary-btn:hover { background: #ddd3ee; }

.danger-btn {
  width: 100%;
  padding: 12px;
  background: #f8e5e8;
  color: #b54e60;
  font-size: 14px;
  margin-top: 10px;
}

.note {
  font-size: 12px;
  color: #777;
  line-height: 1.6;
}

.status-message {
  padding: 12px;
  background: #f3eff9;
  border-radius: 9px;
  color: #66528e;
  font-size: 13px;
  margin-top: 12px;
  line-height: 1.5;
}

.history-item {
  background: #f8f6fb;
  padding: 13px;
  border-radius: 10px;
  margin-top: 10px;
}

.history-top {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  align-items: center;
}

.history-top strong { font-size: 14px; }

.history-info {
  font-size: 13px;
  color: #777;
  margin-top: 7px;
  line-height: 1.7;
}

.history-actions {
  display: flex;
  gap: 7px;
  margin-top: 10px;
}

.history-actions button {
  flex: 1;
  padding: 10px;
  font-size: 12px;
  background: #eee8f7;
  color: #66528e;
}

.history-actions .remove-history {
  background: #f8e5e8;
  color: #b54e60;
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

  .history-top {
    align-items: flex-start;
  }
}
</style>
</head>

<body>
<div class="container">

<header>
  <h1>💰 Monthly Budget Tracker</h1>
  <p>Plan, track and manage your money wisely.</p>
</header>

<!-- MONTH SELECTION -->

<div class="card">
  <h2>📅 Budget Period</h2>

  <label>Select Month</label>
  <input type="month" id="month">

  <p class="note">
    Select a month to create a new budget or open a saved monthly record.
  </p>

  <div id="monthStatus" class="status-message">
    New budget. Enter your monthly information.
  </div>
</div>

<!-- INCOME -->

<div class="card income">
  <h2>💵 Monthly Income</h2>
  <label>Total Allowance / Income (RM)</label>
  <input type="number" id="income"
    placeholder="Enter your monthly income"
    min="0" step="0.01">
</div>

<!-- FIXED CATEGORIES -->

<div id="categories"></div>

<!-- SUMMARY -->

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

<!-- ANALYSIS -->

<div class="card">
  <h2>📋 Budget Analysis</h2>
  <div id="analysis">
    Enter your financial information to see your analysis.
  </div>
  <p class="note">
    Actual percentages are calculated based on your monthly income.
    Savings are counted as allocated money.
  </p>
</div>

<!-- SAVE BUTTON -->

<div class="card">
  <h2>💾 Save Your Monthly Budget</h2>

  <p class="note">
    Save your current budget to access it again in the future.
    Saving an existing month will update its previous record.
  </p>

  <button class="save-btn" onclick="saveBudget()">
    💾 Save This Month
  </button>

  <button class="secondary-btn" onclick="exportBackup()">
    Download Backup (JSON)
  </button>

  <button class="secondary-btn" onclick="document.getElementById('importFile').click()">
    Import Backup
  </button>

  <input type="file" id="importFile"
    accept=".json,application/json"
    style="display:none">

  <div id="saveMessage" class="status-message">
    Your changes are not saved until you press Save.
  </div>
</div>

<!-- PREVIOUS MONTHS -->

<div class="card">
  <h2>📚 Previous Monthly Records</h2>

  <p class="note">
    View, edit or delete your previously saved budgets.
  </p>

  <div id="historyList">
    <p class="empty-message">No saved records yet.</p>
  </div>
</div>

<button class="danger-btn" onclick="resetCurrentMonth()">
  ↻ Clear Current Month
</button>

<p class="note" style="text-align:center">
  Personal Monthly Financial Management Tracker
</p>

</div>

<script>

// FIXED CATEGORIES

const categories = [
  { id: "housing", name: "🏠 Rent / Housing Installment", target: 30 },
  { id: "food", name: "🛒 Groceries / Food", target: 25 },
  { id: "utilities", name: "💡 Utilities (Bills)", target: 10 },
  { id: "transport", name: "🚗 Transportation", target: 5 },
  { id: "protection", name: "🛡️ Insurance / Protection", target: 5 },
  { id: "loan", name: "💳 Loans / Debt Repayment", target: 15 },
  { id: "savings", name: "🐷 Savings", target: 10 }
];

const STORAGE_KEY = "monthlyBudgetTracker_v1";

let records = {};
let currentMonth = "";
let dirty = false;

function formatRM(value) {
  return "RM" + value.toLocaleString("en-MY", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  });
}

function todayMonth() {
  const now = new Date();
  return now.getFullYear() + "-" +
    String(now.getMonth() + 1).padStart(2, "0");
}

function escapeHTML(text) {
  return String(text).replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  })[char]);
}

// STORAGE

function loadStorage() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    records = saved ? JSON.parse(saved) : {};

    if (!records || typeof records !== "object" ||
        Array.isArray(records)) records = {};

  } catch (error) {
    records = {};
    alert("Saved data could not be read. Please check your browser storage.");
  }
}

function persistStorage() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(records));
    return true;
  } catch (error) {
    alert("Unable to save. Your browser storage may be full or unavailable. Download a backup.");
    return false;
  }
}

// CREATE CATEGORY CARDS

const categoryArea = document.getElementById("categories");

categories.forEach(cat => {

  const card = document.createElement("div");
  card.className = "card category";

  card.innerHTML = `
    <div class="category-heading">
      <h2>${cat.name}</h2>
      <span class="target">${cat.target}% Budget</span>
    </div>

    <div id="${cat.id}-items">
      <p class="empty-message">No expenses added yet.</p>
    </div>

    <button class="add-btn" onclick="addExpense('${cat.id}')">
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
        Enter your income first.
      </div>
    </div>
  `;

  categoryArea.appendChild(card);
});

// ADD EXPENSE

function addExpense(categoryId, title = "", amount = "") {

  const list = document.getElementById(categoryId + "-items");

  const empty = list.querySelector(".empty-message");
  if (empty) empty.remove();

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
      onclick="deleteExpense(this)">×</button>
  `;

  const titleInput = row.querySelector(".expense-title");
  const amountInput = row.querySelector(".expense-amount");

  titleInput.value = title;
  amountInput.value = amount;

  titleInput.addEventListener("input", markChanged);
  amountInput.addEventListener("input", markChanged);

  list.appendChild(row);

  if (title === "" && amount === "") {
    titleInput.focus();
  }
}

// DELETE EXPENSE

function deleteExpense(button) {
  const row = button.closest(".expense-item");
  const list = row.parentElement;

  row.remove();

  if (!list.querySelector(".expense-item")) {
    list.innerHTML = `
      <p class="empty-message">No expenses added yet.</p>
    `;
  }

  markChanged();
}

// CHANGE TRACKING

function markChanged() {
  dirty = true;
  calculate();

  document.getElementById("saveMessage").textContent =
    "Unsaved changes. Remember to save your budget.";

  document.getElementById("monthStatus").textContent =
    "You are editing this month's budget.";
}

document.getElementById("income")
  .addEventListener("input", markChanged);

// COLLECT CURRENT DATA

function collectData() {

  const data = {
    income: Math.max(0,
      Number(document.getElementById("income").value) || 0
    ),
    categories: {}
  };

  categories.forEach(cat => {

    const rows = document.querySelectorAll(
      "#" + cat.id + "-items .expense-item"
    );

    data.categories[cat.id] = [];

    rows.forEach(row => {

      const title = row.querySelector(".expense-title").value.trim();
      const amount = Math.max(0,
        Number(row.querySelector(".expense-amount").value) || 0
      );

      data.categories[cat.id].push({
        title: title,
        amount: amount
      });

    });

  });

  return data;
}

// CALCULATIONS

function calculate() {

  const data = collectData();
  const income = data.income;

  let total = 0;
  let analysis = [];

  categories.forEach(cat => {

    const items = data.categories[cat.id] || [];

    const subtotal = items.reduce(
      (sum, item) => sum + item.amount, 0
    );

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

  const balanceStatus = document.getElementById("balanceStatus");

  if (income === 0) {
    balanceStatus.textContent = "Enter your monthly income.";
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

  const analysisElement = document.getElementById("analysis");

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
      <strong>${exceeded.length} out of 7</strong>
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

// SAVE CURRENT MONTH

function saveBudget() {

  const month = document.getElementById("month").value;

  if (!month) {
    alert("Please select a month first.");
    return;
  }

  const data = collectData();

  if (records[month] &&
      !confirm("A record already exists for this month. Do you want to update it?")) {
    return;
  }

  records[month] = {
    ...data,
    savedAt: new Date().toISOString()
  };

  if (!persistStorage()) return;

  currentMonth = month;
  dirty = false;

  document.getElementById("saveMessage").textContent =
    "✓ Successfully saved " + month + "!";

  document.getElementById("monthStatus").textContent =
    "Saved record. You can reopen and edit this month anytime.";

  renderHistory();
}

// LOAD A MONTH

function loadMonth(month) {

  if (!month) return;

  if (dirty && !confirm(
    "You have unsaved changes. Loading another month will discard them. Continue?"
  )) {
    document.getElementById("month").value = currentMonth;
    return;
  }

  currentMonth = month;

  const record = records[month];

  document.getElementById("income").value =
    record ? record.income : "";

  categories.forEach(cat => {

    const list = document.getElementById(cat.id + "-items");

    list.innerHTML = "";

    const items = record && record.categories
      ? record.categories[cat.id] || []
      : [];

    if (items.length === 0) {
      list.innerHTML = `
        <p class="empty-message">No expenses added yet.</p>
      `;
    } else {
      items.forEach(item => {
        addExpense(cat.id, item.title, item.amount);
      });
    }

  });

  dirty = false;
  calculate();

  document.getElementById("saveMessage").textContent =
    record ? "This record is loaded. Save again after editing."
           : "New month. Start adding your expenses.";

  document.getElementById("monthStatus").textContent =
    record ? "📚 Previous record loaded: " + month
           : "New budget for " + month + ".";
}

// MONTH SELECTOR

document.getElementById("month").addEventListener(
  "change", function() {
    loadMonth(this.value);
  }
);

// HISTORY DISPLAY

function renderHistory() {

  const historyList = document.getElementById("historyList");

  const months = Object.keys(records).sort().reverse();

  if (months.length === 0) {
    historyList.innerHTML =
      '<p class="empty-message">No saved records yet.</p>';
    return;
  }

  historyList.innerHTML = "";

  months.forEach(month => {

    const record = records[month];
    const total = Object.values(record.categories || {})
      .flat()
      .reduce((sum, item) =>
        sum + (Number(item.amount) || 0), 0);

    const balance = record.income - total;

    const date = new Date(month + "-01T12:00:00");
    const monthName = date.toLocaleDateString("en-MY", {
      month: "long",
      year: "numeric"
    });

    const item = document.createElement("div");
    item.className = "history-item";

    const top = document.createElement("div");
    top.className = "history-top";

    const name = document.createElement("strong");
    name.textContent = "📅 " + monthName;

    const amount = document.createElement("strong");
    amount.textContent = formatRM(balance);

    top.append(name, amount);

    const info = document.createElement("div");
    info.className = "history-info";
    info.textContent =
      "Income: " + formatRM(record.income) +
      " | Expenses & Savings: " + formatRM(total) +
      " | Remaining: " + formatRM(balance);

    const actions = document.createElement("div");
    actions.className = "history-actions";

    const edit = document.createElement("button");
    edit.textContent = "✏️ View / Edit";
    edit.onclick = () => {
      document.getElementById("month").value = month;
      loadMonth(month);
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    const remove = document.createElement("button");
    remove.textContent = "🗑 Delete";
    remove.className = "remove-history";

    remove.onclick = () => {
      if (!confirm("Delete the saved record for " + monthName + "?")) {
        return;
      }

      delete records[month];

      if (!persistStorage()) return;

      if (currentMonth === month) {
        currentMonth = "";
        document.getElementById("month").value = todayMonth();
        loadMonth(todayMonth());
      }

      renderHistory();
    };

    actions.append(edit, remove);

    item.append(top, info, actions);
    historyList.appendChild(item);

  });
}

// CLEAR CURRENT MONTH

function resetCurrentMonth() {

  if (!confirm("Clear all income and expenses for the current month?")) {
    return;
  }

  document.getElementById("income").value = "";

  categories.forEach(cat => {
    document.getElementById(cat.id + "-items").innerHTML =
      '<p class="empty-message">No expenses added yet.</p>';
  });

  markChanged();

  document.getElementById("saveMessage").textContent =
    "Current month cleared. Save to update its record.";
}

// EXPORT BACKUP

function exportBackup() {

  const blob = new Blob(
    [JSON.stringify(records, null, 2)],
    { type: "application/json" }
  );

  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");

  link.href = url;
  link.download = "monthly-budget-backup.json";
  link.click();

  URL.revokeObjectURL(url);
}

// IMPORT BACKUP

document.getElementById("importFile").addEventListener(
  "change", async function(event) {

    const file = event.target.files[0];
    if (!file) return;

    try {
      const text = await file.text();
      const imported = JSON.parse(text);

      if (!imported || typeof imported !== "object" ||
          Array.isArray(imported)) {
        throw new Error("Invalid backup");
      }

      for (const [month, record] of Object.entries(imported)) {
        if (!/^\d{4}-\d{2}$/.test(month) ||
            !record || typeof record !== "object" ||
            !record.categories ||
            typeof record.categories !== "object" ||
            !Number.isFinite(Number(record.income)) ||
            !categories.every(cat =>
              Array.isArray(record.categories[cat.id])
            )) {
          throw new Error("Invalid backup format");
        }

        for (const cat of categories) {
          for (const expense of record.categories[cat.id]) {
            if (!expense ||
                typeof expense.title !== "string" ||
                !Number.isFinite(Number(expense.amount)) ||
                Number(expense.amount) < 0) {
              throw new Error("Invalid expense data");
            }
          }
        }
      }

      if (!confirm(
        "Import " + Object.keys(imported).length +
        " monthly records? Existing months with matching dates will be replaced."
      )) {
        event.target.value = "";
        return;
      }

      records = { ...records, ...imported };

      if (!persistStorage()) return;

      renderHistory();

      document.getElementById("saveMessage").textContent =
        "✓ Backup imported successfully!";

      alert("Your monthly records have been imported.");

    } catch (error) {
      alert("Unable to import this backup. Please select a valid budget backup file.");
    }

    event.target.value = "";
  }
);

// INITIALISE

loadStorage();

const initialMonth = todayMonth();

document.getElementById("month").value = initialMonth;

loadMonth(initialMonth);

renderHistory();

</script>
</body>
</html>
