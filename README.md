# Ex08 CAMU Schedule using Bootstrap
## Date:27.11.2026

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
    <title>Saveetha Engineering College - CAMU Schedule</title>
    <!-- Bootstrap 5 CDN -->
    <link href="https://jsdelivr.net" rel="stylesheet">
    <style>
        body {
            background-color: #f8f9fa;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            color: #333333;
        }
        .camu-header {
            background-color: #ffffff;
            border-bottom: 1px solid #e9ecef;
            padding: 14px 20px;
        }
        .close-icon {
            font-size: 22px;
            color: #495057;
            text-decoration: none;
            margin-right: 15px;
            font-weight: 500;
        }
        .avatar-circle {
            width: 38px;
            height: 38px;
            border-radius: 50%;
            background-color: #6c2a3e;
            color: #ffffff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 14px;
        }
        .camu-menu .list-group-item {
            border: none;
            border-bottom: 1px solid #f1f3f5;
            padding: 14px 20px;
            font-size: 15px;
            color: #495057;
            background-color: #ffffff;
        }
        .camu-menu .list-group-item.active {
            background-color: #e7f5ff;
            color: #0c8599;
            font-weight: 600;
            border-left: 4px solid #0c8599;
        }
        .schedule-card {
            background-color: #ffffff;
            border-radius: 10px;
            border: 1px solid #e9ecef;
            box-shadow: 0 2px 8px rgba(0,0,0,0.04);
        }
        .table thead th {
            background-color: #f1f3f5;
            color: #212529;
            font-weight: 600;
            font-size: 14px;
        }
        .table tbody td {
            font-size: 14px;
            vertical-align: middle;
        }
    </style>
</head>
<body>

    <!-- Top CAMU Header Bar matching Screenshot -->
    <header class="camu-header d-flex justify-content-between align-items-center sticky-top">
        <div class="d-flex align-items-center">
            <a href="#" class="close-icon">&times;</a>
            <h5 class="mb-0 fw-semibold">Saveetha Engineering College</h5>
        </div>
        <div class="avatar-circle">MS</div>
    </header>

    <!-- Main Container -->
    <div class="container-fluid my-4">
        <div class="row g-4">
            
            <!-- Left Navigation Panel matching CAMU App Menu -->
            <div class="col-12 col-md-4 col-lg-3">
                <div class="list-group camu-menu shadow-sm rounded">
                    <a href="#" class="list-group-item list-group-item-action">My institution</a>
                    <a href="#" class="list-group-item list-group-item-action">Messages</a>
                    <a href="#" class="list-group-item list-group-item-action">Attendance</a>
                    <a href="#" class="list-group-item list-group-item-action">Assignments</a>
                    <a href="#" class="list-group-item list-group-item-action">Exam schedules</a>
                    <a href="#" class="list-group-item list-group-item-action">Reports</a>
                    <a href="#" class="list-group-item list-group-item-action">Progress report</a>
                    <a href="#" class="list-group-item list-group-item-action">Assessments</a>
                    <a href="#" class="list-group-item list-group-item-action">Holidays</a>
                    <a href="#timetable" class="list-group-item list-group-item-action active">Timetable</a>
                    <a href="#" class="list-group-item list-group-item-action">Teaching content</a>
                    <a href="#" class="list-group-item list-group-item-action">Leave</a>
                    <a href="#" class="list-group-item list-group-item-action">Services</a>
                </div>
            </div>

            <!-- Right Schedule Table Section -->
            <div class="col-12 col-md-8 col-lg-9" id="timetable">
                <div class="schedule-card p-4">
                    <div class="d-flex justify-content-between align-items-center mb-3">
                        <h5 class="mb-0 fw-bold text-dark">Weekly Slot Timetable (CAMU Schedule)</h5>
                        <span class="badge bg-info text-dark">Odd Semester 2026</span>
                    </div>

                    <div class="table-responsive">
                        <table class="table table-bordered table-hover text-center align-middle mb-0">
                            <thead>
                                <tr>
                                    <th>Day / Time</th>
                                    <th>8:00 - 9:00</th>
                                    <th>9:00 - 10:00</th>
                                    <th>10:00 - 11:00</th>
                                    <th>11:00 - 12:00</th>
                                    <th>12:00 - 1:00</th>
                                    <th>1:00 - 3:00</th>
                                    <th>3:00 - 5:00</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <th class="bg-light">Monday</th>
                                    <td>19AI414<br><small class="text-muted">Web App Dev</small></td>
                                    <td>19MA222<br><small class="text-muted">Probability</small></td>
                                    <td class="text-muted">Free Slot</td>
                                    <td>19CS305<br><small class="text-muted">DBMS</small></td>
                                    <td rowspan="6" class="table-warning fw-semibold">LUNCH<br>BREAK</td>
                                    <td>19AI414 Lab<br><small class="text-muted">Web Lab</small></td>
                                    <td>19EY701<br><small class="text-muted">Soft Skills</small></td>
                                </tr>
                                <tr>
                                    <th class="bg-light">Tuesday</th>
                                    <td>19CS305<br><small class="text-muted">DBMS</small></td>
                                    <td>19AI301<br><small class="text-muted">Python</small></td>
                                    <td>19MA222<br><small class="text-muted">Probability</small></td>
                                    <td class="text-muted">Free Slot</td>
                                    <td>19CS305 Lab<br><small class="text-muted">DBMS Lab</small></td>
                                    <td>Mentor Meet</td>
                                </tr>
                                <tr>
                                    <th class="bg-light">Wednesday</th>
                                    <td class="text-muted">Free Slot</td>
                                    <td>19AI414<br><small class="text-muted">Web App Dev</small></td>
                                    <td>19AI301<br><small class="text-muted">Python</small></td>
                                    <td>19PH214<br><small class="text-muted">Physics</small></td>
                                    <td>19AI301 Lab<br><small class="text-muted">Python Lab</small></td>
                                    <td class="text-muted">Free Slot</td>
                                </tr>
                                <tr>
                                    <th class="bg-light">Thursday</th>
                                    <td>19MA222<br><small class="text-muted">Probability</small></td>
                                    <td>19PH214<br><small class="text-muted">Physics</small></td>
                                    <td>19CS305<br><small class="text-muted">DBMS</small></td>
                                    <td>19AI414<br><small class="text-muted">Web App Dev</small></td>
                                    <td>19PH214 Lab<br><small class="text-muted">Physics Lab</small></td>
                                    <td>Library</td>
                                </tr>
                                <tr>
                                    <th class="bg-light">Friday</th>
                                    <td>19AI301<br><small class="text-muted">Python</small></td>
                                    <td class="text-muted">Free Slot</td>
                                    <td>19PH214<br><small class="text-muted">Physics</small></td>
                                    <td>19MA222<br><small class="text-muted">Probability</small></td>
                                    <td>19AI414<br><small class="text-muted">Web App Dev</small></td>
                                    <td>19EY701<br><small class="text-muted">Soft Skills</small></td>
                                </tr>
                                <tr>
                                    <th class="bg-light">Saturday</th>
                                    <td>19PH214<br><small class="text-muted">Physics</small></td>
                                    <td>19CS305<br><small class="text-muted">DBMS</small></td>
                                    <td>19AI414<br><small class="text-muted">Web App Dev</small></td>
                                    <td class="text-muted">Free Slot</td>
                                    <td colspan="2" class="text-muted">Club Activities / Sports</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-white border-top text-center py-3 mt-5 text-muted small">
        &copy; 2026 Saveetha Engineering College | CAMU Student Portal Schedule. All Rights Reserved.
```


## OUTPUT:
<img width="536" height="492" alt="Screenshot 2026-12-19 135119" src="https://github.com/user-attachments/assets/28780d38-e31b-4d71-88cb-77b6b705d2ca" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
