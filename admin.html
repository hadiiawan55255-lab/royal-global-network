
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RGN Admin Dashboard</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#071426;color:white;font-family:Arial,sans-serif}
header{background:#10233c;padding:22px;border-bottom:2px solid #d6ad51}
h1{color:#e5bd60;margin:0}
main{padding:18px;max-width:1000px;margin:auto}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:14px}
.card{background:#10233c;border:1px solid #b99543;border-radius:12px;padding:18px;margin-bottom:15px}
h3{color:#e5bd60}
button{background:#d6ad51;color:#071426;border:0;padding:12px;border-radius:8px;font-weight:bold;cursor:pointer;margin:5px 0}
input{width:100%;padding:12px;margin:7px 0;border-radius:7px;border:1px solid #d6ad51}
#message{color:#e5bd60;padding:12px}
.section{display:none}
.section.active{display:block}
.item{padding:12px;border-bottom:1px solid #52647a}
</style>
</head>
<body>

<header>
<h1>👑 RGN ADMIN</h1>
<p>Royal Global Network — Admin Control Panel</p>
</header>

<main>
<div id="message">Checking admin account...</div>

<div id="dashboard" hidden>
<div class="grid">
<div class="card"><h3>Customers</h3><button onclick="openSection('customers')">Manage</button></div>
<div class="card"><h3>Approvals</h3><button onclick="openSection('approvals')">Manage</button></div>
<div class="card"><h3>Products</h3><button onclick="openSection('products')">Manage</button></div>
<div class="card"><h3>Orders</h3><button onclick="openSection('orders')">Manage</button></div>
<div class="card"><h3>Wallet</h3><button onclick="openSection('wallet')">Manage</button></div>
<div class="card"><h3>Withdrawals</h3><button onclick="openSection('withdrawals')">Manage</button></div>
<div class="card"><h3>Commissions</h3><button onclick="openSection('commissions')">Manage</button></div>
<div class="card"><h3>Notifications</h3><button onclick="openSection('notifications')">Manage</button></div>
</div>

<div id="customers" class="card section">
<h3>Customer Management</h3>
<button onclick="loadCustomers()">Load Customers</button>
<div id="customerList"></div>
</div>

<div id="approvals" class="card section">
<h3>Pending Approvals</h3>
<button onclick="loadApprovals()">Load Pending Accounts</button>
<div id="approvalList"></div>
</div>

<div id="products" class="card section">
<h3>Product Management</h3>
<input id="productName" placeholder="Product name">
<input id="productPrice" type="number" placeholder="Product price">
<input id="productImage" placeholder="Product image URL">
<button onclick="addProduct()">Add Product</button>
<div id="productList"></div>
</div>

<div id="orders" class="card section">
<h3>Orders</h3>
<button onclick="loadTable('rgn_orders','orderList')">Load Orders</button>
<div id="orderList"></div>
</div>

<div id="wallet" class="card section">
<h3>Wallet Records</h3>
<button onclick="loadTable('rgn_wallets','walletList')">Load Wallets</button>
<div id="walletList"></div>
</div>

<div id="withdrawals" class="card section">
<h3>Withdrawal Requests</h3>
<button onclick="loadTable('rgn_withdrawals','withdrawalList')">Load Withdrawals</button>
<div id="withdrawalList"></div>
</div>

<div id="commissions" class="card section">
<h3>Commissions</h3>
<button onclick="loadTable('rgn_commissions','commissionList')">Load Commissions</button>
<div id="commissionList"></div>
</div>

<div id="notifications" class="card section">
<h3>Notifications</h3>
<button onclick="loadTable('rgn_notifications','notificationList')">Load Notifications</button>
<div id="notificationList"></div>
</div>

<button onclick="logout()">Logout</button>
</div>
</main>

<script>
const db=window.supabase.createClient(
"https://raahpaddjaordalhlmkr.supabase.co",
"sb_publishable_WzKvbta1R-pxDdZA_ofQGQ_wvDUxzjQ"
);

let adminUser=null;

function message(t){
 document.getElementById("message").textContent=t;
}

async function start(){
 const {data,error}=await db.auth.getSession();
 if(error||!data.session){
  message("Please login through the main website first.");
  return;
 }

 adminUser=data.session.user;

 const {data:p,error:e}=await db.from("rgn_profiles")
 .select("role").eq("id",adminUser.id).maybeSingle();

 if(e){message("Profile error: "+e.message);return}
 if(!p||p.role!=="admin"){message("Access denied. Admin account required.");return}

 message("Admin access verified.");
 document.getElementById("dashboard").hidden=false;
}

function openSection(id){
 document.querySelectorAll(".section").forEach(x=>x.classList.remove("active"));
 document.getElementById(id).classList.add("active");
}

function displayRows(target,rows){
 const el=document.getElementById(target);
 if(!rows||rows.length===0){el.textContent="No records found.";return}
 el.innerHTML="";
 rows.forEach(row=>{
  const div=document.createElement("div");
  div.className="item";
  div.textContent=JSON.stringify(row);
  el.appendChild(div);
 });
}

async function loadCustomers(){
 const {data,error}=await db.from("rgn_profiles").select("*").limit(100);
 if(error){message(error.message);return}
 displayRows("customerList",data);
}

async function loadApprovals(){
 const {data,error}=await db.from("rgn_profiles")
 .select("*").eq("approval_status","pending").limit(100);
 if(error){message(error.message);return}
 const el=document.getElementById("approvalList");
 el.innerHTML="";
 if(!data||!data.length){el.textContent="No pending accounts.";return}
 data.forEach(p=>{
  const div=document.createElement("div");
  div.className="item";
  const info=document.createElement("span");
  info.textContent=(p.email||p.id)+" — "+p.approval_status+" ";
  const btn=document.createElement("button");
  btn.textContent="Approve";
  btn.onclick=()=>approveCustomer(p.id);
  div.append(info,btn);
  el.appendChild(div);
 });
}

async function approveCustomer(id){
 const {error}=await db.from("rgn_profiles")
 .update({approval_status:"approved"}).eq("id",id);
 if(error){message("Approval error: "+error.message);return}
 message("Approval request sent. Check database permissions.");
 loadApprovals();
}

async function addProduct(){
 const name=document.getElementById("productName").value.trim();
 const price=Number(document.getElementById("productPrice").value);
 const image_url=document.getElementById("productImage").value.trim();
 if(!name||!price){message("Enter product name and price.");return}
 const {error}=await db.from("rgn_products").insert({name,price,image_url});
 if(error){message("Product error: "+error.message);return}
 message("Product added successfully.");
 document.getElementById("productName").value="";
 document.getElementById("productPrice").value="";
 document.getElementById("productImage").value="";
}

async function loadTable(table,target){
 const {data,error}=await db.from(table).select("*").limit(100);
 if(error){message(table+" error: "+error.message);return}
 displayRows(target,data);
}

async function logout(){
 await db.auth.signOut();
 location.href="index.html";
}

start();
</script>
</body>
</html>
