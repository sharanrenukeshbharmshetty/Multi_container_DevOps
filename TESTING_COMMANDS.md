# Todo App - Testing Commands Guide

This file contains all the step-by-step commands to run and test your Node.js + MongoDB multi-container project.

## 1. Start the Project
Open your Docker terminal in the `Multi_container_DevOps` folder and run:
```bash
docker compose up --build
```
*(Leave this terminal running!)*

---

## 2. Test the API Endpoints
Open a **new** standard **Windows PowerShell** window. Copy and paste the commands below into that new window.

### Health Check (GET)
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/health" -Method GET
```

### Create a new Todo (POST)
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/todos" -Method POST -Headers @{"Content-Type"="application/json"} -Body '{"title": "Check the project"}'
```
*(Note: Copy the `_id` string from the output of this command for the steps below)*

### Read All Todos (GET)
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/todos" -Method GET
```

### Read a Single Todo (GET by ID)
Replace `<your_id>` with the ID you copied from the POST command:
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/todos/<your_id>" -Method GET
```

### Update a Todo (PUT)
Replace `<your_id>` with the ID you copied from the POST command:
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/todos/<your_id>" -Method PUT -Headers @{"Content-Type"="application/json"} -Body '{"completed": true}'
```

### Delete a Todo (DELETE)
Replace `<your_id>` with your ID to delete it:
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/todos/<your_id>" -Method DELETE
```

---

## 3. Shutting Down
When you are finished testing, go back to your first Docker terminal (where the server is running) and press **`CTRL + C`**, or stop and clean up containers with:
```bash
docker compose down
```
