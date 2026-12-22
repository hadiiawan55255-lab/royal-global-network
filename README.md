<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RGN Login & Signup</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
body{background:#071426;color:white;font-family:Arial;text-align:center;padding:25px}
.card{background:#122641;padding:25px;border:1px solid #d4af37;border-radius:15px;max-width:380px;margin:40px auto}
h1{color:#e7c65a}
input,button{width:90%;padding:13px;margin:9px;border-radius:7px}
input{border:1px solid #d4af37}
button{background:#d4af37;border:0;font-weight:bold}
</style>
</head>
<body>
<div class="card">
<h1>👑 RGN</h1>
<h2>Royal Global Network</h2>
<p>Connect • Grow • Earn</p>
<input id="email" type="email" placeholder="Email address">
<input id="password" type="password" placeholder="Password">
<button onclick="signup()">Create Account</button>
<button onclick="login()">Login</button>
<p id="message"></p>
</div>
<script>
const supabaseClient = supabase.createClient(
https://raahpaddjaordalhlmkr.supabase.co
 sb_publishable_WzKvbta1R-pxDdZA_ofQGQ_wvDUxzjQ

async function signup(){
 const {error}=await supabaseClient.auth.signUp({
  email:document.getElementById("email").value,
  password:document.getElementById("password").value
 });
 document.getElementById("message").innerText=
 error ? error.message : "Signup successful. Check your email if confirmation is required.";
}

async function login(){
 const {data,error}=await supabaseClient.auth.signInWithPassword({
  email:document.getElementById("email").value,
  password:document.getElementById("password").value
 });
 document.getElementById("message").innerText=
 error ? error.message : "Login successful!";
}
</script>
</body>
</html>
