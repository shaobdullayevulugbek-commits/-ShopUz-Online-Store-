
const products = [
 {id:1,name:"iPhone 15 Pro",price:12500000,oldPrice:14000000,category:"electronics",rating:4.9,description:"256GB xotira, kuchli kamera va zamonaviy dizayn.",image:"https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=500"},
 {id:2,name:"MacBook Air M2",price:14500000,oldPrice:16000000,category:"electronics",rating:4.8,description:"Apple noutbuk, tezkor protsessor va yengil korpus.",image:"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=500"},
 {id:3,name:"Smart Watch",price:850000,oldPrice:1000000,category:"electronics",rating:4.7,description:"Aqlli soat, kundalik faollikni kuzatish.",image:"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500"},
 {id:4,name:"Bluetooth naushnik",price:450000,oldPrice:550000,category:"electronics",rating:4.6,description:"Simsiz, qulay va sifatli ovoz.",image:"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500"},
 {id:5,name:"Erkaklar futbolkasi",price:120000,oldPrice:150000,category:"clothes",rating:4.5,description:"Yumshoq matodan tayyorlangan futbolka.",image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500"},
 {id:6,name:"Ayollar sumkasi",price:350000,oldPrice:420000,category:"clothes",rating:4.8,description:"Zamonaviy dizayndagi ayollar sumkasi.",image:"https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=500"},
 {id:7,name:"Nike krossovka",price:950000,oldPrice:1100000,category:"shoes",rating:4.9,description:"Sport va kundalik yurish uchun qulay.",image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"},
 {id:8,name:"Sport oyoq kiyimi",price:750000,oldPrice:900000,category:"shoes",rating:4.6,description:"Yengil va qulay sport oyoq kiyimi.",image:"https://images.unsplash.com/photo-1495555961986-6d4c1ecb7be3?w=500"},
 {id:9,name:"Canon fotoapparat",price:6800000,oldPrice:7500000,category:"electronics",rating:4.9,description:"Yuqori sifatli surat va video olish uchun.",image:"https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=500"},
 {id:10,name:"Ko'zoynak",price:180000,oldPrice:220000,category:"clothes",rating:4.4,description:"Zamonaviy va chiroyli ko'zoynak.",image:"https://images.unsplash.com/photo-1511499767150-a48a237f0083?w=500"},
 {id:11,name:"Erkaklar soati",price:550000,oldPrice:650000,category:"electronics",rating:4.7,description:"Klassik uslubdagi qo'l soati.",image:"https://images.unsplash.com/photo-1524805444758-089113d48a6d?w=500"},
 {id:12,name:"Ryukzak",price:290000,oldPrice:350000,category:"clothes",rating:4.6,description:"Kundalik foydalanish uchun qulay ryukzak.",image:"https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=500"}
]

function loadData(key,fallback) {
 try {
  const value=JSON.parse(localStorage.getItem(key));
  return value===null?fallback:value;
 } catch {
  return fallback;
 }
}

let cart=loadData("shopCart",[]);
let favorites=loadData("shopFavorites",[]);
let reviews=loadData("shopReviews",{});
let orders=loadData("shopOrders",[]);
let compareProducts=[];
let activePromo="";

if(!Array.isArray(cart)) cart=[];
if(!Array.isArray(favorites)) favorites=[];
if(!Array.isArray(orders)) orders=[];
if(!reviews || typeof reviews!=="object" || Array.isArray(reviews)) reviews={};

cart=cart.filter(item=>
 products.some(p=>p.id===item.id) &&
 Number.isInteger(item.quantity) && item.quantity>0
).map(item=>({...products.find(p=>p.id===item.id),quantity:item.quantity}));

favorites=favorites.filter(id=>products.some(p=>p.id===id));

const promoCodes={SHOPUZ20:20,WELCOME10:10};

const money=n=>Number(n).toLocaleString("uz-UZ");

function saveData() {
 localStorage.setItem("shopCart",JSON.stringify(cart));
 localStorage.setItem("shopFavorites",JSON.stringify(favorites));
 localStorage.setItem("shopReviews",JSON.stringify(reviews));
 localStorage.setItem("shopOrders",JSON.stringify(orders));
}

function getReviews(id) {
 return Array.isArray(reviews[id])?reviews[id]:[];
}

function averageRating(product) {
 const list=getReviews(product.id);
 if(!list.length) return product.rating;
 return list.reduce((s,r)=>s+r.rating,0)/list.length;
}

// MAHSULOTLAR

function getFilteredProducts() {
 const search=document.getElementById("search").value.toLowerCase();
 const category=document.getElementById("category").value;
 const sorting=document.getElementById("sorting").value;

 let list=products.filter(p=>
  p.name.toLowerCase().includes(search) &&
  (category==="all" || p.category===category)
 );

 if(sorting==="cheap") list.sort((a,b)=>a.price-b.price);
 if(sorting==="expensive") list.sort((a,b)=>b.price-a.price);
 if(sorting==="rating") list.sort((a,b)=>averageRating(b)-averageRating(a));

 return list;
}

function renderProducts(list=products,targetId="products-list") {
 const target=document.getElementById(targetId);
 target.innerHTML="";

 if(!list.length) {
  target.textContent="Mahsulot topilmadi.";
  return;
 }

 list.forEach(p=>{
  const discount=Math.round((p.oldPrice-p.price)/p.oldPrice*100);
  const card=document.createElement("div");
  card.className="product-card";

  const img=document.createElement("img");
  img.src=p.image;
  img.alt=p.name;

  const badge=document.createElement("span");
  badge.className="discount";
  badge.textContent="-"+discount+"%";

  const heart=document.createElement("button");
  heart.className="heart";
  heart.textContent=favorites.includes(p.id)?"❤️":"🤍";
  heart.onclick=()=>toggleFavorite(p.id);

  const rating=document.createElement("div");
  rating.className="rating";
  rating.textContent="⭐ "+averageRating(p).toFixed(1)+" ("+getReviews(p.id).length+" izoh)";

  const title=document.createElement("h3");
  title.textContent=p.name;

  const price=document.createElement("div");
  price.className="price";
  price.innerHTML=`<span class="old-price">${money(p.oldPrice)} so'm</span><br>${money(p.price)} so'm`;

  const detail=document.createElement("button");
  detail.className="detail-btn";
  detail.textContent="Batafsil";
  detail.onclick=()=>showDetails(p.id);

  const add=document.createElement("button");
  add.textContent="🛒 Savatchaga qo'shish";
  add.onclick=()=>addToCart(p.id);

  const review=document.createElement("button");
  review.className="review-btn";
  review.textContent="⭐ Fikr bildirish";
  review.onclick=()=>openReview(p.id);

  const compare=document.createElement("button");
  compare.className="compare-btn";
  compare.textContent="⚖️ Solishtirish";
  compare.onclick=()=>addCompare(p.id);

  card.append(badge,heart,img,rating,title,price,detail,add,review,compare);
  target.appendChild(card);
 });
}

function filterProducts() {
 renderProducts(getFilteredProducts());
}

document.getElementById("search").addEventListener("input",filterProducts);
document.getElementById("category").addEventListener("change",filterProducts);
document.getElementById("sorting").addEventListener("change",filterProducts);

// SEVIMLILAR

function toggleFavorite(id) {
 favorites=favorites.includes(id)
  ?favorites.filter(x=>x!==id)
  :[...favorites,id];

 saveData();
 updateFavorites();
 filterProducts();
}

function updateFavorites() {
 document.getElementById("favorite-count").textContent=favorites.length;

 const list=products.filter(p=>favorites.includes(p.id));
 renderProducts(list,"favorites-list");
 renderProducts(list,"favorite-items");
}

function toggleFavorites() {
 document.getElementById("favorites-panel").classList.toggle("active");
 document.getElementById("favorites-overlay").classList.toggle("active");
}

// MAHSULOT BATAFSIL

function showDetails(id) {
 const p=products.find(x=>x.id===id);
 const content=document.getElementById("detail-content");
 content.innerHTML="";

 const img=document.createElement("img");
 img.src=p.image;
 img.className="detail-image";

 const title=document.createElement("h2");
 title.textContent=p.name;

 const description=document.createElement("p");
 description.textContent=p.description;

 const price=document.createElement("h3");
 price.style.color="#6366f1";
 price.textContent=money(p.price)+" so'm";

 const heading=document.createElement("h3");
 heading.style.marginTop="20px";
 heading.textContent="Xaridorlar izohlari";

 content.append(img,title,description,price,heading);

 const list=getReviews(id);

 if(!list.length) {
  const empty=document.createElement("p");
  empty.textContent="Hozircha izohlar yo'q.";
  content.appendChild(empty);
 }

 list.forEach(r=>{
  const div=document.createElement("div");
  div.className="review";

  const name=document.createElement("strong");
  name.textContent=r.name+" ";

  const stars=document.createElement("span");
  stars.textContent="⭐".repeat(r.rating);

  const text=document.createElement("p");
  text.textContent=r.text;

  div.append(name,stars,text);
  content.appendChild(div);
 });

 const btn=document.createElement("button");
 btn.className="btn full";
 btn.textContent="Fikr bildirish";
 btn.onclick=()=>openReview(id);
 content.appendChild(btn);

 openModal("detail-modal");
}

// IZOHLAR VA REYTING

function openReview(id) {
 document.getElementById("review-product-id").value=id;
 openModal("review-modal");
}

document.getElementById("review-form").addEventListener("submit",function(e) {
 e.preventDefault();

 const id=Number(document.getElementById("review-product-id").value);
 const name=document.getElementById("review-name").value.trim();
 const text=document.getElementById("review-text").value.trim();
 const rating=Number(document.getElementById("review-rating").value);

 if(!products.some(p=>p.id===id) || !name || !text) return;

 if(!Array.isArray(reviews[id])) reviews[id]=[];

 reviews[id].push({name,text,rating});
 saveData();

 this.reset();
 closeModal("review-modal");
 filterProducts();
 updateFavorites();
 showDetails(id);
});

// SAVATCHA

function addToCart(id) {
 const p=products.find(x=>x.id===id);
 if(!p) return;

 const existing=cart.find(x=>x.id===id);

 if(existing) existing.quantity++;
 else cart.push({...p,quantity:1});

 saveData();
 renderCart();
}

function changeQuantity(id,amount) {
 const item=cart.find(x=>x.id===id);
 if(!item) return;

 item.quantity+=amount;
 if(item.quantity<=0) removeFromCart(id);

 saveData();
 renderCart();
}

function removeFromCart(id) {
 cart=cart.filter(x=>x.id!==id);
 saveData();
 renderCart();
}

function toggleCart() {
 document.getElementById("cart-panel").classList.toggle("active");
 document.getElementById("cart-overlay").classList.toggle("active");
}

function getTotals() {
 const total=cart.reduce((s,x)=>s+x.price*x.quantity,0);
 const percent=promoCodes[activePromo]||0;
 const discount=Math.round(total*percent/100);
 return {total,discount,final:total-discount};
}

function renderCart() {
 const box=document.getElementById("cart-items");
 box.innerHTML="";

 let count=0;
 cart.forEach(item=>{
  count+=item.quantity;

  const div=document.createElement("div");
  div.className="cart-item";

  const info=document.createElement("div");
  const title=document.createElement("strong");
  title.textContent=item.name;

  const price=document.createElement("p");
  price.textContent=money(item.price)+" so'm";

  const minus=document.createElement("button");
  minus.textContent="−";
  minus.onclick=()=>changeQuantity(item.id,-1);

  const quantity=document.createElement("span");
  quantity.textContent=" "+item.quantity+" ";

  const plus=document.createElement("button");
  plus.textContent="+";
  plus.onclick=()=>changeQuantity(item.id,1);

  info.append(title,price,minus,quantity,plus);

  const remove=document.createElement("button");
  remove.textContent="🗑️";
  remove.onclick=()=>removeFromCart(item.id);

  div.append(info,remove);
  box.appendChild(div);
 });

 if(!cart.length) box.textContent="Savatcha bo'sh.";

 document.getElementById("cart-count").textContent=count;

 const totals=getTotals();
 document.getElementById("total-price").textContent=money(totals.total);
 updatePromo();
}

// PROMOKODLAR

function applyPromo() {
 const code=document.getElementById("promo-code").value.trim().toUpperCase();
 const message=document.getElementById("promo-message");

 if(!cart.length) {
  message.textContent="Avval savatchaga mahsulot qo'shing!";
  return;
 }

 if(!Object.hasOwn(promoCodes,code)) {
  activePromo="";
  message.textContent="❌ Promokod noto'g'ri!";
 } else {
  activePromo=code;
  message.textContent="✅ "+promoCodes[code]+"% chegirma qo'llanildi!";
 }

 updatePromo();
}

function updatePromo() {
 const totals=getTotals();

 document.getElementById("discount-price").textContent=money(totals.discount);
 document.getElementById("final-price").textContent=money(totals.final);
}

// BUYURTMA

function openCheckout() {
 if(!cart.length) {
  alert("Savatchangiz bo'sh!");
  return;
 }

 document.getElementById("checkout-total").textContent=money(getTotals().final);
 toggleCart();
 openModal("checkout-modal");
}

document.getElementById("order-form").addEventListener("submit",function(e) {
 e.preventDefault();

 if(!cart.length) return;

 const name=document.getElementById("customer-name").value.trim();
 const phone=document.getElementById("customer-phone").value.trim();
 const address=document.getElementById("customer-address").value.trim();
 const note=document.getElementById("customer-note").value.trim();

 if(!name || !phone || !address) return;

 const totals=getTotals();

 const order={
  id:Date.now(),
  name,phone,address,note,
  items:cart.map(x=>({
   id:x.id,
   name:x.name,
   price:x.price,
   quantity:x.quantity
  })),
  total:totals.final,
  discount:totals.discount,
  promo:activePromo,
  status:"Qabul qilindi",
  date:new Date().toLocaleString("uz-UZ")
 };

 orders.push(order);
 cart=[];
 activePromo="";

 document.getElementById("promo-code").value="";
 document.getElementById("promo-message").textContent="";

 saveData();
 renderCart();

 this.reset();
 closeModal("checkout-modal");

 alert("Rahmat, "+name+"! Buyurtmangiz saqlandi.");
});

// MAHSULOTLARNI SOLISHTIRISH

function addCompare(id) {
 const p=products.find(x=>x.id===id);
 if(!p) return;

 if(compareProducts.some(x=>x.id===id)) {
  alert("Bu mahsulot tanlangan!");
  return;
 }

 if(compareProducts.length>=3) {
  alert("Faqat 3 ta mahsulot tanlash mumkin!");
  return;
 }

 compareProducts.push(p);
 renderCompare();

 alert("Solishtirishga qo'shildi!");
}

function removeCompare(id) {
 compareProducts=compareProducts.filter(x=>x.id!==id);
 renderCompare();
}

function renderCompare() {
 const list=document.getElementById("compare-list");
 const result=document.getElementById("compare-result");

 list.innerHTML="";
 result.innerHTML="";

 compareProducts.forEach(p=>{
  const card=document.createElement("div");
  card.className="compare-card";

  const img=document.createElement("img");
  img.src=p.image;

  const title=document.createElement("h3");
  title.textContent=p.name;

  const button=document.createElement("button");
  button.textContent="O'chirish";
  button.onclick=()=>removeCompare(p.id);

  card.append(img,title,button);
  list.appendChild(card);
 });

 if(compareProducts.length<2) {
  result.textContent="Solishtirish uchun kamida 2 ta mahsulot tanlang.";
  return;
 }

 const table=document.createElement("table");
 table.className="compare-table";

 const rows=[
  ["Xususiyat",...compareProducts.map(p=>p.name)],
  ["Narxi",...compareProducts.map(p=>money(p.price)+" so'm")],
  ["Reyting",...compareProducts.map(p=>averageRating(p).toFixed(1)+" ⭐")],
  ["Kategoriya",...compareProducts.map(p=>p.category)],
  ["Chegirma",...compareProducts.map(p=>Math.round((p.oldPrice-p.price)/p.oldPrice*100)+"%")],
  ["Tavsif",...compareProducts.map(p=>p.description)]
 ];

 rows.forEach(row=>{
  const tr=document.createElement("tr");
  row.forEach((value,i)=>{
   const cell=document.createElement(i===0?"th":"td");
   cell.textContent=value;
   tr.appendChild(cell);
  });
  table.appendChild(tr);
 });

 result.appendChild(table);
}

// MODALLAR

function openModal(id) {
 document.getElementById(id).classList.add("active");
}

function closeModal(id) {
 document.getElementById(id).classList.remove("active");
}

document.querySelectorAll(".modal").forEach(modal=>{
 modal.addEventListener("click",e=>{
  if(e.target===modal) modal.classList.remove("active");
 });
 
const products = [
 {id:1,name:"iPhone 15 Pro",price:12500000,oldPrice:14000000,category:"electronics",rating:4.9,description:"256GB xotira, kuchli kamera va zamonaviy dizayn.",image:"https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=500"},
 {id:2,name:"MacBook Air M2",price:14500000,oldPrice:16000000,category:"electronics",rating:4.8,description:"Apple noutbuk, tezkor protsessor va yengil korpus.",image:"https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=500"},
 {id:3,name:"Smart Watch",price:850000,oldPrice:1000000,category:"electronics",rating:4.7,description:"Aqlli soat, kundalik faollikni kuzatish.",image:"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500"},
 {id:4,name:"Bluetooth naushnik",price:450000,oldPrice:550000,category:"electronics",rating:4.6,description:"Simsiz, qulay va sifatli ovoz.",image:"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500"},
 {id:5,name:"Erkaklar futbolkasi",price:120000,oldPrice:150000,category:"clothes",rating:4.5,description:"Yumshoq matodan tayyorlangan futbolka.",image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500"},
 {id:6,name:"Ayollar sumkasi",price:350000,oldPrice:420000,category:"clothes",rating:4.8,description:"Zamonaviy dizayndagi ayollar sumkasi.",image:"https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=500"},
 {id:7,name:"Nike krossovka",price:950000,oldPrice:1100000,category:"shoes",rating:4.9,description:"Sport va kundalik yurish uchun qulay.",image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"},
 {id:8,name:"Sport oyoq kiyimi",price:750000,oldPrice:900000,category:"shoes",rating:4.6,description:"Yengil va qulay sport oyoq kiyimi.",image:"https://images.unsplash.com/photo-1495555961986-6d4c1ecb7be3?w=500"},
 {id:9,name:"Canon fotoapparat",price:6800000,oldPrice:7500000,category:"electronics",rating:4.9,description:"Yuqori sifatli surat va video olish uchun.",image:"https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=500"},
 {id:10,name:"Ko'zoynak",price:180000,oldPrice:220000,category:"clothes",rating:4.4,description:"Zamonaviy va chiroyli ko'zoynak.",image:"https://images.unsplash.com/photo-1511499767150-a48a237f0083?w=500"},
 {id:11,name:"Erkaklar soati",price:550000,oldPrice:650000,category:"electronics",rating:4.7,description:"Klassik uslubdagi qo'l soati.",image:"https://images.unsplash.com/photo-1524805444758-089113d48a6d?w=500"},
 {id:12,name:"Ryukzak",price:290000,oldPrice:350000,category:"clothes",rating:4.6,description:"Kundalik foydalanish uchun qulay ryukzak.",image:"https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=500"}
];

function loadData(key,fallback) {
 try {
  const value=JSON.parse(localStorage.getItem(key));
  return value===null?fallback:value;
 } catch {
  return fallback;
 }
}

let cart=loadData("shopCart",[]);
let favorites=loadData("shopFavorites",[]);
let reviews=loadData("shopReviews",{});
let orders=loadData("shopOrders",[]);
let compareProducts=[];
let activePromo="";

if(!Array.isArray(cart)) cart=[];
if(!Array.isArray(favorites)) favorites=[];
if(!Array.isArray(orders)) orders=[];
if(!reviews || typeof reviews!=="object" || Array.isArray(reviews)) reviews={};

cart=cart.filter(item=>
 products.some(p=>p.id===item.id) &&
 Number.isInteger(item.quantity) && item.quantity>0
).map(item=>({...products.find(p=>p.id===item.id),quantity:item.quantity}));

favorites=favorites.filter(id=>products.some(p=>p.id===id));

const promoCodes={SHOPUZ20:20,WELCOME10:10};

const money=n=>Number(n).toLocaleString("uz-UZ");

function saveData() {
 localStorage.setItem("shopCart",JSON.stringify(cart));
 localStorage.setItem("shopFavorites",JSON.stringify(favorites));
 localStorage.setItem("shopReviews",JSON.stringify(reviews));
 localStorage.setItem("shopOrders",JSON.stringify(orders));
}

function getReviews(id) {
 return Array.isArray(reviews[id])?reviews[id]:[];
}

function averageRating(product) {
 const list=getReviews(product.id);
 if(!list.length) return product.rating;
 return list.reduce((s,r)=>s+r.rating,0)/list.length;
}

// MAHSULOTLAR

function getFilteredProducts() {
 const search=document.getElementById("search").value.toLowerCase();
 const category=document.getElementById("category").value;
 const sorting=document.getElementById("sorting").value;

 let list=products.filter(p=>
  p.name.toLowerCase().includes(search) &&
  (category==="all" || p.category===category)
 );

 if(sorting==="cheap") list.sort((a,b)=>a.price-b.price);
 if(sorting==="expensive") list.sort((a,b)=>b.price-a.price);
 if(sorting==="rating") list.sort((a,b)=>averageRating(b)-averageRating(a));

 return list;
}

function renderProducts(list=products,targetId="products-list") {
 const target=document.getElementById(targetId);
 target.innerHTML="";

 if(!list.length) {
  target.textContent="Mahsulot topilmadi.";
  return;
 }

 list.forEach(p=>{
  const discount=Math.round((p.oldPrice-p.price)/p.oldPrice*100);
  const card=document.createElement("div");
  card.className="product-card";

  const img=document.createElement("img");
  img.src=p.image;
  img.alt=p.name;

  const badge=document.createElement("span");
  badge.className="discount";
  badge.textContent="-"+discount+"%";

  const heart=document.createElement("button");
  heart.className="heart";
  heart.textContent=favorites.includes(p.id)?"❤️":"🤍";
  heart.onclick=()=>toggleFavorite(p.id);

  const rating=document.createElement("div");
  rating.className="rating";
  rating.textContent="⭐ "+averageRating(p).toFixed(1)+" ("+getReviews(p.id).length+" izoh)";

  const title=document.createElement("h3");
  title.textContent=p.name;

  const price=document.createElement("div");
  price.className="price";
  price.innerHTML=`<span class="old-price">${money(p.oldPrice)} so'm</span><br>${money(p.price)} so'm`;

  const detail=document.createElement("button");
  detail.className="detail-btn";
  detail.textContent="Batafsil";
  detail.onclick=()=>showDetails(p.id);

  const add=document.createElement("button");
  add.textContent="🛒 Savatchaga qo'shish";
  add.onclick=()=>addToCart(p.id);

  const review=document.createElement("button");
  review.className="review-btn";
  review.textContent="⭐ Fikr bildirish";
  review.onclick=()=>openReview(p.id);

  const compare=document.createElement("button");
  compare.className="compare-btn";
  compare.textContent="⚖️ Solishtirish";
  compare.onclick=()=>addCompare(p.id);

  card.append(badge,heart,img,rating,title,price,detail,add,review,compare);
  target.appendChild(card);
 });
}

function filterProducts() {
 renderProducts(getFilteredProducts());
}

document.getElementById("search").addEventListener("input",filterProducts);
document.getElementById("category").addEventListener("change",filterProducts);
document.getElementById("sorting").addEventListener("change",filterProducts);

// SEVIMLILAR

function toggleFavorite(id) {
 favorites=favorites.includes(id)
  ?favorites.filter(x=>x!==id)
  :[...favorites,id];

 saveData();
 updateFavorites();
 filterProducts();
}

function updateFavorites() {
 document.getElementById("favorite-count").textContent=favorites.length;

 const list=products.filter(p=>favorites.includes(p.id));
 renderProducts(list,"favorites-list");
 renderProducts(list,"favorite-items");
}

function toggleFavorites() {
 document.getElementById("favorites-panel").classList.toggle("active");
 document.getElementById("favorites-overlay").classList.toggle("active");
}

// MAHSULOT BATAFSIL

function showDetails(id) {
 const p=products.find(x=>x.id===id);
 const content=document.getElementById("detail-content");
 content.innerHTML="";

 const img=document.createElement("img");
 img.src=p.image;
 img.className="detail-image";

 const title=document.createElement("h2");
 title.textContent=p.name;

 const description=document.createElement("p");
 description.textContent=p.description;

 const price=document.createElement("h3");
 price.style.color="#6366f1";
 price.textContent=money(p.price)+" so'm";

 const heading=document.createElement("h3");
 heading.style.marginTop="20px";
 heading.textContent="Xaridorlar izohlari";

 content.append(img,title,description,price,heading);

 const list=getReviews(id);

 if(!list.length) {
  const empty=document.createElement("p");
  empty.textContent="Hozircha izohlar yo'q.";
  content.appendChild(empty);
 }

 list.forEach(r=>{
  const div=document.createElement("div");
  div.className="review";

  const name=document.createElement("strong");
  name.textContent=r.name+" ";

  const stars=document.createElement("span");
  stars.textContent="⭐".repeat(r.rating);

  const text=document.createElement("p");
  text.textContent=r.text;

  div.append(name,stars,text);
  content.appendChild(div);
 });

 const btn=document.createElement("button");
 btn.className="btn full";
 btn.textContent="Fikr bildirish";
 btn.onclick=()=>openReview(id);
 content.appendChild(btn);

 openModal("detail-modal");
}

// IZOHLAR VA REYTING

function openReview(id) {
 document.getElementById("review-product-id").value=id;
 openModal("review-modal");
}

document.getElementById("review-form").addEventListener("submit",function(e) {
 e.preventDefault();

 const id=Number(document.getElementById("review-product-id").value);
 const name=document.getElementById("review-name").value.trim();
 const text=document.getElementById("review-text").value.trim();
 const rating=Number(document.getElementById("review-rating").value);

 if(!products.some(p=>p.id===id) || !name || !text) return;

 if(!Array.isArray(reviews[id])) reviews[id]=[];

 reviews[id].push({name,text,rating});
 saveData();

 this.reset();
 closeModal("review-modal");
 filterProducts();
 updateFavorites();
 showDetails(id);
});

// SAVATCHA

function addToCart(id) {
 const p=products.find(x=>x.id===id);
 if(!p) return;

 const existing=cart.find(x=>x.id===id);

 if(existing) existing.quantity++;
 else cart.push({...p,quantity:1});

 saveData();
 renderCart();
}

function changeQuantity(id,amount) {
 const item=cart.find(x=>x.id===id);
 if(!item) return;

 item.quantity+=amount;
 if(item.quantity<=0) removeFromCart(id);

 saveData();
 renderCart();
}

function removeFromCart(id) {
 cart=cart.filter(x=>x.id!==id);
 saveData();
 renderCart();
}

function toggleCart() {
 document.getElementById("cart-panel").classList.toggle("active");
 document.getElementById("cart-overlay").classList.toggle("active");
}

function getTotals() {
 const total=cart.reduce((s,x)=>s+x.price*x.quantity,0);
 const percent=promoCodes[activePromo]||0;
 const discount=Math.round(total*percent/100);
 return {total,discount,final:total-discount};
}

function renderCart() {
 const box=document.getElementById("cart-items");
 box.innerHTML="";

 let count=0;
 cart.forEach(item=>{
  count+=item.quantity;

  const div=document.createElement("div");
  div.className="cart-item";

  const info=document.createElement("div");
  const title=document.createElement("strong");
  title.textContent=item.name;

  const price=document.createElement("p");
  price.textContent=money(item.price)+" so'm";

  const minus=document.createElement("button");
  minus.textContent="−";
  minus.onclick=()=>changeQuantity(item.id,-1);

  const quantity=document.createElement("span");
  quantity.textContent=" "+item.quantity+" ";

  const plus=document.createElement("button");
  plus.textContent="+";
  plus.onclick=()=>changeQuantity(item.id,1);

  info.append(title,price,minus,quantity,plus);

  const remove=document.createElement("button");
  remove.textContent="🗑️";
  remove.onclick=()=>removeFromCart(item.id);

  div.append(info,remove);
  box.appendChild(div);
 });

 if(!cart.length) box.textContent="Savatcha bo'sh.";

 document.getElementById("cart-count").textContent=count;

 const totals=getTotals();
 document.getElementById("total-price").textContent=money(totals.total);
 updatePromo();
}

// PROMOKODLAR

function applyPromo() {
 const code=document.getElementById("promo-code").value.trim().toUpperCase();
 const message=document.getElementById("promo-message");

 if(!cart.length) {
  message.textContent="Avval savatchaga mahsulot qo'shing!";
  return;
 }

 if(!Object.hasOwn(promoCodes,code)) {
  activePromo="";
  message.textContent="❌ Promokod noto'g'ri!";
 } else {
  activePromo=code;
  message.textContent="✅ "+promoCodes[code]+"% chegirma qo'llanildi!";
 }

 updatePromo();
}

function updatePromo() {
 const totals=getTotals();

 document.getElementById("discount-price").textContent=money(totals.discount);
 document.getElementById("final-price").textContent=money(totals.final);
}

// BUYURTMA

function openCheckout() {
 if(!cart.length) {
  alert("Savatchangiz bo'sh!");
  return;
 }

 document.getElementById("checkout-total").textContent=money(getTotals().final);
 toggleCart();
 openModal("checkout-modal");
}

document.getElementById("order-form").addEventListener("submit",function(e) {
 e.preventDefault();

 if(!cart.length) return;

 const name=document.getElementById("customer-name").value.trim();
 const phone=document.getElementById("customer-phone").value.trim();
 const address=document.getElementById("customer-address").value.trim();
 const note=document.getElementById("customer-note").value.trim();

 if(!name || !phone || !address) return;

 const totals=getTotals();

 const order={
  id:Date.now(),
  name,phone,address,note,
  items:cart.map(x=>({
   id:x.id,
   name:x.name,
   price:x.price,
   quantity:x.quantity
  })),
  total:totals.final,
  discount:totals.discount,
  promo:activePromo,
  status:"Qabul qilindi",
  date:new Date().toLocaleString("uz-UZ")
 };

 orders.push(order);
 cart=[];
 activePromo="";

 document.getElementById("promo-code").value="";
 document.getElementById("promo-message").textContent="";

 saveData();
 renderCart();

 this.reset();
 closeModal("checkout-modal");

 alert("Rahmat, "+name+"! Buyurtmangiz saqlandi.");
});

// MAHSULOTLARNI SOLISHTIRISH

function addCompare(id) {
 const p=products.find(x=>x.id===id);
 if(!p) return;

 if(compareProducts.some(x=>x.id===id)) {
  alert("Bu mahsulot tanlangan!");
  return;
 }

 if(compareProducts.length>=3) {
  alert("Faqat 3 ta mahsulot tanlash mumkin!");
  return;
 }

 compareProducts.push(p);
 renderCompare();

 alert("Solishtirishga qo'shildi!");
}

function removeCompare(id) {
 compareProducts=compareProducts.filter(x=>x.id!==id);
 renderCompare();
}

function renderCompare() {
 const list=document.getElementById("compare-list");
 const result=document.getElementById("compare-result");

 list.innerHTML="";
 result.innerHTML="";

 compareProducts.forEach(p=>{
  const card=document.createElement("div");
  card.className="compare-card";

  const img=document.createElement("img");
  img.src=p.image;

  const title=document.createElement("h3");
  title.textContent=p.name;

  const button=document.createElement("button");
  button.textContent="O'chirish";
  button.onclick=()=>removeCompare(p.id);

  card.append(img,title,button);
  list.appendChild(card);
 });

 if(compareProducts.length<2) {
  result.textContent="Solishtirish uchun kamida 2 ta mahsulot tanlang.";
  return;
 }

 const table=document.createElement("table");
 table.className="compare-table";

 const rows=[
  ["Xususiyat",...compareProducts.map(p=>p.name)],
  ["Narxi",...compareProducts.map(p=>money(p.price)+" so'm")],
  ["Reyting",...compareProducts.map(p=>averageRating(p).toFixed(1)+" ⭐")],
  ["Kategoriya",...compareProducts.map(p=>p.category)],
  ["Chegirma",...compareProducts.map(p=>Math.round((p.oldPrice-p.price)/p.oldPrice*100)+"%")],
  ["Tavsif",...compareProducts.map(p=>p.description)]
 ];

 rows.forEach(row=>{
  const tr=document.createElement("tr");
  row.forEach((value,i)=>{
   const cell=document.createElement(i===0?"th":"td");
   cell.textContent=value;
   tr.appendChild(cell);
  });
  table.appendChild(tr);
 });

 result.appendChild(table);
}

// MODALLAR

function openModal(id) {
 document.getElementById(id).classList.add("active");
}

function closeModal(id) {
 document.getElementById(id).classList.remove("active");
}

document.querySelectorAll(".modal").forEach(modal=>{
 modal.addEventListener("click",e=>{
  if(e.target===modal) modal.classList.remove("active");
 });
});
});

// SAYTNI ISHGA TUSHIRISH

renderProducts();
renderCart();
updateFavorites();
renderCompare();
