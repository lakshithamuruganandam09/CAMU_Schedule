# Ex08 CAMU Schedule using Bootstrap
## Date:3/12/26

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
        <title>timetable</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
<body>



<h2 align="center">SLOT TIME TABLE - LAKSHITHA M (26018363) </h2>

  <table class="table table-dark">

    <tr class="bg-warning">
      <th >Day/Time</th>
      <th >Monday</th>
      <th >Tuesday</th>
      <th >Wednesday</th>
      <th >Thursday</th>
      <th>Friday</th>
      <th>Saturday</th>
    </tr>
   
    <tr class="bg-danger">
      <td >8:00 - 9:30</td>
      <td>SNM</td>
      <td>PYTHON</td>
      <td>SNM</td>
      <td>FREE SLOT</td>
      <td>MAT</td>
      <td>MAT</td>
    </tr>
    <tr class="bg-primary">
      <td >9:45 - 11:15</td>
      <td>MAT</td>
      <td>FWAD</td>
      <td colspan="2">FREE SLOT</td>
      <td>FWAD</td>
      <td>FREE SLOT</td>
    </tr>
    <tr class="bg-danger">
      <td >11:15 - 1:15</td>
      <td colspan="8" align="center">L U N C H</td>
    </tr>
    <tr class="bg-primary">
      <td  >1:15 - 2:45</td>
      <td>FWAD</td>
      <td>EMPD</td>
      <td>EDM</td>
      <td>EDM</td>
      <td colspan="2">FREE SLOT</td>
      <td></td>
    </tr>
    <tr class="bg-warning">
      <td >3:00 - 4:30</td>
      <td>PYTHON</td>
      <td>FREE SLOT</td>
      <td>EMPD</td>
      <td>EMPD</td>
      <td>BEEE</td>
      <td>FREE SLOT</td>
    </tr>
</table>
    <br>
  <table class="table table-dark" >
    <tr class="bg-warning">
      <th>S. No</th>
      <th>Subject Code</th>
      <th>Subject Name</th>
    </tr>
    <tr class="bg-danger">
      <td >1</td>
      <td >19MA211</td>
      <td>Statistics and Numerical Methods (SNM)</td>
    </tr>
    <tr class="bg-primary">
      <td >2</td>
      <td >19MA220</td>
      <td>Mathematics for AI (MAT)</td>
    </tr>
    <tr class="bg-warning" >

      <td >3</td>
      <td>19AI414</td>
      <td>Fundamentals of Web Application Development (FWAD)</td>
    </tr>
    <tr class="bg-danger">
      <td >4</td>
      <td >19AI301</td>
      <td>Python Programming (PYTHON)</td>
    </tr>
    <tr  class="bg-primary">
      <td >5</td>
      <td >19AI303</td>
      <td>Engineering Mechanics and Product Development</td>
    <tr class="bg-warning">
      <td>6</td>
       
      <td >19AI302</td>
      <td>Engineering Design and Modelling (EDM)</td>
    </tr>
    <tr class="bg-danger">
      <td >7</td>
      <td >19EE305</td>
      <td>Basic Electrical, Electronics and Measurement Engineering (BEEE)</td>
    </tr>

  </table>
  ```

## OUTPUT:
![alt text](<Screenshot (58).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
