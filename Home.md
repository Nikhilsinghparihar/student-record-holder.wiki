student-records/
├── index.html     ← main page
├── style.css      ← external CSS (instead of inline styles)
├── script.js      ← JavaScript (instead of "js file.js")
└── server.js      ← (optional, not needed for GitHub Pages since it only hosts static files)

<--<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Records</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Student Record</h1>
  <p>This page contains the student records.</p>

  <!-- Add Button -->
  <div class="add">
    <button id="add-btn">+ Add New</button>
  </div>

  <!-- Search Box -->
  <div class="search-box">
    <input type="search" id="student-search" placeholder="Search student...">
    <button id="search-btn">Search</button>
  </div>

  <!-- Table -->
  <table>
    <thead>
      <tr>
        <th>Name</th>
        <th>Department</th>
        <th>Semester</th>
        <th>Age</th>
        <th>Fees</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody id="student-table">
      <tr>
        <td>Akshay</td>
        <td>Computer</td>
        <td>8</td>
        <td>20</td>
        <td>50000</td>
        <td><button class="edit">Edit</button> <button class="delete">Delete</button></td>
      </tr>
      <tr>
        <td>Rahul</td>
        <td>Mechanical</td>
        <td>4</td>
        <td>20</td>
        <td>50000</td>
        <td><button class="edit">Edit</button> <button class="delete">Delete</button></td>
      </tr>
    </body>
  </table>

  <script src ="script.js"></script>
</body>
</html>
-->
/* body {
  font-family: Arial, sans-serif;
  background-color: #5fe5b8;
  margin: 0;
  padding: 20px;
}

h1 {
  color: #2c3e50;
}

.add, .search-box {
  margin: 20px 0;
}

button {
  background-color: #263f58;
  color: #fff;
  border: none;
  padding: 8px 14px;
  border-radius: 4px;
  cursor: pointer;
}

button.delete {
  background-color: red;
}
button.edit {
  background-color: orange;
}

table {
  width: 100%;
  border-collapse: collapse;
}

table, th, td {
  border: 1px solid #2c3e50;
  padding: 10px;
  text-align: center;
}

*/
