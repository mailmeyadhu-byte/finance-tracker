# finance-tracker<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Personal Finance & Expense Tracker</title>
<style>
  :root {
    --bg: #f8fafc;
    --surface: #ffffff;
    --text: #0f172a;
    --muted: #64748b;
    --border: #e2e8f0;
    --primary: #2563eb;
    --primary-hover: #1d4ed8;
    --green: #16a34a;
    --yellow: #eab308;
    --orange: #f97316;
    --red: #dc2626;
    --blue-light: #eff6ff;
  }
  * { box-sizing: border-box; font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
  body { margin: 0; background: var(--bg); color: var(--text); display: flex; flex-direction: column; min-height: 100vh; }
  
  /* Header & Controls */
  header { background: var(--surface); border-bottom: 1px solid var(--border); padding: 16px 24px; position: sticky; top: 0; z-index: 10; }
  .header-top { max-width: 1040px; margin: 0 auto; display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 12px; }
  h1 { margin: 0; font-size: 1.35rem; font-weight: 700; color: var(--text); }
  .controls { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
  select, input, button { padding: 8px 12px; border: 1px solid var(--border); border-radius: 6px; font-size: 0.9rem; background: var(--surface); color: var(--text); }
  button { background: var(--primary); color: #fff; border: none; font-weight: 600; cursor: pointer; transition: background 0.15s; }
  button:hover { background: var(--primary-hover); }
  button.secondary { background: #f1f5f9; color: var(--text); border: 1px solid var(--border); }
  button.secondary:hover { background: #e2e8f0; }
  button.danger { background: #fee2e2; color: var(--red); padding: 4px 8px; font-size: 0.8rem; }
  button.danger:hover { background: #fecaca; }

  /* Tabs */
  nav { max-width: 1040px; margin: 16px auto 0; display: flex; gap: 8px; overflow-x: auto; border-bottom: 1px solid var(--border); }
  .tab-btn { background: transparent; color: var(--muted); border: none; border-bottom: 2px solid transparent; border-radius: 0; padding: 10px 16px; font-weight: 600; cursor: pointer; white-space: nowrap; }
  .tab-btn:hover { color: var(--text); background: transparent; }
  .tab-btn.active { color: var(--primary); border-bottom-color: var(--primary); }

  /* Main Content */
  main { flex: 1; max-width: 1040px; width: 100%; margin: 20px auto; padding: 0 24px; }
  .tab-panel { display: none; }
  .tab-panel.active { display: block; }

  /* Cards & Grids */
  .kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 16px; margin-bottom: 20px; }
  .card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 20px; box-shadow: 0 1px 2px rgba(0,0,0,0.03); margin-bottom: 20px; }
  .kpi-title { font-size: 0.85rem; color: var(--muted); font-weight: 600; text-transform: uppercase; letter-spacing: 0.03em; }
  .kpi-value { font-size: 1.75rem; font-weight: 700; margin-top: 8px; }
  .insight-banner { background: var(--blue-light); border-left: 4px solid var(--primary); padding: 14px 18px; border-radius: 6px; font-size: 0.98rem; line-height: 1.5; }

  /* Transactions */
  .form-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-bottom: 12px; }
  .filter-bar { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 16px; }
  .filter-bar input { flex: 1; min-width: 200px; }
  .date-group { margin-bottom: 18px; }
  .date-header { font-size: 0.85rem; font-weight: 700; color: var(--muted); padding: 6px 0; border-bottom: 1px solid var(--border); margin-bottom: 8px; }
  .tx-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 12px; border-bottom: 1px solid #f1f5f9; gap: 12px; }
  .tx-row:hover { background: #f8fafc; }
  .tx-info { display: flex; flex-direction: column; gap: 3px; }
  .tx-desc { font-weight: 600; font-size: 0.95rem; }
  .tx-meta { font-size: 0.8rem; color: var(--muted); }
  .badge { display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 0.75rem; font-weight: 600; background: #f1f5f9; color: #334155; }
  .tx-right { display: flex; align-items: center; gap: 14px; }
  .amt-expense { color: var(--red); font-weight: 700; }
  .amt-income { color: var(--green); font-weight: 700; }
  .amt-transfer { color: var(--muted); font-weight: 600; }

  /* Budgets */
  .budget-item { margin-bottom: 18px; padding-bottom: 14px; border-bottom: 1px solid var(--border); }
  .budget-header { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 8px; }
  .progress-track { width: 100%; height: 12px; background: #e2e8f0; border-radius: 999px; overflow: hidden; }
  .progress-fill { height: 100%; transition: width 0.3s ease; }
  .status-pill { padding: 3px 10px; border-radius: 999px; font-size: 0.78rem; font-weight: 700; }

  /* Insights & Charts */
  .charts-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(380px, 1fr)); gap: 20px; }
  svg { width: 100%; height: auto; display: block; }
  .insight-list { margin: 0; padding-left: 20px; line-height: 1.7; }

  /* Ask AI */
  textarea { width: 100%; height: 220px; padding: 14px; border: 1px solid var(--border); border-radius: 8px; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.9rem; resize: vertical; background: #f8fafc; line-height: 1.5; }

  /* Footer */
  footer { text-align: center; padding: 18px; color: var(--muted); font-size: 0.85rem; border-top: 1px solid var(--border); background: var(--surface); margin-top: auto; }
</style>
</head>
<body>

<header>
  <div class="header-top">
    <h1>Personal Finance Dashboard</h1>
    <div class="controls">
      <label for="monthSelect" style="font-size:0.85rem;font-weight:600;color:var(--muted);">Month:</label>
      <select id="monthSelect"></select>
      <input type="file" id="csvFileInput" accept=".csv" style="display:none;">
      <button class="secondary" onclick="document.getElementById('csvFileInput').click()">Upload CSV</button>
      <button class="secondary" onclick="resetSampleData()">Reset Sample</button>
    </div>
  </div>
  <nav>
    <button class="tab-btn active" data-tab="home">HOME</button>
    <button class="tab-btn" data-tab="transactions">TRANSACTIONS</button>
    <button class="tab-btn" data-tab="budgets">BUDGETS</button>
    <button class="tab-btn" data-tab="insights">INSIGHTS</button>
    <button class="tab-btn" data-tab="askai">ASK AI</button>
  </nav>
</header>

<main>
  <!-- 3. HOME TAB -->
  <section id="tab-home" class="tab-panel active">
    <div class="kpi-grid" id="homeKpis"></div>
    <div class="card">
      <h2 style="margin-top:0;font-size:1.05rem;">Monthly Highlight</h2>
      <div class="insight-banner" id="homeInsight"></div>
    </div>
  </section>

  <!-- 4. TRANSACTIONS TAB -->
  <section id="tab-transactions" class="tab-panel">
    <div class="card">
      <h2 style="margin-top:0;font-size:1.05rem;">Add Transaction</h2>
      <form id="txForm">
        <div class="form-row">
          <input type="date" id="txDate" required>
          <input type="text" id="txDesc" placeholder="Description (e.g., Swiggy, Uber, Netflix)" required>
          <select id="txCategory">
            <option value="Food & Dining">Food & Dining</option>
            <option value="Transport">Transport</option>
            <option value="Groceries">Groceries</option>
            <option value="Subscriptions">Subscriptions</option>
            <option value="Shopping">Shopping</option>
            <option value="Utilities">Utilities</option>
            <option value="Rent">Rent</option>
            <option value="Salary">Salary</option>
            <option value="Transfer">Transfer</option>
            <option value="Other">Other</option>
          </select>
          <input type="number" id="txAmount" placeholder="Amount (₹)" min="1" step="any" required>
          <select id="txType">
            <option value="Expense">Expense</option>
            <option value="Income">Income</option>
            <option value="Transfer">Transfer</option>
          </select>
          <select id="txMethod">
            <option value="UPI">UPI</option>
            <option value="Credit Card">Credit Card</option>
            <option value="Debit Card">Debit Card</option>
            <option value="Bank Transfer">Bank Transfer</option>
            <option value="Cash">Cash</option>
          </select>
        </div>
        <button type="submit">+ Add Transaction</button>
      </form>
    </div>

    <div class="card">
      <div class="filter-bar">
        <input type="text" id="searchInput" placeholder="Search description or payment method...">
        <select id="categoryFilter">
          <option value="ALL">All Categories</option>
        </select>
      </div>
      <div id="txListContainer"></div>
    </div>
  </section>

  <!-- 5. BUDGETS TAB -->
  <section id="tab-budgets" class="tab-panel">
    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;">
        <h2 style="margin:0;font-size:1.05rem;">Monthly Category Budgets</h2>
        <span style="font-size:0.82rem;color:var(--muted);">Edit limits inline to customize</span>
      </div>
      <div id="budgetsContainer"></div>
    </div>
  </section>

  <!-- 6. INSIGHTS TAB -->
  <section id="tab-insights" class="tab-panel">
    <div class="charts-grid">
      <div class="card">
        <h2 style="margin-top:0;font-size:1.05rem;">Spending by Category (Selected Month)</h2>
        <div id="catBarChart"></div>
      </div>
      <div class="card">
        <h2 style="margin-top:0;font-size:1.05rem;">Income vs Spent by Month</h2>
        <div id="monthCompareChart"></div>
      </div>
    </div>
    <div class="card">
      <h2 style="margin-top:0;font-size:1.05rem;">Calculated Data Insights</h2>
      
