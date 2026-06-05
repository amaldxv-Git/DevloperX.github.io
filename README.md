
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="style.css">
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DeveloperX</title>

<style>
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#0d1117;
    color:white;
    overflow:hidden;
}

header{
    background:#161b22;
    padding:15px;
    text-align:center;
}

button{
    padding:10px 20px;
    margin:5px;
    border:none;
    border-radius:5px;
    cursor:pointer;
}

.content{
    display:none;
    text-align:center;
    padding:40px;
}

.active{
    display:block;
}

a{
    color:#00e5ff;
    text-decoration:none;
}
</style>

<script>
function showPage(id){
    document.querySelectorAll('.content').forEach(
        page => page.classList.remove('active')
    );
    document.getElementById(id).classList.add('active');
}
</script>

</head>
<body>

<header>
    <button onclick="showPage('home')">Home</button>
    <button onclick="showPage('about')">About</button>
    <button onclick="showPage('contact')">Contact</button>
</header>

<div id="home" class="content active">
    <h1>DeveloperX</h1>
    <p>Welcome to my website.</p>

   <button class="explore-btn" onclick="window.location.href='explore.html'">
    Explore
</button>
</div>

<div id="about" class="content">
    <h1>About</h1>
    <p>
        Website under development All managed by Amaldev
    </p>
</div>

<div id="contact" class="content">
    <h1>Contact</h1>

    <p>
        <a href="https://www.instagram.com/amal.dxv?igsh=MTBqb29sZGI4NGQybw==" target="_blank">
            Instagram (@amal.dxv)
        </a>
    </p>
</div>

</body>
</html>
