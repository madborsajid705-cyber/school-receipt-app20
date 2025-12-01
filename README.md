# school-receipt-appmake a app and send me link   <!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>School / Madrasa Receipt App</title>

  <!-- Beautiful Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

  <style>
    :root{--bg:#f4f6f9;--card:#ffffff;--accent:#0066ff;--muted:#6b7280}
    *{box-sizing:border-box;font-family:'Poppins',sans-serif}
    body{margin:0;background:var(--bg);color:#111;padding:18px}
    .container{max-width:1100px;margin:0 auto}
    h1{font-size:22px;margin:0;margin-bottom:6px}
    .card{background:var(--card);border-radius:12px;padding:16px;box-shadow:0 6px 18px rgba(0,0,0,0.08)}
    
    form{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:14px}
    label{font-size:13px;color:var(--muted);margin-bottom:6px;display:block}
    input,select{padding:10px;width:100%;border:1px solid #ddd;border-radius:8px}
    button{padding:10px 14px;border-radius:8px;border:0;background:var(--accent);color:white;cursor:pointer;font-weight:500}
    .small{background:#fff;border:1px solid #ddd;color:#333}

    table{width:100%;border-collapse:collapse;margin-top:10px}
    th,td{padding:10px;border-bottom:1px solid #eee;text-align:left;font-size:14px}
    th{color:var(--muted)}

    .flex{display:flex;align-items:center;gap:8px}

    @media(max-width:900px){form{grid-template-columns:repeat(2,1fr)}}
    @media(max-width:480px){form{grid-template-columns:1fr}}
  </style>
</head>

<body>
<div class="container">

  <h1>School / Madrasa Student Entry & Receipt App</h1>

  <div class="card">
    <form id="form">
      
      <!-- NAME -->
      <div>
        <label>Name</label>
        <input id="name" type="text" placeholder="e.g. Muhammad Ali" required>
      </div>

      <!-- CLASS -->
      <div>
        <label>Class</label>
        <select id="class">
          <option value="">Select</option>
          <option>Play</option><option>Nursery</option><option>KG</option>
          <option>One</option><option>Two</option><option>Three</option>
          <option>Four</option><option>Five</option><option>Six</option>
          <option>Seven</option><option>Eight</option><option>Nine</option>
          <option>Ten</option><option>Eleven</option><option>Twelve</option>
        </select>
      </div>

      <!-- MONTH -->
      <div>
        <label>Month</label>
        <select id="month">
          <option>January</option><option>February</option><option>March</option>
          <option>April</option><option>May</option><option>June</option>
          <option>July</option><option>August</option><option>September</option>
          <option>October</option><option>November</option><option>December</option>
        </select>
      </div>

      <!-- ROLL -->
      <div>
        <label>Roll</label>
        <input id="roll" type="text" placeholder="23">
      </div>

      <!-- Student ID -->
      <div>
        <label>Student ID</label>
        <input id="studentId" type="text" placeholder="S-2025-01">
      </div>

      <!-- Amount -->
      <div>
        <label>Amount</label>
        <input id="amount" type="number" placeholder="500">
      </div>

      <!-- End ID -->
      <div>
        <label>End ID (optional)</label>
        <input id="endId" type="text" placeholder="Ref ID">
      </div>

      <!-- Note -->
      <div style="grid-column:1/-1">
        <label>Note</label>
        <input id="note" type="text" placeholder="Tuition / Book fee">
      </div>

      <div style="grid-column:1/-1; display:flex;justify-content:flex-end;gap:8px">
        <button type="submit">Save Entry</button>
        <button type="button" id="clearForm" class="small">Clear</button>
      </div>
    </form>

    <!-- Search + Export -->
    <div style="display:flex;justify-content:space-between;align-items:center;margin-top:10px">
      <div class="flex">
        <input id="search" type="text" placeholder="Search..." style="padding:8px;border-radius:8px;border:1px solid #ddd;min-width:240px">
        <button id="searchBtn" class="small">Search</button>
        <button id="resetBtn" class="small">Reset</button>
      </div>

      <div class="flex">
        <button id="exportCsv" class="small">Export CSV</button>
        <button id="clearAll" class="small">Delete All</button>
      </div>
    </div>

    <div id="list"></div>

  </div>
</div>

<script>
let data = JSON.parse(localStorage.getItem("records") || "[]");

function save(){
  localStorage.setItem("records", JSON.stringify(data));
}

function render(list=data){
  let html = `<table>
    <tr>
      <th>ID</th><th>Name</th><th>Class</th><th>Month</th><th>Roll</th>
      <th>Student ID</th><th>Amount</th><th>Note</th><th>Date</th><th>Action</th>
    </tr>`;

  for(let r of list){
    html += `<tr>
      <td>${r.id}</td>
      <td>${r.name}</td>
      <td>${r.class}</td>
      <td>${r.month}</td>
      <td>${r.roll}</td>
      <td>${r.studentId}</td>
      <td>${r.amount}</td>
      <td>${r.note}</td>
      <td>${new Date(r.time).toLocaleString()}</td>
      <td>
        <button class="small" onclick="printEntry('${r.id}')">Print</button>
        <button class="small" onclick="del('${r.id}')">Delete</button>
      </td>
    </tr>`;
  }

  html += `</table>`;
  document.getElementById("list").innerHTML = html;
}

function del(id){
  if(confirm("Delete entry?")){
    data = data.filter(x=>x.id!==id);
    save();
    render();
  }
}

function printEntry(id){
  let r = data.find(x=>x.id===id);
  if(!r) return;

  let w = window.open("", "_blank", "width=700,height=600");

  w.document.write(`
    <h2>Receipt: ${r.id}</h2>
    <p>
      <b>Name:</b> ${r.name}<br>
      <b>Class:</b> ${r.class}<br>
      <b>Month:</b> ${r.month}<br>
      <b>Roll:</b> ${r.roll}<br>
      <b>Student ID:</b> ${r.studentId}<br>
      <b>Amount:</b> ${r.amount}<br>
      <b>Note:</b> ${r.note}<br>
      <b>Date:</b> ${new Date(r.time).toLocaleString()}<br>
    </p>
  `);

  w.document.close();
  setTimeout(()=>w.print(),300);
}

// FORM SUBMIT
document.getElementById("form").onsubmit = e=>{
  e.preventDefault();

  let obj = {
    id: "R-" + Date.now(),
    name: name.value,
    class: class.value,
    month: month.value,
    roll: roll.value,
    studentId: studentId.value,
    amount: amount.value,
    endId: endId.value,
    note: note.value,
    time: new Date().toISOString()
  };

  data.unshift(obj);
  save();
  render();

  e.target.reset();
};

// Search
searchBtn.onclick = ()=>{
  let q = search.value.toLowerCase();
  let f = data.filter(r =>
    r.name.toLowerCase().includes(q) ||
    r.class.toLowerCase().includes(q) ||
    r.month.toLowerCase().includes(q) ||
    r.roll.toLowerCase().includes(q) ||
    r.studentId.toLowerCase().includes(q)
  );
  render(f);
};

resetBtn.onclick = ()=>{ search.value=""; render(); };

// Clear form
clearForm.onclick = ()=>form.reset();

// Delete All
clearAll.onclick = ()=>{
  if(confirm("Delete ALL data?")){
    data = [];
    save();
    render();
  }
};

// Export CSV
exportCsv.onclick = ()=>{
  if(data.length===0) return alert("No data!");

  let c = "ID,Name,Class,Month,Roll,Student ID,Amount,Note,Date\n";

  data.forEach(r=>{
    c += `${r.id},${r.name},${r.class},${r.month},${r.roll},${r.studentId},${r.amount},${r.note},${r.time}\n`;
  });

  let blob = new Blob([c], {type:"text/csv"});
  let url = URL.createObjectURL(blob);
  let a = document.createElement("a");
  a.href = url;
  a.download = "records.csv";
  a.click();
};

render();
</script>

</body>
</html>
