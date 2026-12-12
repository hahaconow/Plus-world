# Plus-world
Fun
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Plus World™</title>

<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:white;font-family:Arial,sans-serif}
header{height:65px;background:#080808;display:flex;align-items:center;justify-content:space-between;padding:0 5%;position:sticky;top:0;z-index:10}
.logo{font-size:23px;font-weight:900;color:#ff6500}
nav{display:flex;gap:8px;flex-wrap:wrap}
button{border:0;border-radius:5px;padding:12px 17px;font-weight:bold;cursor:pointer}
nav button{background:transparent;color:white}
nav button:hover{color:#ff6500}
.orange{background:#ff6500;color:black}
.black{background:black;color:#ff6500}
.page{display:none;min-height:75vh}
.page.active{display:block}
.hero{background:linear-gradient(130deg,#ff8500,#ff4b00);color:black;text-align:center;padding:85px 20px}
.hero h1{font-size:48px;margin:15px}
.hero p{font-size:17px}
.hero button{margin:10px}
.section{padding:65px 6%;text-align:center}
.section h1{font-size:30px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:18px;margin-top:35px}
.card{background:#202020;border:1px solid #303030;border-radius:10px;padding:25px 18px;text-align:left}
.card h3{color:#ff7500}
.card p{color:#aaa;line-height:1.6}
.category{height:145px;display:flex;align-items:end;background:linear-gradient(145deg,#633b17,#111);padding:15px}
.category:nth-child(2){background:linear-gradient(145deg,#533078,#111)}
.category:nth-child(3){background:linear-gradient(145deg,#244c65,#111)}
.category:nth-child(4){background:linear-gradient(145deg,#702c43,#111)}
.category:nth-child(5){background:linear-gradient(145deg,#34552b,#111)}
.price{max-width:380px;margin:30px auto;background:#202020;border:1px solid #444;border-radius:12px;padding:30px}
.price h1{color:#ff6500;font-size:43px}
.price p{color:#ccc}
.faq{max-width:700px;margin:12px auto;background:#202020;border-bottom:1px solid #444;text-align:left}
.faq button{width:100%;background:#202020;color:white;text-align:left;font-size:16px}
.answer{display:none;padding:15px;color:#bbb}
.settings{max-width:450px;margin:auto;background:#202020;padding:25px;border-radius:10px;text-align:left}
input{width:100%;padding:13px;margin:10px 0 20px;background:#111;border:1px solid #555;color:white;border-radius:5px}
footer{background:#080808;padding:35px;text-align:center;color:#aaa}
footer button{background:transparent;color:#ff6500}
@media(max-width:600px){
 header{height:auto;align-items:flex-start;flex-direction:column;padding:15px}
 nav{margin-top:12px}
 .hero h1{font-size:34px}
 .section{padding:40px 5%}
}
</style>
</head>

<body>

<header>
<div class="logo">PLUS WORLD™</div>
<nav>
<button onclick="go('home')">Home</button>
<button onclick="go('features')">Features</button>
<button onclick="go('categories')">Explore</button>
<button onclick="go('pricing')">Pricing</button>
<button onclick="go('faq')">FAQ</button>
<button onclick="go('account')">Account</button>
</nav>
</header>

<!-- HOME PAGE -->
<div id="home" class="page active">

<section class="hero">
<h1>PLUS WORLD™</h1>
<h2>Unlimited Entertainment</h2>
<p>Discover new experiences and the latest updates.</p>
<button class="black" onclick="go('pricing')">Explore Premium</button>
<button class="black" onclick="go('features')">See Features</button>
<h3>★ PREMIUM EXPERIENCE</h3>
</section>

<section class="section">
<h1>Why Choose Plus World?</h1>
<p>Discover the features of our platform.</p>
<div class="grid">
<div class="card"><h3>4K Ultra HD</h3><p>High-quality visual presentation.</p></div>
<div class="card"><h3>Unlimited Access</h3><p>Explore the available features.</p></div>
<div class="card"><h3>Daily Updates</h3><p>Discover new announcements.</p></div>
<div class="card"><h3>New Features</h3><p>More improvements coming soon.</p></div>
<div class="card"><h3>Multi-device</h3><p>Responsive mobile and desktop design.</p></div>
<div class="card"><h3>7-Day Offer</h3><p>Promotional trial concept.</p></div>
</div>
</section>

<section class="section">
<h1>Explore Categories</h1>
<div class="grid">
<div class="card category" onclick="go('coming')"><h3>Technology</h3></div>
<div class="card category" onclick="go('coming')"><h3>Gaming</h3></div>
<div class="card category" onclick="go('coming')"><h3>Creative</h3></div>
<div class="card category" onclick="go('coming')"><h3>Entertainment</h3></div>
<div class="card category" onclick="go('coming')"><h3>Premium</h3></div>
</div>
</section>

<section class="section">
<h1>Simple Pricing</h1>
<p>Explore our promotional plan.</p>
<div class="price">
<h2>Plus World Premium</h2>
<p>Regular price</p>
<h1>FREE</h1>
<p>7-day promotional offer concept</p>
<hr>
<p>✓ Premium interface</p>
<p>✓ 4K visual theme</p>
<p>✓ Account settings</p>
<p>✓ Latest updates</p>
<button class="orange" onclick="go('account')">Create Account</button>
</div>
</section>

<section class="section">
<h1>Frequently Asked Questions</h1>
<div class="faq">
<button onclick="toggle(this)">What is Plus World? ＋</button>
<div class="answer">A modern entertainment website concept.</div>
</div>
<div class="faq">
<button onclick="toggle(this)">Is it free? ＋</button>
<div class="answer">This website demonstration is free.</div>
</div>
<div class="faq">
<button onclick="toggle(this)">Can I create an account? ＋</button>
<div class="answer">The account page is available as a front-end demonstration.</div>
</div>
<div class="faq">
<button onclick="toggle(this)">When are new updates coming? ＋</button>
<div class="answer">Updates will be announced on the website.</div>
</div>
</section>

</div>

<!-- FEATURES PAGE -->
<div id="features" class="page">
<section class="section">
<h1>Our Features</h1>
<div class="grid">
<div class="card"><h3>4K Ultra HD</h3><p>High-quality interface.</p></div>
<div class="card"><h3>Daily Updates</h3><p>Latest announcements.</p></div>
<div class="card"><h3>Premium</h3><p>Premium-style experience.</p></div>
</div>
</section>
</div>

<!-- CATEGORIES PAGE -->
<div id="categories" class="page">
<section class="section">
<h1>Explore Categories</h1>
<div class="grid">
<div class="card"><h3>Technology</h3><button class="orange" onclick="go('coming')">Explore</button></div>
<div class="card"><h3>Gaming</h3><button class="orange" onclick="go('coming')">Explore</button></div>
<div class="card"><h3>Creative</h3><button class="orange" onclick="go('coming')">Explore</button></div>
</div>
</section>
</div>

<!-- PRICING PAGE -->
<div id="pricing" class="page">
<section class="section">
<h1>Premium Membership</h1>
<div class="price">
<h2>Plus World Premium</h2>
<h1>FREE</h1>
<p>7-day promotional offer concept</p>
<button class="orange" onclick="go('account')">Get Started</button>
</div>
</section>
</div>

<!-- FAQ PAGE -->
<div id="faq" class="page">
<section class="section">
<h1>Help Center</h1>
<div class="faq">
<button onclick="toggle(this)">How does the website work? ＋</button>
<div class="answer">Use the navigation buttons to explore the website.</div>
</div>
<div class="faq">
<button onclick="toggle(this)">Is registration available? ＋</button>
<div class="answer">The registration design is a demonstration.</div>
</div>
</section>
</div>

<!-- ACCOUNT PAGE -->
<div id="account" class="page">
<section class="section">
<h1>My Account</h1>
<div class="settings">
<h2>Account Settings</h2>
<label>Username</label>
<input type="text" placeholder="Username">
<label>Email</label>
<input type="email" placeholder="Email address">
<label>Password</label>
<input type="password" placeholder="Password">
<button class="orange" onclick="alert('Demo only: account storage is not connected.')">Save Changes</button>
<button class="black" onclick="alert('Google authentication is not connected.')">Continue with Google</button>
</div>
</section>
</div>

<!-- COMING SOON PAGE -->
<div id="coming" class="page">
<section class="hero">
<h1>Coming Soon!</h1>
<p>Something new is on the way.</p>
<button class="black" onclick="go('home')">Back Home</button>
</section>
</div>

<footer>
<h2 class="logo">PLUS WORLD™</h2>
<p>© 2026 Plus World. All rights reserved.</p>
<button onclick="go('home')">Home</button>
<button onclick="go('faq')">Help</button>
<button onclick="go('account')">Account</button>
</footer>

<script>
function go(id){
document.querySelectorAll('.page').forEach(p=>{
p.classList.remove('active');
});
document.getElementById(id).classList.add('active');
history.pushState({page:id},'', '#'+id);
window.scrollTo(0,0);
}

function toggle(button){
let answer=button.nextElementSibling;
answer.style.display=answer.style.display==='block'?'none':'block';
}

window.addEventListener('popstate',()=>{
let id=location.hash.substring(1)||'home';
if(document.getElementById(id)){
document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
document.getElementById(id).classList.add('active');
}
});
</script>

</body>
</html>
