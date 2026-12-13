# Ex08 CAMU Schedule using Bootstrap
## Date: 13/12/2026
## ref no: 26012370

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Student Schedule</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background: #eef2f7;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background: #172554;
        }

        .navbar-brand {
            color: white;
            font-weight: bold;
        }

        .header {
            background: linear-gradient(120deg, #2563eb, #172554);
            color: white;
            padding: 35px;
            border-radius: 15px;
            margin-top: 25px;
        }

        .info-card {
            background: white;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 3px 10px #ddd;
        }

        .table-container {
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 3px 10px #ddd;
        }

        th {
            background: #172554 !important;
            color: white !important;
            text-align: center;
        }

        td {
            text-align: center;
            vertical-align: middle;
            padding: 18px !important;
        }

        .python { background: #dbeafe; }
        .java { background: #fce7f3; }
        .html { background: #dcfce7; }
        .lab { background: #fef3c7; }
        .lunch { background: #fee2e2; }

        footer {
            background: #172554;
            color: white;
            text-align: center;
            padding: 18px;
            margin-top: 35px;
        }
    </style>
</head>

<body>

<nav class="navbar navbar-expand-lg">
    <div class="container">
        <a class="navbar-brand" href="#">CAMU SCHEDULE</a>
        <span class="text-white">Student Dashboard</span>
    </div>
</nav>

<div class="container">

    <div class="header">
        <h1>Welcome to CAMU!</h1>
        <p>Manage your weekly class schedule easily.</p>
        <button class="btn btn-light">View Timetable</button>
    </div>

    <div class="row g-3 my-4">

        <div class="col-md-4">
            <div class="info-card">
                <h5>Total Subjects</h5>
                <h2 class="text-primary">6</h2>
            </div>
        </div>

        <div class="col-md-4">
            <div class="info-card">
                <h5>Working Days</h5>
                <h2 class="text-success">5</h2>
            </div>
        </div>

        <div class="col-md-4">
            <div class="info-card">
                <h5>Daily Classes</h5>
                <h2 class="text-danger">6</h2>
            </div>
        </div>

    </div>

    <div class="table-container">

        <h3 class="text-center mb-4">📅 Weekly Class Timetable</h3>

        <div class="table-responsive">

            <table class="table table-bordered table-hover">

                <thead>
                    <tr>
                        <th>Day</th>
                        <th>9 - 10 AM</th>
                        <th>10 - 11 AM</th>
                        <th>11 - 12 PM</th>
                        <th>12 - 1 PM</th>
                        <th>1 - 2 PM</th>
                        <th>2 - 3 PM</th>
                    </tr>
                </thead>

                <tbody>

                    <tr>
                        <th>Monday</th>
                        <td class="python">Python</td>
                        <td class="html">HTML</td>
                        <td class="java">Java</td>
                        <td rowspan="5" class="lunch">LUNCH</td>
                        <td class="lab">Computer Lab</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td class="html">CSS</td>
                        <td class="python">Python</td>
                        <td class="lab">Web Lab</td>
                        <td class="java">Java</td>
                        <td>Mathematics</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td class="java">Java</td>
                        <td class="html">HTML</td>
                        <td class="python">Python</td>
                        <td class="lab">Computer Lab</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td class="python">Python</td>
                        <td class="java">Java</td>
                        <td class="html">CSS</td>
                        <td>Mathematics</td>
                        <td class="lab">Web Lab</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td class="html">HTML</td>
                        <td class="python">Python</td>
                        <td class="java">Java</td>
                        <td class="lab">Project Work</td>
                        <td>Sports</td>
                    </tr>

                </tbody>

            </table>

        </div>
    </div>

</div>

<footer>
    <p class="mb-0">© 2026 CAMU Student Schedule | All Rights Reserved</p>
</footer>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-13 151236.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
