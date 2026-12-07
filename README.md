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
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background-color: #f4f7f2;
    color: #132a1e;
    line-height: 1.5;
}

/* Header Navigation */
.navbar {
    background-color: #1a4734;
    color: #ffffff;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 32px;
}

.brand {
    font-size: 1.5rem;
    font-weight: 700;
    letter-spacing: -0.3px;
}

.portal-label {
    font-size: 1rem;
    font-weight: 600;
}

/* Main Content Container */
.container {
    max-width: 960px;
    margin: 36px auto;
    padding: 0 24px;
}

/* Welcome Section */
.welcome-section {
    margin-bottom: 28px;
}

.welcome-section h1 {
    font-size: 2.15rem;
    font-weight: 800;
    color: #112e20;
    letter-spacing: -0.5px;
    margin-bottom: 4px;
}

.welcome-section p {
    font-size: 1.15rem;
    color: #1b2e23;
}

/* Stat Cards Grid */
.stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 28px;
}

.stat-card {
    border-radius: 12px;
    padding: 20px 24px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 125px;
}

.card-green {
    background-color: #c2ebd2;
}

.card-peach {
    background-color: #fad7bc;
}

.card-lavender {
    background-color: #dbd8f5;
}

.stat-title {
    font-size: 1.1rem;
    font-weight: 700;
    color: #152b20;
}

.stat-value {
    font-size: 2.75rem;
    font-weight: 800;
    color: #132e21;
    line-height: 1.1;
    margin-top: 12px;
}

/* Upcoming Tasks Panel */
.tasks-panel {
    background-color: #ffffff;
    border: 1px solid #e1e6df;
    border-radius: 12px;
    padding: 22px 24px;
}

.tasks-panel h2 {
    font-size: 1.4rem;
    font-weight: 800;
    color: #132a1e;
    margin-bottom: 16px;
}

.tasks-table {
    width: 100%;
    border-collapse: collapse;
    text-align: left;
}

.tasks-table thead tr {
    background-color: #e4f3e8;
}

.tasks-table th {
    padding: 12px 16px;
    font-weight: 700;
    font-size: 1rem;
    color: #132a1e;
}

.tasks-table td {
    padding: 14px 16px;
    font-size: 1rem;
    color: #1b2620;
    border-bottom: 1px solid #e6ebe6;
}

.tasks-table tbody tr:last-child td {
    border-bottom: none;
}

/* Responsive Adjustments */
@media (max-width: 768px) {
    .stats-grid {
        grid-template-columns: 1fr;
    }

    .navbar {
        padding: 16px 20px;
    }
}
