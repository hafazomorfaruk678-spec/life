<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>হেলদি লাইফ</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#fff8ed;
 color:#462b18;
}
header{
 background:#462b18;
 color:white;
 padding:20px;
 text-align:center;
}
header h1{margin:0;color:#ffad42}
.banner{
 background:linear-gradient(120deg,#462b18,#a85d22);
 color:white;
 text-align:center;
 padding:65px 15px;
}
.banner h2{font-size:32px}
button{
 background:#ed8b26;
 color:white;
 border:0;
 padding:11px 18px;
 border-radius:7px;
 cursor:pointer;
}
.container{padding:20px}
input{
 padding:12px;
 margin:5px;
 border:1px solid #ccc;
 border-radius:6px;
 max-width:100%;
}
.products{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
 gap:15px;
}
.card{
 background:white;
 border-radius:12px;
 padding:12px;
 text-align:center;
 box-shadow:0 2px 10px #ddd;
}
.card img{
 width:100%;
 height:140px;
 object-fit:cover;
 border-radius:8px;
}
.price{color:#c66b16;font-weight:bold}
#admin{display:none;background:#eee;padding:20px}
footer{
 background:#462b18;
 color:white;
 text-align:center;
 padding:20px;
}
</style>
</head>

<body>

<header>
<h1>🌿 হেলদি লাইফ</h1>
<p>বিশুদ্ধ ও অর্গানিক পণ্যের বিশ্বস্ত ঠিকানা</p>
</header>

<section class="banner">
<h2>প্রাকৃতিক খাবার, সুস্থ জীবন</h2>
<p>বিশুদ্ধ অর্গানিক পণ্য পাইকারি ও খুচরা বিক্রেতা</p>
</section>

<div class="container">
<h2>আমাদের পণ্য</h2>
<input id="search" placeholder="পণ্য খুঁজুন..." oninput="showProducts()">

<div class="products" id="products"></div>
</div>

<section class="container">
<button onclick="openAdmin()">Admin Panel</button>
</section>

<section id="admin">
<h2>ওয়েবসাইট এডিটিং</h2>

<input id="name" placeholder="পণ্যের নাম">
<input id="price" placeholder="পণ্যের দাম">
<input id="photo" type="file" accept="image/*">

<button onclick="addProduct()">পণ্য যোগ করুন</button>

<h3>WhatsApp নম্বর</h3>
<input id="phone" placeholder="8801XXXXXXXXX">
<button onclick="savePhone()">নম্বর সংরক্ষণ</button>

<h3>পণ্য মুছুন</h3>
<div id="deleteList"></div>

<button onclick="closeAdmin()">বন্ধ করুন</button>
</section>

<footer>
<h3>হেলদি লাইফ 🌿</h3>
<p>বিশুদ্ধ খাবার, সুস্থ জীবন</p>
<p>পাইকারি ও খুচরা বিক্রেতা</p>
</footer>

<script>
let products = JSON.parse(localStorage.getItem("products")) || [
{name:"মধু",price:500,image:""},
{name:"গাওয়া ঘি",price:900,image:""},
{name:"সরিষার তেল",price:250,image:""},
{name:"লাল চাল",price:100,image:""},
{name:"লাল আটা",price:70,image:""},
{name:"বাদাম",price:200,image:""},
{name:"ভুট্টা",price:80,image:""}
];

let phone=localStorage.getItem("phone") || "8801XXXXXXXXX";

function save(){
 localStorage.setItem("products",JSON.stringify(products));
}

function showProducts(){
 let q=document.getElementById("search").value.toLowerCase();
 let box=document.getElementById("products");
 box.innerHTML="";

 products.forEach((p,i)=>{
 if(!p.name.toLowerCase().includes(q))return;

 box.innerHTML+=`
 <div class="card">
 <img src="${p.image || 'https://placehold.co/300x200?text=Healthy+Life'}">
 <h3>${p.name}</h3>
 <p class="price">৳ ${p.price}</p>
 <button onclick="order('${p.name}')">WhatsApp অর্ডার</button>
 </div>`;
 });
}

function order(name){
 let url="https://wa.me/"+phone+"?text="+encodeURIComponent("আমি "+name+" অর্ডার করতে চাই।");
 window.open(url,"_blank");
}

function openAdmin(){
 document.getElementById("admin").style.display="block";
 showDelete();
}

function closeAdmin(){
 document.getElementById("admin").style.display="none";
}

function addProduct(){
 let name=document.getElementById("name").value;
 let price=document.getElementById("price").value;
 let file=document.getElementById("photo").files[0];

 if(!name || !price){
 alert("নাম ও দাম লিখুন");
 return;
 }

 function finish(image){
 products.push({name,price,image});
 save();
 showProducts();
 showDelete();
 alert("পণ্য যোগ হয়েছে!");
 }

 if(file){
 let reader=new FileReader();
 reader.onload=e=>finish(e.target.result);
 reader.readAsDataURL(file);
 }else{
 finish("");
 }
}

function showDelete(){
 let box=document.getElementById("deleteList");
 box.innerHTML="";
 products.forEach((p,i)=>{
 box.innerHTML+=`
 <p>${p.name}
 <button onclick="removeProduct(${i})">মুছুন</button></p>`;
 });
}

function removeProduct(i){
 products.splice(i,1);
 save();
 showProducts();
 showDelete();
}

function savePhone(){
 phone=document.getElementById("phone").value;
 localStorage.setItem("phone",phone);
 alert("নম্বর সংরক্ষণ হয়েছে");
}

showProducts();
</script>

</body>
</html>
