# Task-Manager
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Task Manager</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #4a6fa5;
            --secondary-color: #166088;
            --accent-color: #4fc3f7;
            --light-color: #f8f9fa;
            --dark-color: #343a40;
            --success-color: #28a745;
            --danger-color: #dc3545;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f5f5;
            color: var(--dark-color);
            line-height: 1.6;
        }

        .container {
            max-width: 800px;
            margin: 2rem auto;
            padding: 1rem;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }

        header {
            text-align: center;
            margin-bottom: 2rem;
        }

        h1 {
            color: var(--secondary-color);
            margin-bottom: 1rem;
        }

        #task-form {
            display: flex;
            gap: 0.5rem;
        }

        #task-input {
            flex: 1;
            padding: 0.75rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
        }

        #task-form button {
            padding: 0.75rem 1.5rem;
            background-color: var(--primary-color);
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1rem;
            transition: background-color 0.3s;
        }

        #task-form button:hover {
            background-color: var(--secondary-color);
        }

        .filter-buttons {
            display: flex;
            justify-content: center;
            gap: 0.5rem;
            margin-bottom: 1.5rem;
        }

        .filter-btn {
            padding: 0.5rem 1rem;
            background-color: white;
            border: 1px solid #ddd;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .filter-btn.active {
            background-color: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        #task-list {
            list-style: none;
            margin-bottom: 1.5rem;
        }

        .task-item {
            display: flex;
            align-items: center;
            padding: 0.75rem;
            background-color: var(--light-color);
            border-radius: 4px;
            margin-bottom: 0.5rem;
            transition: all 0.3s;
        }

        .task-item:hover {
            transform: translateY(-2px);
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .task-item.completed {
            opacity: 0.7;
            text-decoration: line-through;
        }

        .task-checkbox {
            margin-right: 1rem;
            cursor: pointer;
            width: 1.2rem;
            height: 1.2rem;
        }

        .task-text {
            flex: 1;
        }

        .delete-btn {
            background: none;
            border: none;
            color: var(--danger-color);
            cursor: pointer;
            font-size: 1.2rem;
            opacity: 0.7;
            transition: opacity 0.3s;
        }

        .delete-btn:hover {
            opacity: 1;
        }

        .task-stats {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 1rem;
            border-top: 1px solid #eee;
        }

        #clear-all {
            padding: 0.5rem 1rem;
            background-color: var(--danger-color);
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        #clear-all:hover {
            background-color: #c82333;
        }

        @media (max-width: 600px) {
            .container {
                margin: 1rem;
                padding: 1rem;
            }
            
            #task-form {
                flex-direction: column;
            }
            
            #task-form button {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Task Manager</h1>
            <form id="task-form">
                <input type="text" id="task-input" placeholder="Add a new task..." required>
                <button type="submit">Add Task</button>
            </form>
        </header>

        <main>
            <div class="filter-buttons">
                <button class="filter-btn active" data-filter="all">All</button>
                <button class="filter-btn" data-filter="pending">Pending</button>
                <button class="filter-btn" data-filter="completed">Completed</button>
            </div>

            <ul id="task-list"></ul>

            <div class="task-stats">
                <span id="total-tasks">0 tasks</span>
                <button id="clear-all">Clear All</button>
            </div>
        </main>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // DOM Elements
            const taskForm = document.getElementById('task-form');
            const taskInput = document.getElementById('task-input');
            const taskList = document.getElementById('task-list');
            const filterButtons = document.querySelectorAll('.filter-btn');
            const totalTasksElement = document.getElementById('total-tasks');
            const clearAllButton = document.getElementById('clear-all');
            
            // Tasks array
            let tasks = JSON.parse(localStorage.getItem('tasks')) || [];
            let currentFilter = 'all';
            
            // Initialize the app
            function init() {
                renderTasks();
                updateTaskCount();
                
                // Load tasks from localStorage
                if (tasks.length > 0) {
                    renderTasks();
                }
            }
            
            // Add a new task
            taskForm.addEventListener('submit', function(e) {
                e.preventDefault();
                
                const taskText = taskInput.value.trim();
                
                if (taskText) {
                    const newTask = {
                        id: Date.now(),
                        text: taskText,
                        completed: false
                    };
                    
                    tasks.push(newTask);
                    saveTasks();
                    renderTasks();
                    updateTaskCount();
                    
                    // Clear input
                    taskInput.value = '';
                }
            });
            
            // Render tasks based on current filter
            function renderTasks() {
                taskList.innerHTML = '';
                
                let filteredTasks = tasks;
                
                if (currentFilter === 'pending') {
                    filteredTasks = tasks.filter(task => !task.completed);
                } else if (currentFilter === 'completed') {
                    filteredTasks = tasks.filter(task => task.completed);
                }
                
                if (filteredTasks.length === 0) {
                    const emptyMessage = document.createElement('li');
                    emptyMessage.textContent = currentFilter === 'all' ? 'No tasks yet!' : 
                                              currentFilter === 'pending' ? 'No pending tasks!' : 
                                              'No completed tasks!';
                    emptyMessage.classList.add('empty-message');
                    taskList.appendChild(emptyMessage);
                } else {
                    filteredTasks.forEach(task => {
                        const taskItem = document.createElement('li');
                        taskItem.classList.add('task-item');
                        if (task.completed) {
                            taskItem.classList.add('completed');
                        }
                        
                        taskItem.innerHTML = `
                            <input type="checkbox" class="task-checkbox" ${task.completed ? 'checked' : ''} data-id="${task.id}">
                            <span class="task-text">${task.text}</span>
                            <button class="delete-btn" data-id="${task.id}">
                                <i class="fas fa-trash-alt"></i>
                            </button>
                        `;
                        
                        taskList.appendChild(taskItem);
                    });
                }
            }
            
            // Toggle task completion status
            taskList.addEventListener('click', function(e) {
                if (e.target.classList.contains('task-checkbox')) {
                    const taskId = parseInt(e.target.getAttribute('data-id'));
                    toggleTaskCompletion(taskId);
                }
                
                if (e.target.classList.contains('delete-btn') || e.target.closest('.delete-btn')) {
                    const deleteBtn = e.target.classList.contains('delete-btn') ? e.target : e.target.closest('.delete-btn');
                    const taskId = parseInt(deleteBtn.getAttribute('data-id'));
                    deleteTask(taskId);
                }
            });
            
            // Toggle task completion
            function toggleTaskCompletion(taskId) {
                tasks = tasks.map(task => {
                    if (task.id === taskId) {
                        return { ...task, completed: !task.completed };
                    }
                    return task;
                });
                
                saveTasks();
                renderTasks();
                updateTaskCount();
            }
            
            // Delete a task
            function deleteTask(taskId) {
                tasks = tasks.filter(task => task.id !== taskId);
                saveTasks();
                renderTasks();
                updateTaskCount();
            }
            
            // Filter tasks
            filterButtons.forEach(button => {
                button.addEventListener('click', function() {
                    filterButtons.forEach(btn => btn.classList.remove('active'));
                    this.classList.add('active');
                    currentFilter = this.getAttribute('data-filter');
                    renderTasks();
                });
            });
            
            // Clear all tasks
            clearAllButton.addEventListener('click', function() {
                if (tasks.length > 0 && confirm('Are you sure you want to delete all tasks?')) {
                    tasks = [];
                    saveTasks();
                    renderTasks();
                    updateTaskCount();
                }
            });
            
            // Save tasks to localStorage
            function saveTasks() {
                localStorage.setItem('tasks', JSON.stringify(tasks));
            }
            
            // Update task count
            function updateTaskCount() {
                const totalTasks = tasks.length;
                const completedTasks = tasks.filter(task => task.completed).length;
                const pendingTasks = totalTasks - completedTasks;
                
                totalTasksElement.textContent = `${totalTasks} task${totalTasks !== 1 ? 's' : ''} (${pendingTasks} pending, ${completedTasks} completed)`;
            }
            
            // Initialize the app
            init();
        });
    </script>
</body>
</html>
