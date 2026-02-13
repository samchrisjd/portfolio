# Create a portfolio webpage with a minimum of 3 tabs. 

**DATE:** 13-02-2026

**NAME:** SAM CHRIS M

**ROLL NO:** 212224040285

**DEPARTMENT:** CSE

## Aim

To Create a portfolio webpage with a minimum of 3 tabs. 

## Components required

- Visual Studio
- Live Host

## Procedure

1) Open Visual Studio
2) Open New File
3) Create Folder ("portfolio")
4) In portfolio, creat sub folders: (index.html, style.css, script.jss) and program your code for your website in your requirement
5) Save your progress and Check your website previe in Live Host
6) Your Interactive webiste with 3 tabs will be created succesfully.





## index.html PROGRAM CODE in "portfolio" folder:
<img width="1920" height="1200" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/40c197e3-3f1f-4061-956f-d79978f1b893" />


```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>My Portfolio</title>
  <link rel="stylesheet" href="style.css" />
</head>

<body>

  <nav>
    <h2 class="logo">MyPortfolio</h2>
    <ul>
      <li><a onclick="showTab('home')">Home</a></li>
      <li><a onclick="showTab('about')">About</a></li>
      <li><a onclick="showTab('contact')">Contact</a></li>
    </ul>
  </nav>

  <!-- Home -->
  <section id="home" class="tab active">
    <h1>Hi 👋 I'm Sam</h1>
    <p>A passionate Web Developer building simple & useful apps.</p>
  </section>

  <!-- About -->
  <section id="about" class="tab">
    <h1>About Me</h1>
    <p>
      I love creating websites using HTML, CSS, JavaScript and React.
      Currently learning full-stack development 🚀
    </p>
  </section>

  <!-- Contact -->
  <section id="contact" class="tab">
    <h1>Contact Me</h1>
    <p>Email: shreedharkumar146@gmail.com</p>
    <p>Phone: 7806960122</p>
  </section>

  <script src="script.js"></script>
</body>
</html>

```

## style.css Code:
<img width="1920" height="1200" alt="Screenshot (76)" src="https://github.com/user-attachments/assets/00098444-57b7-47a8-b235-161b94fe8b9f" />

```
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  text-align: center;
}

/* Navbar */
nav {
  background: #222;
  color: white;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

ul {
  list-style: none;
  display: flex;
  gap: 20px;
}

a {
  color: white;
  cursor: pointer;
  text-decoration: none;
}

a:hover {
  color: #00d8ff;
}

/* Sections */
.tab {
  display: none;
  padding: 60px;
}

.active {
  display: block;
}

h1 {
  margin-bottom: 20px;
}

``` 

## script.js CODE:
<img width="1920" height="1200" alt="Screenshot (77)" src="https://github.com/user-attachments/assets/d73c5eae-e8f3-4eb0-bd0a-3a491188f83a" />

```
function showTab(id) {
  document.querySelectorAll('.tab').forEach(tab => {
    tab.classList.remove('active');
  });

  document.getElementById(id).classList.add('active');
}
```


## OUTPUT
<img width="1920" height="1200" alt="Screenshot (60)" src="https://github.com/user-attachments/assets/e7248d9a-a614-4a2c-82df-1571f411017b" />
<img width="1920" height="1200" alt="Screenshot (72)" src="https://github.com/user-attachments/assets/4b9e0c16-ecbc-4d1e-8959-47b1fab32a29" />
<img width="1920" height="1200" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/825f008c-e8ce-46a2-ab9a-95e314bbc915" />






## Result

Interactive Portfolio webpage with a minimum of 3 tabs is created succesfully in Visual Studio.

