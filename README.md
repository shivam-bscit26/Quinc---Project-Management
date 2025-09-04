# Quinc---Project-Management
mantaan the project of the Bet to find it 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quinc - Project Management</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --accent: #f72585;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #4cc9f0;
            --warning: #ffd166;
            --danger: #ef476f;
            --gray: #adb5bd;
            --border-radius: 12px;
            --box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        body {
            background-color: #f5f7ff;
            color: var(--dark);
            line-height: 1.6;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header Styles */
        header {
            background: linear-gradient(120deg, var(--primary), var(--secondary));
            color: white;
            padding: 20px 0;
            box-shadow: var(--box-shadow);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 24px;
            font-weight: 700;
        }

        .logo i {
            color: var(--accent);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: var(--transition);
        }

        nav a:hover {
            color: var(--accent);
        }

        .user-actions {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .btn {
            padding: 10px 20px;
            border-radius: var(--border-radius);
            border: none;
            cursor: pointer;
            font-weight: 600;
            transition: var(--transition);
        }

        .btn-primary {
            background-color: var(--accent);
            color: white;
        }

        .btn-primary:hover {
            background-color: #e51276;
            transform: translateY(-2px);
        }

        .btn-outline {
            background-color: transparent;
            border: 2px solid white;
            color: white;
        }

        .btn-outline:hover {
            background-color: white;
            color: var(--primary);
        }

        /* Main Content */
        .main-content {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 30px;
            margin-top: 30px;
        }

        /* Sidebar */
        .sidebar {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 25px;
            box-shadow: var(--box-shadow);
            height: fit-content;
        }

        .sidebar h3 {
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--light);
            color: var(--secondary);
        }

        .sidebar-menu {
            list-style: none;
        }

        .sidebar-menu li {
            margin-bottom: 15px;
        }

        .sidebar-menu a {
            display: flex;
            align-items: center;
            gap: 12px;
            color: var(--dark);
            text-decoration: none;
            transition: var(--transition);
            padding: 8px 12px;
            border-radius: var(--border-radius);
        }

        .sidebar-menu a:hover, .sidebar-menu a.active {
            background-color: var(--primary);
            color: white;
        }

        .sidebar-menu i {
            width: 20px;
            text-align: center;
        }

        /* Dashboard */
        .dashboard {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
        }

        .card {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 25px;
            box-shadow: var(--box-shadow);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .card-title {
            font-size: 18px;
            font-weight: 600;
            color: var(--secondary);
        }

        .card-actions {
            display: flex;
            gap: 10px;
        }

        .card-actions button {
            background: none;
            border: none;
            color: var(--gray);
            cursor: pointer;
            transition: var(--transition);
        }

        .card-actions button:hover {
            color: var(--primary);
        }

        /* Task List */
        .task-item {
            display: flex;
            align-items: center;
            padding: 15px 0;
            border-bottom: 1px solid var(--light);
        }

        .task-item:last-child {
            border-bottom: none;
        }

        .task-checkbox {
            margin-right: 15px;
        }

        .task-content {
            flex: 1;
        }

        .task-title {
            font-weight: 500;
            margin-bottom: 5px;
        }

        .task-details {
            display: flex;
            gap: 15px;
            font-size: 14px;
            color: var(--gray);
        }

        .task-priority {
            padding: 3px 8px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 500;
        }

        .priority-high {
            background-color: #ffebee;
            color: var(--danger);
        }

        .priority-medium {
            background-color: #fff8e1;
            color: orange;
        }

        .priority-low {
            background-color: #e8f5e9;
            color: green;
        }

        /* Progress */
        .progress-container {
            margin: 15px 0;
        }

        .progress-info {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
        }

        .progress-bar {
            height: 10px;
            background-color: #e9ecef;
            border-radius: 5px;
            overflow: hidden;
        }

        .progress-value {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            border-radius: 5px;
        }

        /* Activity */
        .activity-item {
            display: flex;
            gap: 15px;
            padding: 15px 0;
            border-bottom: 1px solid var(--light);
        }

        .activity-item:last-child {
            border-bottom: none;
        }

        .activity-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 600;
        }

        .activity-content {
            flex: 1;
        }

        .activity-details {
            font-size: 14px;
            color: var(--gray);
            margin-top: 5px;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .dashboard {
                grid-template-columns: 1fr;
            }
            
            nav ul {
                gap: 15px;
            }
        }

        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 20px;
            }
            
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .user-actions {
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-tasks"></i>
                    <span>Quinc</span>
                </div>
                <nav>
                    <ul>
                        <li><a href="#" class="active">Dashboard</a></li>
                        <li><a href="#">Projects</a></li>
                        <li><a href="#">Tasks</a></li>
                        <li><a href="#">Calendar</a></li>
                        <li><a href="#">Team</a></li>
                    </ul>
                </nav>
                <div class="user-actions">
                    <button class="btn btn-outline">Sign Up</button>
                    <button class="btn btn-primary">Login</button>
                </div>
            </div>
        </div>
    </header>

    <div class="container">
        <div class="main-content">
            <aside class="sidebar">
                <h3>Workspace</h3>
                <ul class="sidebar-menu">
                    <li><a href="#" class="active"><i class="fas fa-home"></i> Dashboard</a></li>
                    <li><a href="#"><i class="fas fa-briefcase"></i> Projects</a></li>
                    <li><a href="#"><i class="fas fa-tasks"></i> Tasks</a></li>
                    <li><a href="#"><i class="fas fa-calendar"></i> Calendar</a></li>
                    <li><a href="#"><i class="fas fa-users"></i> Team</a></li>
                    <li><a href="#"><i class="fas fa-file"></i> Documents</a></li>
                    <li><a href="#"><i class="fas fa-chart-bar"></i> Reports</a></li>
                    <li><a href="#"><i class="fas fa-cog"></i> Settings</a></li>
                </ul>
            </aside>

            <main class="dashboard">
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">My Tasks</h3>
                        <div class="card-actions">
                            <button><i class="fas fa-ellipsis-h"></i></button>
                        </div>
                    </div>
                    <div class="task-list">
                        <div class="task-item">
                            <input type="checkbox" class="task-checkbox">
                            <div class="task-content">
                                <div class="task-title">Design Homepage Layout</div>
                                <div class="task-details">
                                    <span>Today</span>
                                    <span class="task-priority priority-high">High</span>
                                </div>
                            </div>
                        </div>
                        <div class="task-item">
                            <input type="checkbox" class="task-checkbox">
                            <div class="task-content">
                                <div class="task-title">Create User Documentation</div>
                                <div class="task-details">
                                    <span>Tomorrow</span>
                                    <span class="task-priority priority-medium">Medium</span>
                                </div>
                            </div>
                        </div>
                        <div class="task-item">
                            <input type="checkbox" class="task-checkbox">
                            <div class="task-content">
                                <div class="task-title">Update Product Mockups</div>
                                <div class="task-details">
                                    <span>Sep 15</span>
                                    <span class="task-priority priority-low">Low</span>
                                </div>
                            </div>
                        </div>
                        <div class="task-item">
                            <input type="checkbox" class="task-checkbox">
                            <div class="task-content">
                                <div class="task-title">Review Client Feedback</div>
                                <div class="task-details">
                                    <span>Sep 18</span>
                                    <span class="task-priority priority-high">High</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">Project Progress</h3>
                        <div class="card-actions">
                            <button><i class="fas fa-ellipsis-h"></i></button>
                        </div>
                    </div>
                    <div class="progress-container">
                        <div class="progress-info">
                            <span>Website Redesign</span>
                            <span>65%</span>
                        </div>
                        <div class="progress-bar">
                            <div class="progress-value" style="width: 65%;"></div>
                        </div>
                    </div>
                    <div class="progress-container">
                        <div class="progress-info">
                            <span>Mobile App Development</span>
                            <span>42%</span>
                        </div>
                        <div class="progress-bar">
                            <div class="progress-value" style="width: 42%;"></div>
                        </div>
                    </div>
                    <div class="progress-container">
                        <div class="progress-info">
                            <span>Marketing Campaign</span>
                            <span>78%</span>
                        </div>
                        <div class="progress-bar">
                            <div class="progress-value" style="width: 78%;"></div>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">Recent Activity</h3>
                        <div class="card-actions">
                            <button><i class="fas fa-ellipsis-h"></i></button>
                        </div>
                    </div>
                    <div class="activity-list">
                        <div class="activity-item">
                            <div class="activity-avatar">JD</div>
                            <div class="activity-content">
                                <div class="activity-text"><strong>John Doe</strong> completed the homepage design</div>
                                <div class="activity-details">2 hours ago</div>
                            </div>
                        </div>
                        <div class="activity-item">
                            <div class="activity-avatar">AS</div>
                            <div class="activity-content">
                                <div class="activity-text"><strong>Alice Smith</strong> commented on the project plan</div>
                                <div class="activity-details">5 hours ago</div>
                            </div>
                        </div>
                        <div class="activity-item">
                            <div class="activity-avatar">MJ</div>
                            <div class="activity-content">
                                <div class="activity-text"><strong>Mike Johnson</strong> uploaded new documents</div>
                                <div class="activity-details">Yesterday</div>
                            </div>
                        </div>
                        <div class="activity-item">
                            <div class="activity-avatar">EP</div>
                            <div class="activity-content">
                                <div class="activity-text"><strong>Emma Parker</strong> created a new task</div>
                                <div class="activity-details">Sep 12</div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">Upcoming Deadlines</h3>
                        <div class="card-actions">
                            <button><i class="fas fa-ellipsis-h"></i></button>
                        </div>
                    </div>
                    <div class="deadline-list">
                        <div class="task-item">
                            <div class="task-content">
                                <div class="task-title">Q3 Project Review</div>
                                <div class="task-details">
                                    <span>Sep 20, 2023</span>
                                    <span class="task-priority priority-high">Urgent</span>
                                </div>
                            </div>
                        </div>
                        <div class="task-item">
                            <div class="task-content">
                                <div class="task-title">Client Presentation</div>
                                <div class="task-details">
                                    <span>Sep 25, 2023</span>
                                    <span class="task-priority priority-medium">Medium</span>
                                </div>
                            </div>
                        </div>
                        <div class="task-item">
                            <div class="task-content">
                                <div class="task-title">Team Offsite</div>
                                <div class="task-details">
                                    <span>Oct 5, 2023</span>
                                    <span class="task-priority priority-low">Low</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </main>
        </div>
    </div>

    <script>
        // Simple interactivity for checkboxes
        document.querySelectorAll('.task-checkbox').forEach(checkbox => {
            checkbox.addEventListener('change', function() {
                const taskItem = this.closest('.task-item');
                if (this.checked) {
                    taskItem.style.opacity = '0.6';
                    taskItem.style.textDecoration = 'line-through';
                } else {
                    taskItem.style.opacity = '1';
                    taskItem.style.textDecoration = 'none';
                }
            });
        });
    </script>
</body>
</html>
