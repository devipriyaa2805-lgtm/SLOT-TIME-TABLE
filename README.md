# EX.NO: 04 Slot Time Table

## Date: 03-12-2026

## AIM:

To write a html webpage page to display your slot timetable.

## ALGORITHM:

### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM:

{% load static %}
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weekly Slot Timetable</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #eeeaf5;
            color: #39334b;
            margin: 0;
            padding: 25px 15px;
        }

        .container {
            max-width: 1150px;
            margin: auto;
            padding: 25px 30px;
            background: white;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 8px 25px rgba(45, 30, 70, 0.12);
        }

        .logo {
            width: 420px;
            height: 145px;
            object-fit: contain;
            display: block;
            margin: 0 auto 5px;
        }

        h1 {
            color: #49346d;
            font-size: 29px;
            letter-spacing: 1px;
            margin: 8px 0 12px;
        }

        h2 {
            color: #70518f;
            margin: 22px 0;
            letter-spacing: 1px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px auto 35px;
            background: white;
        }

        th {
            background: #594078;
            color: white;
            padding: 17px;
            font-size: 16px;
            border: 1px solid #594078;
        }

        td {
            padding: 16px;
            border: 1px solid #e1dce9;
            font-size: 15px;
            background: #fcfbfe;
        }

        td:first-child {
            vertical-align: middle;
        }

        .monday {
            background: #d99bb6;
            color: #48243b;
            font-weight: bold;
        }

        .tuesday {
            background: #91a9d8;
            color: #203454;
            font-weight: bold;
        }

        .wednesday {
            background: #91bea5;
            color: #234c39;
            font-weight: bold;
        }

        .thursday {
            background: #e6ad83;
            color: #60351f;
            font-weight: bold;
        }

        .friday {
            background: #e4c36d;
            color: #59420e;
            font-weight: bold;
        }

        .saturday {
            background: #aa91cf;
            color: #39264f;
            font-weight: bold;
        }

        tr:hover td:not([class]) {
            background: #f0ebf8;
        }

        .footer {
            margin-top: 35px;
            padding: 20px;
            background: #594078;
            color: white;
            border-radius: 12px;
        }

        .footer h3 {
            color: white;
            letter-spacing: 1px;
        }

        .footer p {
            color: #eee5f8;
        }

        @media (max-width: 650px) {
            body {
                padding: 10px;
            }

            .container {
                padding: 12px;
                overflow-x: auto;
            }

            .logo {
                width: 300px;
                height: 110px;
            }

            table {
                min-width: 650px;
            }

            h1 {
                font-size: 21px;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <img src="{% static 'home/college_logo.png' %}"
         alt="Saveetha Engineering College Logo"
         class="logo">

    <h1>SAVEETHA ENGINEERING COLLEGE</h1>

    <h2>WEEKLY SLOT TIMETABLE (MONDAY - SATURDAY)</h2>

    <table>

        <tr>
            <th>DAY</th>
            <th>TIMINGS</th>
            <th>COURSE</th>
        </tr>

        <!-- MONDAY -->

        <tr>
            <td rowspan="4" class="monday">Monday</td>
            <td>8:00 - 9:30</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <td>9:45 - 11:15</td>
            <td>Python Programming</td>
        </tr>

        <tr>
            <td>1:15 - 2:45</td>
            <td>Japanese</td>
        </tr>

        <tr>
            <td>3:00 - 4:30</td>
            <td>Web Application Development</td>
        </tr>

        <!-- TUESDAY -->

        <tr>
            <td rowspan="2" class="tuesday">Tuesday</td>
            <td>9:45 - 11:15</td>
            <td>Calculus and Matrix Algebra</td>
        </tr>

        <tr>
            <td>1:15 - 2:45</td>
            <td>Calculus and Matrix Algebra</td>
        </tr>

        <!-- WEDNESDAY -->

        <tr>
            <td rowspan="2" class="wednesday">Wednesday</td>
            <td>8:00 - 9:30</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td>3:00 - 4:30</td>
            <td>Engineering Mechanics and Product Development</td>
        </tr>

        <!-- THURSDAY -->

        <tr>
            <td rowspan="4" class="thursday">Thursday</td>
            <td>8:00 - 9:30</td>
            <td>Python Programming</td>
        </tr>

        <tr>
            <td>9:30 - 11:15</td>
            <td>Japanese</td>
        </tr>

        <tr>
            <td>1:15 - 2:45</td>
            <td>Career Development Skills</td>
        </tr>

        <tr>
            <td>3:00 - 4:30</td>
            <td>Engineering Mechanics and Product Development</td>
        </tr>

        <!-- FRIDAY -->

        <tr>
            <td class="friday">Friday</td>
            <td>8:00 - 9:30</td>
            <td>Web Development</td>
        </tr>

        <!-- SATURDAY -->

        <tr>
            <td rowspan="3" class="saturday">Saturday</td>
            <td>8:00 - 9:30</td>
            <td>Python Programming</td>
        </tr>

        <tr>
            <td>9:45 - 11:15</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <td>1:15 - 2:45</td>
            <td>Basic Electrical, Electronics and Measurement Engineering (BEEE)</td>
        </tr>

    </table>

    <div class="footer">

        <h3>DESIGNED BY DEVI PRIYA</h3>

        <p>Department of Computer Science and Engineering</p>

        <p>Saveetha Engineering College</p>

        <p>© 2026 All Rights Reserved</p>

    </div>

</div>

</body>
</html>


## OUTPUT:

<img width="1635" height="1015" alt="timetable-output png" src="https://github.com/user-attachments/assets/98fa62c8-3e4a-4438-99e5-2f0e551f7084" />

## RESULT:
The program for creating slot timetable using basic HTML tags is executed successfully.
