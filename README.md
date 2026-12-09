# Ex08 CAMU Schedule using Bootstrap
## Date:9-12-2026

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

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU | Student Timetable</title>

    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background: #f2f4fa;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background: #171b38;
        }

        .hero {
            background: linear-gradient(135deg, #242c65, #7254c9);
            color: white;
            padding: 35px 20px;
            border-radius: 15px;
        }

        .timetable-card {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
        }

        .table th {
            background: #252d63;
            color: white;
            text-align: center;
            vertical-align: middle;
            white-space: nowrap;
        }

        .table td {
            text-align: center;
            vertical-align: middle;
            font-size: 14px;
            min-width: 110px;
        }

        .day {
            background: #e9e7ff !important;
            font-weight: bold;
        }

        .lunch {
            background: #fff0bd !important;
            font-weight: bold;
            color: #805600;
        }

        .free {
            background: #e0f5e8 !important;
            color: #167344;
        }

        .subject {
            background: #e7edff !important;
            color: #243d91;
        }

        .footer {
            color: #777;
            font-size: 13px;
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU SCHEDULE</a>

            <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse" data-bs-target="#navbarMenu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarMenu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#">Home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#timetable">Timetable</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#subjects">Subjects</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <div class="container my-4">

        <!-- Header -->
        <section class="hero text-center mb-4">
            <h1 class="fw-bold">STUDENT SLOT TIME TABLE</h1>
            <p class="mb-0">Weekly Academic Schedule</p>
            <small>Monday – Saturday</small>
        </section>

        <!-- Weekly Timetable -->
        <section class="timetable-card mb-4" id="timetable">
            <h3 class="text-center mb-4">Weekly Timetable</h3>

            <div class="table-responsive">
                <table class="table table-bordered table-hover">
                    <thead>
                        <tr>
                            <th>DAY</th>
                            <th>8 AM – 10 AM</th>
                            <th>10 AM – 12 PM</th>
                            <th>12 PM – 1 PM</th>
                            <th>1 PM – 3 PM</th>
                            <th>3 PM – 5 PM</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr>
                            <td class="day">Monday</td>
                            <td class="free">Free</td>
                            <td class="subject">Web App</td>
                            <td class="lunch">Lunch</td>
                            <td class="subject">Python</td>
                            <td class="free">Free</td>
                        </tr>

                        <tr>
                            <td class="day">Tuesday</td>
                            <td class="free">Free</td>
                            <td class="subject">Statistics</td>
                            <td class="lunch">Lunch</td>
                            <td class="subject">English</td>
                            <td class="free">Free</td>
                        </tr>

                        <tr>
                            <td class="day">Wednesday</td>
                            <td class="free">Free</td>
                            <td class="free">Free</td>
                            <td class="lunch">Lunch</td>
                            <td class="subject">Mentor</td>
                            <td class="free">Free</td>
                        </tr>

                        <tr>
                            <td class="day">Thursday</td>
                            <td class="subject">Machine</td>
                            <td class="subject">Statistics</td>
                            <td class="lunch">Lunch</td>
                            <td class="subject">English</td>
                            <td class="free">Free</td>
                        </tr>

                        <tr>
                            <td class="day">Friday</td>
                            <td class="subject">Machine</td>
                            <td class="subject">Python</td>
                            <td class="lunch">Lunch</td>
                            <td class="subject">C Program</td>
                            <td class="free">Free</td>
                        </tr>

                        <tr>
                            <td class="day">Saturday</td>
                            <td class="subject">Statistics</td>
                            <td class="subject">C Program</td>
                            <td class="lunch">Lunch</td>
                            <td class="free">Free</td>
                            <td class="subject">Web App</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- Subject Details -->
        <section class="timetable-card mb-4" id="subjects">
            <h3 class="text-center mb-3">Subject Details</h3>

            <div class="table-responsive">
                <table class="table table-striped table-bordered">
                    <thead>
                        <tr>
                            <th>Subject Code</th>
                            <th>Subject Name</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr>
                            <td>4S3-1</td>
                            <td>Python Programming</td>
                        </tr>

                        <tr>
                            <td>4V1-2</td>
                            <td>Communication English</td>
                        </tr>

                        <tr>
                            <td>4I3-1</td>
                            <td>Introduction to Machine Learning</td>
                        </tr>

                        <tr>
                            <td>4L1-1</td>
                            <td>Fundamentals of C Programming</td>
                        </tr>

                        <tr>
                            <td>4M3-1</td>
                            <td>Statistics and Numerical Methods</td>
                        </tr>

                        <tr>
                            <td>6J1-1</td>
                            <td>Fundamentals of Web Application Development</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- Colour Legend -->
        <div class="text-center mb-4">
            <span class="badge bg-primary p-2">Subject</span>
            <span class="badge bg-success p-2">Free Slot</span>
            <span class="badge bg-warning text-dark p-2">Lunch Break</span>
        </div>

        <!-- Footer -->
        <footer class="text-center footer py-3">
            <p>CAMU SCHEDULE | Designed using Bootstrap 5</p>
            <p>FWAD – Experiment 8</p>
        </footer>

    </div>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>


## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (371)" src="https://github.com/user-attachments/assets/ffc5a08e-d47d-4bee-b96e-95f1575b4873" />
<img width="1920" height="1080" alt="Screenshot (372)" src="https://github.com/user-attachments/assets/ed1a33b3-c4d7-4aa6-b88f-4f6c49a0dafb" />




## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
