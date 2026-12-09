# Ex08 CAMU Schedule using Bootstrap
## Date: 08/12/2026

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
<html>
    <head>
        <title> Time Table </title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h2>RAJAMARUTHU M 26014342  SLOT TIMETABLE </h2>
        <table  class="table table-drak table-hover table-bordered">
            <tr class="bg-danger">
                <th class="bg-primary">Day/Time</th>
                <th>8:00-9:30</th>
                <th>9:45-11:14</th>
                <th>11:30-12:15</th>
                <th>12:15-1:00</th>
                <th>1:15-2:45</th>
                <th>3:00-4:30</th>
            </tr>
            <tr class="bg-info">
                <th class="bg-primary">Monday</th>
                <td>-</td>
                <td>FWAD</td>
                <td>Mentor meet</td>
                <td>Lunch</td>
                <td>-</td>
                <td>EMPD</td>
            </tr>
            <tr class="bg-info">
                <th class="bg-primary">Tuesday</th>
                <td  >EDM</td>
                <td  >EDM</td>
                <td  >Mentor Meet</td>
                <td  >Lunch</td>
                <td  >FWAD</td>
                <td  >-</td>
                
            </tr>
            <tr class="bg-info">
                <th class="bg-primary">Wednesday</th>
                <td  >FWAD</td>
                <td  >-</td>
                <td  >Mentor Meet</td>
                <td  >Lunch</td>
                <td  >-</td>
                <td  >Python</td>
            </tr>
            <tr class="bg-info">
                <th class="bg-primary">Thursday</th>
                <td  >PB</td>
                <td  >Python</td>
                <td  >Mentor Meet</td>
                <td  >Lunch</td>
                <td  >-</td>
                <td>-</td>
            </tr>
            <tr class="bg-info">
                 <th class="bg-primary">Friday</th>
                 <td>STAT</td>
                 <td>-</td>
                 <td>Mentor Meet</td>
                 <td>Lunch</td>
                 <td>-</td>
                 <td>BEEE</td>
            </tr>
            <tr class="bg-info">
                <th class="bg-primary">Saturday</th>
                <td>Python</td>
                <td>STAT</td>
                <td>-</td>
                <td>Lunch</td>
                <td>PB</td>
                <td>EMPD</td>
            </tr>
        </table>

            <br>
        <table class="table table-drak table-hover table-striped table-bordered">
            <tr  >
                <th>S.NO</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <th>1.</th>
                <th >19AI414</th>
                <th >FWAD-Fundamentals of Web Application Development</th>
            </tr>
            <tr>
                <th>2.</th>
                <th >19AI302</th>
                <th >EDM-Engineering Design And Modeling</th>
            </tr>
            <tr>
                <th>3.</th>
                <th >19AI303</th>
                <th >EMPD-Engineering Mechanics And Product Development</th>
            </tr>
            <tr>
                <th>4.</th>
                <th >19EE305</th>
                <th >BEEE-Basic Electrical,Electronics And Measurement Engineering</th>
            </tr>
            <tr>
                <th>5.</th>
                <th >19EN105</th>
                <th >PB-Public Speaking</th>
            </tr>
            <tr>
                <th>6.</th>
                <th >19AI301</th>
                <th >Python-Python Programming</th>
            </tr>
            <tr>
                <th>7.</th>
                <th >19MA211</th>
                <th >STAT-Statistics And Numerical Methods</th>
            </tr>
        </table>
    </body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
