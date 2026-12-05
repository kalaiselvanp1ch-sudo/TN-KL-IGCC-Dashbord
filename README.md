
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Business Dashboard</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f3f5fa;color:#172033;font-family:Arial,sans-serif}
header{background:#172554;color:white;padding:25px 5%}
header h1{margin:0;font-size:27px}
header p{color:#cbd5e1;margin:8px 0 0}
main{max-width:1450px;margin:auto;padding:25px}
.toolbar{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:20px}
input,select{padding:12px;border:1px solid #dbe1eb;border-radius:8px;background:white;font-size:14px}
input{flex:1;min-width:200px}
.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin-bottom:22px}
.card,.panel{background:white;border-radius:12px;padding:20px;box-shadow:0 2px 12px #1725540c}
.card small{color:#64748b}
.card h2{font-size:27px;margin:12px 0 0}
.charts{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-bottom:22px}
.panel h3{margin:0 0 18px;font-size:17px}
.chart-wrap{height:290px;position:relative}
.table-wrap{overflow:auto;max-height:600px}
table{border-collapse:collapse;width:100%;font-size:13px;white-space:nowrap}
th,td{padding:12px;text-align:left;border-bottom:1px solid #e8edf4}
th{background:#f1f5f9;position:sticky;top:0;z-index:1}
tr:hover td{background:#f8fafc}
.status{margin:12px 0;color:#64748b;font-size:13px}
.error{color:#b91c1c}
@media(max-width:800px){
.cards{grid-template-columns:repeat(2,1fr)}
.charts{grid-template-columns:1fr}
main{padding:14px}
}
@media(max-width:420px){.cards{grid-template-columns:1fr 1fr}.card{padding:14px}.card h2{font-size:21px}}
</style>
</head>
<body>
<header>
<h1>Business Dashboard</h1>
<p>Live reports from Google Sheets</p>
</header>

<main>
<div class="toolbar">
<input id="search" placeholder="Search all records...">
<select id="dateFilter"><option value="">All dates</option></select>
<button id="refresh" style="padding:12px 20px;border:0;border-radius:8px;background:#2563eb;color:white;cursor:pointer">Refresh Data</button>
</div>

<div class="cards">
<div class="card"><small>Total Records</small><h2 id="records">--</h2></div>
<div class="card"><small>Numeric Total</small><h2 id="total">--</h2></div>
<div class="card"><small>Numeric Average</small><h2 id="average">--</h2></div>
<div class="card"><small>Unique Categories</small><h2 id="categories">--</h2></div>
</div>

<div class="charts">
<div class="panel">
<h3>Category Analysis</h3>
<div class="chart-wrap"><canvas id="barChart"></canvas></div>
</div>
<div class="panel">
<h3>Data Distribution</h3>
<div class="chart-wrap"><canvas id="pieChart"></canvas></div>
</div>
</div>

<div class="panel">
<h3>Source Sheet Records</h3>
<div class="status" id="status">Loading spreadsheet data...</div>
<div class="table-wrap">
<table>
<thead id="tableHead"></thead>
<tbody id="tableBody"></tbody>
</table>
</div>
</div>
</main>

<script>
const SHEET_ID = "1XCgxnwRoPKlzWPhMPlUuFuitakS4g3cU0aErFFZILHo";
const SHEET_GID = "134717663";

let headers = [];
let allRows = [];
let barChart = null;
let pieChart = null;
let dateColumn = -1;
let numberColumn = -1;
let categoryColumn = -1;

const $ = id => document.getElementById(id);

function parseSheetDate(value) {
  if (value instanceof Date) return value;
  if (typeof value !== "string") return null;
  const match = value.match(/^Date\((\d+),(\d+),(\d+)(?:,(\d+),(\d+),(\d+))?\)$/);
  if (match) return new Date(+match[1], +match[2], +match[3],
    +(match[4] || 0), +(match[5] || 0), +(match[6] || 0));
  const d = new Date(value);
  return isNaN(d) ? null : d;
}

function displayValue(v) {
  if (v == null) return "";
  if (typeof v === "object" && v.f != null) return String(v.f);
  if (typeof v === "object" && v.v != null) return displayValue(v.v);
  return String(v);
}

function numericValue(v) {
  if (typeof v === "number") return v;
  const s = displayValue(v).replace(/[,₹$€£%\s]/g, "");
  if (!s || !/^-?\d+(\.\d+)?$/.test(s)) return null;
  return Number(s);
}

async function loadData() {
  $("status").textContent = "Loading spreadsheet data...";
  $("status").className = "status";
  $("refresh").disabled = true;

  try {
    const url = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:json&gid=${SHEET_GID}`;
    const response = await fetch(url);
    if (!response.ok) throw new Error("Could not access the Google Sheet. Check its sharing settings.");
    const raw = await response.text();
    const start = raw.indexOf("{");
    const end = raw.lastIndexOf("}");
    if (start < 0 || end < start) throw new Error("Invalid sheet response.");
    const result = JSON.parse(raw.substring(start, end + 1));
    if (result.status === "error") throw new Error(result.errors?.[0]?.detailed_message || "Sheet returned an error.");

    const table = result.table;
    headers = table.cols.map((c, i) => c.label || c.id || `Column ${i+1}`);
    allRows = table.rows.map(row =>
      headers.map((_, i) => row.c[i] ? row.c[i].v : "")
    );

    if (!headers.length) throw new Error("No columns found in this sheet.");

    detectColumns();
    populateDateFilter();
    render();
    $("status").textContent = `Successfully loaded ${allRows.length.toLocaleString()} records.`;
  } catch (error) {
    $("status").textContent = error.message +
      " Make sure the spreadsheet is accessible to anyone with the link as Viewer.";
    $("status").className = "status error";
  } finally {
    $("refresh").disabled = false;
  }
}

function detectColumns() {
  dateColumn = headers.findIndex((h, i) =>
    /date|time|day/i.test(h) ||
    allRows.some(r => r[i] instanceof Date)
  );

  numberColumn = headers.findIndex((h, i) =>
    allRows.some(r => numericValue(r[i]) !== null)
  );

  categoryColumn = headers.findIndex((h, i) =>
    i !== dateColumn && i !== numberColumn &&
    allRows.some(r => displayValue(r[i]).trim() !== "")
  );

  if (categoryColumn < 0) categoryColumn = dateColumn;
}

function populateDateFilter() {
  const select = $("dateFilter");
  select.innerHTML = '<option value="">All dates</option>';
  if (dateColumn < 0) return;

  const dates = [...new Set(allRows.map(r => {
    const d = parseSheetDate(r[dateColumn]);
    return d ? d.toISOString().slice(0,10) : "";
  }).filter(Boolean))].sort();

  dates.forEach(d => {
    const option = document.createElement("option");
    option.value = d;
    option.textContent = d;
    select.appendChild(option);
  });
}

function filteredRows() {
  const q = $("search").value.toLowerCase();
  const selectedDate = $("dateFilter").value;

  return allRows.filter(row => {
    const matchesSearch = row.some(v =>
      displayValue(v).toLowerCase().includes(q)
    );
    const d = dateColumn >= 0 ? parseSheetDate(row[dateColumn]) : null;
    const matchesDate = !selectedDate ||
      (d && d.toISOString().slice(0,10) === selectedDate);
    return matchesSearch && matchesDate;
  });
}

function render() {
  const rows = filteredRows();
  $("records").textContent = rows.length.toLocaleString();

  const nums = numberColumn >= 0
    ? rows.map(r => numericValue(r[numberColumn])).filter(v => v !== null)
    : [];

  const sum = nums.reduce((a,b) => a+b, 0);
  $("total").textContent = nums.length ? sum.toLocaleString(undefined,{maximumFractionDigits:2}) : "N/A";
  $("average").textContent = nums.length ? (sum/nums.length).toLocaleString(undefined,{maximumFractionDigits:2}) : "N/A";

  const unique = categoryColumn >= 0
    ? new Set(rows.map(r => displayValue(r[categoryColumn])).filter(Boolean))
    : new Set();
  $("categories").textContent = unique.size.toLocaleString();

  $("tableHead").innerHTML = "";
  const tr = document.createElement("tr");
  headers.forEach(h => {
    const th = document.createElement("th");
    th.textContent = h;
    tr.appendChild(th);
  });
  $("tableHead").appendChild(tr);

  $("tableBody").innerHTML = "";
  rows.slice(0, 2000).forEach(row => {
    const tr = document.createElement("tr");
    row.forEach(v => {
      const td = document.createElement("td");
      td.textContent = displayValue(v);
      tr.appendChild(td);
    });
    $("tableBody").appendChild(tr);
  });

  if (rows.length > 2000) {
    $("status").textContent = `Showing first 2,000 of ${rows.length.toLocaleString()} filtered records.`;
  }
  renderCharts(rows);
}

function renderCharts(rows) {
  const groups = {};
  rows.forEach(r => {
    const label = categoryColumn >= 0
      ? displayValue(r[categoryColumn]) || "Blank"
      : "Records";
    const value = numberColumn >= 0 ? numericValue(r[numberColumn]) : 1;
    if (value !== null) groups[label] = (groups[label] || 0) + value;
  });

  const entries = Object.entries(groups).sort((a,b) => b[1]-a[1]).slice(0,10);
  const labels = entries.map(e => e[0]);
  const values = entries.map(e => e[1]);

  if (barChart) barChart.destroy();
  if (pieChart) pieChart.destroy();

  barChart = new Chart($("barChart"), {
    type:"bar",
    data:{labels,datasets:[{label:numberColumn>=0?headers[numberColumn]:"Records",data:values,backgroundColor:"#3b82f6",borderRadius:5}]},
    options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}}}
  });

  pieChart = new Chart($("pieChart"), {
    type:"doughnut",
    data:{labels,datasets:[{data:values,backgroundColor:["#2563eb","#0d9488","#f59e0b","#8b5cf6","#ec4899","#64748b","#14b8a6","#f97316","#6366f1","#84cc16"]}]},
    options:{responsive:true,maintainAspectRatio:false}
  });
}

$("search").addEventListener("input", render);
$("dateFilter").addEventListener("change", render);
$("refresh").addEventListener("click", loadData);

loadData();
setInterval(loadData, 300000);
</script>
</body>
</html>
