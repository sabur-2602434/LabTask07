<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Campus Desk - Student Portal</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header class="navbar">
        <div class="brand">Campus Desk</div>
        <div class="portal-label">Student portal</div>
    </header>

    <main class="container">
        <section class="welcome-section">
            <h1>Student dashboard</h1>
            <p>Welcome back, Abdul Saboor.</p>
        </section>

        <section class="stats-grid">
            <div class="stat-card card-green">
                <span class="stat-title">Enrolled courses</span>
                <span class="stat-value">5</span>
            </div>
            <div class="stat-card card-peach">
                <span class="stat-title">Pending tasks</span>
                <span class="stat-value">1</span>
            </div>
            <div class="stat-card card-lavender">
                <span class="stat-title">Attendance</span>
                <span class="stat-value">92%</span>
            </div>
        </section>

        <section class="tasks-panel">
            <h2>Upcoming tasks</h2>
            <table class="tasks-table">
                <thead>
                    <tr>
                        <th>Task</th>
                        <th>Course</th>
                        <th>Due</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Build a profile card</td>
                        <td>Web Design</td>
                        <td>10 Dec</td>
                    </tr>
                    <tr>
                        <td>Trace a sorting algorithm</td>
                        <td>Algorithms</td>
                        <td>12 Dec</td>
                    </tr>
                    <tr>
                        <td>Draw an ER diagram</td>
                        <td>Databases</td>
                        <td>14 Dec</td>
                    </tr>
                </tbody>
            </table>
        </section>
    </main>
</body>
</html>
