# Ex01 Portfolio

## Date: 27/04/2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM

### index.html

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KEERTHIVASAN S - Portfolio</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

  <header>
    <h1>KEERTHIVASAN S</h1>
    <p>Aspiring Data Scientist | Python | SQL | Machine Learning</p>

    <div class="links">
      <a href="mailto: ikeerthivasanswaminathan@gmail.com">Email</a>
      <a href="https://github.com/ikeerthivasanswaminathan">GitHub</a>
      <a href="https://linkedin.com/in/ikeerthivasanswaminathan">LinkedIn</a>
    </div>
  </header>

  <section>
    <h2>Summary</h2>
    <p>
      Aspiring Data Scientist with hands-on experience in Python, SQL, and data analysis.
      Strong foundation in machine learning, data preprocessing, and predictive modeling.
      Interested in solving real-world problems using AI and data-driven approaches.
    </p>
  </section>

  <section>
    <h2>Machine Learning Skills</h2>
    <ul>
      <li>Regression, Classification, Clustering</li>
      <li>Python Libraries: Pandas, NumPy, Matplotlib, Scikit-learn</li>
      <li>Feature Engineering, Model Evaluation, Overfitting Handling</li>
    </ul>
  </section>

  <section>
    <h2>Projects</h2>

    <div class="card">
      <h3>SIH 1555 – Virtual Herbal Garden (AYUSH)</h3>
      <p>AI-based recommendation system for medicinal plants using user input and ML techniques.</p>
    </div>

    <div class="card">
      <h3>Real-Time Bus Tracking System</h3>
      <p>GPS-based tracking system with ETA prediction using Python and basic ML models.</p>
    </div>

  </section>

  <section>
    <h2>Experience</h2>

    <div class="card">
      <h3>Data Analyst Intern – Larsen & Toubro (FAST)</h3>
      <p>Worked on SQL queries, Power BI dashboards, ETL automation, and data cleaning pipelines.</p>
    </div>

    <div class="card">
      <h3>Network Engineer Intern – Ramco Cements</h3>
      <p>Handled networking devices, firewall monitoring, and system security optimization.</p>
    </div>

  </section>

  <section>
    <h2>Education</h2>
    <p><b>B.Tech – Saveetha Engineering College</b> (2023–2027)</p>
    <p> <b> Higher Secondary – Velammal Vidyalaya</b> (2021–2023) </p>
  </section>

  <section>
    <h2>Skills</h2>
    <p>Python, Java, C, SQL, Power BI, AWS, GitHub, Machine Learning</p>
  </section>

  <footer>
    <p>© 2026 KEERTHIVASAN S | Portfolio</p>
  </footer>

</body>
</html>
```

### style.css

```
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f4f6f9;
  color: #333;
}

header {
  background: #1f3c88;
  color: white;
  text-align: center;
  padding: 40px 20px;
}

header h1 {
  margin: 0;
  font-size: 32px;
}

.links a {
  color: #fff;
  margin: 0 10px;
  text-decoration: none;
  font-weight: bold;
}

section {
  width: 80%;
  margin: 20px auto;
  background: white;
  padding: 20px;
  border-radius: 10px;
}

h2 {
  color: #1f3c88;
  border-bottom: 2px solid #eee;
  padding-bottom: 5px;
}

.card {
  background: #f9f9f9;
  padding: 15px;
  margin: 10px 0;
  border-left: 4px solid #1f3c88;
  border-radius: 5px;
}

ul {
  line-height: 1.8;
}

footer {
  text-align: center;
  padding: 15px;
  background: #1f3c88;
  color: white;
  margin-top: 20px;
}
```

## OUTPUT

<img width="1919" height="1079" alt="ex1op1" src="https://github.com/user-attachments/assets/0d39f2df-8f27-4477-a417-7af4aa662a55" />

<img width="1919" height="1079" alt="ex1op2" src="https://github.com/user-attachments/assets/4e43bed4-87ee-4c30-a38f-953f9c05eddf" />

## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
