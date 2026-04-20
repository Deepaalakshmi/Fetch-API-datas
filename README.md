# Fetch-API-datas
A simple dashboard that fetches user data from JSONPlaceholder and displays it as interactive cards with search, loading, and error handling using plain JavaScript.



<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Professional Fetch Dashboard</title>

  <style>
    body {
      margin: 0;
      font-family: "Segoe UI", Arial, sans-serif;
      background: linear-gradient(to right, #eef2f3, #dfe9f3);
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 20px;
      background: #2c3e50;
      color: white;
    }

    h2 {
      margin: 0;
    }

    .controls {
      display: flex;
      gap: 10px;
    }

    input {
      padding: 8px;
      border-radius: 6px;
      border: none;
      outline: none;
    }

    button {
      padding: 8px 12px;
      border: none;
      border-radius: 6px;
      background: #3498db;
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #2980b9;
    }

    .container {
      padding: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      padding: 15px;
      border-radius: 12px;
      box-shadow: 0 6px 15px rgba(0,0,0,0.1);
      transition: 0.2s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    .email {
      color: #555;
      font-size: 14px;
    }

    .loading, .error {
      text-align: center;
      margin-top: 30px;
      font-weight: bold;
    }

    .error {
      color: red;
    }
  </style>
</head>

<body>

<header>
  <h2>📊 User Dashboard</h2>
  <div class="controls">
    <input type="text" id="search" placeholder="Search user...">
    <button onclick="loadUsers()">🔄 Refresh</button>
  </div>
</header>

<div id="status" class="loading">Loading users...</div>
<div class="container" id="container"></div>

<script>
  const container = document.getElementById("container");
  const statusDiv = document.getElementById("status");
  const searchInput = document.getElementById("search");

  let usersData = [];

  function renderUsers(data) {
    container.innerHTML = "";

    if (data.length === 0) {
      container.innerHTML = "<p>No users found</p>";
      return;
    }

    data.forEach(user => {
      const card = document.createElement("div");
      card.className = "card";

      card.innerHTML = `
        <h3>${user.name}</h3>
        <p class="email">${user.email}</p>
        <p>🌐 ${user.website}</p>
      `;

      container.appendChild(card);
    });
  }

  function loadUsers() {
    statusDiv.textContent = "⏳ Loading...";
    statusDiv.className = "loading";
    container.innerHTML = "";

    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => {
        if (!res.ok) throw new Error("Failed request");
        return res.json();
      })
      .then(data => {
        usersData = data;
        statusDiv.textContent = "";
        renderUsers(usersData);
      })
      .catch(err => {
        statusDiv.textContent = "⚠️ Failed to load users. Check connection.";
        statusDiv.className = "error";
      });
  }

  // Search feature
  searchInput.addEventListener("input", () => {
    const value = searchInput.value.toLowerCase();
    const filtered = usersData.filter(user =>
      user.name.toLowerCase().includes(value)
    );
    renderUsers(filtered);
  });

  // Initial load
  loadUsers();
</script>

</body>
</html>
