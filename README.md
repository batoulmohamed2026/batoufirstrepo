<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Website Header</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #f5f5f5;
}

header {
  background: #1f2937;
  padding: 10px 40px;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo img {
  width: 140px;
  height: auto;
}

/* Main Menu */
.nav-links {
  display: flex;
  list-style: none;
  gap: 20px;
}

.nav-links li {
  position: relative;
}

.nav-links li a {
  color: white;
  text-decoration: none;
  padding: 12px 15px;
  display: block;
  transition: 0.3s;
}

/* Change color when mouse moves over the link */
.nav-links li a:hover {
  background: #38bdf8;
  color: #000;
  border-radius: 5px;
}

/* Dropdown Menu (Hidden by default) */
.dropdown {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  background: white;
  min-width: 180px;
  list-style: none;
  border-radius: 5px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.dropdown li a {
  color: #333;
  padding: 10px;
}

.dropdown li a:hover {
  background: #38bdf8;
  color: white;
}

/* Show dropdown when active */
.dropdown.show {
  display: block;
}
.sec {
  width: 100%;
  height: auto;
  justify-content: space-between;
  align-items: center;
  display: flex;
  margin: 30px, 30px, 30px, 100px;
}
.content {
  align-items: center;
  margini:0;
}
.content img {
  width: 400px;
  height: auto;
}
.content h1 {
  font-size: 20px;
  align-content: center;
  margin: 10px;
}
  </style>


<body>

<header>
<nav class="navbar">

    <!-- Logo -->
    <a href="#" class="logo">
        <img src="https://codeyourfuture.io/wp-content/uploads/2019/03/cyf_brand.png" alt="Logo">
    </a>

    <!-- Navigation -->
    <ul class="nav-links">

        <li><a href="#">Home</a></li>

        <li>
            <a href="#" class="menu-btn">About ▼</a>
            <ul class="dropdown">
                <li><a href="#">Company</a></li>
                <li><a href="#">Team</a></li>
                <li><a href="#">History</a></li>
            </ul>
        </li>

        <li>
            <a href="#" class="menu-btn">Services ▼</a>
            <ul class="dropdown">
                <li><a href="#">Web Design</a></li>
                <li><a href="#">Development</a></li>
                <li><a href="#">SEO</a></li>
            </ul>
        </li>

        <li>
            <a href="#" class="menu-btn">Products ▼</a>
            <ul class="dropdown">
                <li><a href="#">Product 1</a></li>
                <li><a href="#">Product 2</a></li>
                <li><a href="#">Product 3</a></li>
            </ul>
        </li>

        <li><a href="#">Contact</a></li>

    </ul>

</nav>
</header>
    <div class="sec">
    <div class="content">
    <h1>West Midlands</h1>
   <img src="https://codeyourfuture.io/wp-content/uploads/2020/02/bir-400x400-1.jpg" alt="first-image">
    </div>
    <div class="content"> 
    <h1>Scotland</h1>
     <img src="https://codeyourfuture.io/wp-content/uploads/2020/02/gla-400x400-1.jpg" alt="sec-image">
       
     </div>
    

    <div class="content">
       <h1>North West</h1>
     <img src="https://codeyourfuture.io/wp-content/uploads/2020/02/man-400x400-1.jpg" alt="third-image">
    </div>
  </div>
  </body>
  </html>
