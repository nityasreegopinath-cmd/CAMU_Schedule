# Ex08 CAMU Schedule using Bootstrap
## Date: 02.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
camu.html

<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>

    <center>
        <p><b>SLOT TIME TABLE - G Nitya Sree (26012026)</b></p>
        <table class="table" border="3" cellspacing="3" cellpadding="8" bgcolor="cyan">
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>8-9:30</th>
                <th>9:45-11:15</th>
                <th>11:30-1</th>
                <th>1:15-2:45</th>
                <th>3-4:30</th>
            </tr>
            <tr class="bg-warning" align="center">
                <th bgcolor="yellow">MONDAY</th>
                <td>DE</td>
                <td>FWAD</td>
                <td>LUNCH</td>
                <td colspan="2">FREE SLOT</td>
            </tr>
            <tr class="bg-success" align="center">
                <th bgcolor="yellow">TUESDAY</th>
                <td>FREE SLOT</td>
                <td>CDS</td>
                <td>LUNCH</td>
                <td>FWAD</td>
                <td>FREE SLOT</td>
            </tr>
            <tr class="bg-warning" align="center">
                <th bgcolor="yellow">WEDNESDAY</th>
                <td>FWAD</td>
                <td>FREE SLOT</td>
                <td>LUNCH</td>
                <td>FREE SLOT</td>
                <td>PY</td>
            </tr>
            <tr class="bg-success" align="center">
                <th bgcolor="yellow">THURSDAY</th>
                <td>ENG</td>
                <td>SNMD</td>
                <td>LUNCH</td>
                <td>JAP</td>
                <td>FREE SLOT</td>
            </tr>
            <tr class="bg-warning" align="center">
                <th bgcolor="yellow">FRIDAY</th>
                <td>SNMD</td>
                <td>FREE SLOT</td>
                <td>LUNCH</td>
                <td>JAP</td>
                <td>PY</td>
            </tr>
             <tr class="bg-success" align="center">
                <th bgcolor="yellow">SATURDAY</th>
                <td>FREE SLOT</td>
                <td>DE</td>
                <td>LUNCH</td>
                <td>ENG</td>
                <td>PY</td>
            </tr>
        </table>

        <br><br>

        <table class="table table-hover" border="2" cellspacing="3" cellpadding="6">
            <tr>
                <th class="bg-primary">S. No.</th>
                <th class="bg-primary">Subject Code</th>
                <th class="bg-primary">Subject Name</th>
            </tr>
            <tr>
                <td align="center">1.</td>
                <td align="center">19AI414</td>
                <td>FUNDAMENTALS OF WEB APPLICATION AND DEVELOPMENT (FWAD)</td>
            </tr>
            <tr>
                <td align="center">2.</td>
                <td align="center">19EE404</td>
                <td>DIGITAL ELECTRONICS (DE)</td>
            </tr>
            <tr>
                <td align="center">3.</td>
                <td align="center">19AI301</td>
                <td>PYTHON PROGRAMMING (PY)</td>
            </tr>
            <tr>
                <td align="center">4.</td>
                <td align="center">SH2211</td>
                <td>STATISTICS AND NUMERICAL METHODS (SNMD)</td>
            </tr>
            <tr>
                <td align="center">5.</td>
                <td align="center">SH6708</td>
                <td>CAREER DEVELOPMENT SKILLS (CDS)</td>
            </tr>
            <tr>
                <td align="center">6.</td>
                <td align="center">SH1011</td>
                <td>COMMUNICATIVE ENGLISH (ENG)</td>
            </tr>
            <tr>
                <td align="center">7.</td>
                <td align="center">SH5624</td>
                <td>JAPANESE (JAP)</td>
        </table>
    </center>

</body>
</html>

```
## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
