# Ex08 CAMU Schedule using Bootstrap
## Date:
14/12/26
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
bootstrap.html
```
<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>

    <center>
        <p><b>SLOT TIME TABLE ELAKKYA SRI SM (26005879)</b></p>
        <table class="table table-bordered table-hover">
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>8-9:30</th>
                <th>9:45-11:15</th>
                <th>11:30-1</th>
                <th>1:15-2:45</th>
                <th>3-4:30</th>
            </tr>
            <tr align="center">
                <th class="bg-primary">MONDAY</th>
                <td>FREE SLOT</td>
                <td>FWAD</td>
                <td>LUNCH</td>
                <td colspan="2">FREE SLOT</td>
            </tr>
            <tr align="center">
                <th class="bg-primary">TUESDAY</th>
                <td>FREE SLOT</td>
                <td>CA</td>
                <td>LUNCH</td>
                <td>FWAD</td>
                <td>FREE SLOT</td>
            </tr>
            <tr align="center">
                <th class="bg-primary">WEDNESDAY</th>
                <td>FWAD</td>
                <td>FREE SLOT</td>
                <td>LUNCH</td>
                <td>FREE SLOT</td>
                <td>PY</td>
            </tr>
            <tr align="center">
                <th class="bg-primary">THURSDAY</th>
                <td>CA</td>
                <td>SNMD</td>
                <td>LUNCH</td>
                <td>CDS</td>
                <td>FREE SLOT</td>
            </tr>
            <tr align="center">
                <th class="bg-primary">FRIDAY</th>
                <td colspan="2">FREE SLOT</td>
                <td>LUNCH</td>
                <td>FREE SLOT</td>
                <td>PY</td>
            </tr>
             <tr align="center">
                <th class="bg-primary">SATURDAY</th>
                <td colspan="2">EDM</td>
                <td>LUNCH</td>
                <td>SNMD</td>
                <td>PY</td>
            </tr>
        </table>

        <br><br>

        <table class="table table-bordered">
            <tr class="bg-primary">
                <th>S. No.</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <td align="center">1.</td>
                <td align="center">19AI414</td>
                <td> FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT (FWAD)</td>
            </tr>
            <tr>
                <td align="center">2.</td>
                <td align="center">19CS305</td>
                <td>COMPUTER ARCHITECTURE (CA)</td>
            </tr>
            <tr>
                <td align="center">3.</td>
                <td align="center">19AI301</td>
                <td>PYTHON PROGRAMMING (PY)</td>
            </tr>
            <tr>
                <td align="center">4.</td>
                <td align="center">19MA211</td>
                <td>STATISTICS AND NUMERICAL METHODS (SNMD)</td>
            </tr>
            <tr>
                <td align="center">5.</td>
                <td align="center">19EY708</td>
                <td>CAREER DEVELOPMENT SKILLS (CDS)</td>
            </tr>
            <tr>
                <td align="center">6.</td>
                <td align="center">19AI303</td>
                <td> ENGINEERING DESIGN AND MODELLING (EDM)</td>
            </tr>
        </table>
    </center>

</body>
</html>
```

## OUTPUT:

![alt text](image.png)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
