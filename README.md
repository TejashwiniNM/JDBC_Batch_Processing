# JDBC Batch Processing Visualizer

An interactive, step-by-step visual learning tool designed to demystify **JDBC (Java Database Connectivity) Batch Processing**. This visualizer walks developers and students through how Java collects multiple `INSERT` queries in-memory and sends them to a database (MySQL) in a single network round-trip.

[![Netlify Status](https://api.netlify.com/api/v1/badges/9b7c8df0-7a0e-45fa-bb2b-741de76d8bfa/deploy-status)](https://batch-processing-jdbc.netlify.app/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://www.java.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)

---

### 🌐 [Live Demonstration on Netlify](https://batch-processing-jdbc.netlify.app/)
### 📂 [GitHub Repository Link](https://github.com/TejashwiniNM/JDBC_Batch_Processing.git)

---

## 💡 What is JDBC Batch Processing?

In traditional database operations, if you insert $N$ records, the application executes $N$ separate network calls to the database server. This introduces high latency and degrades database performance due to repeated network round-trips.

**Batch Processing** solves this by:
1. Preparing a query template using a **`PreparedStatement`** outside the insertion loop.
2. Binding parameters for each record and calling **`ps.addBatch()`**, which buffers the query inside the Java Virtual Machine (JVM) memory.
3. Sending all accumulated queries to the database server in **one single network call** using **`ps.executeBatch()`**.

This visualizer simulates this process interactively so you can see exactly when memory updates and when the network is used.

---

## 🚀 Key Learning Concept Visualized

This tool helps developers understand the critical differences between regular execution and batching:

```
❌ Traditional (Non-Batch):
   Java App ──────────[ INSERT 1 ]──────────> MySQL (Roundtrip 1)
   Java App ──────────[ INSERT 2 ]──────────> MySQL (Roundtrip 2)
   Java App ──────────[ INSERT 3 ]──────────> MySQL (Roundtrip 3)

✓ Batch Processing:
   Java App ───[ addBatch 1 ]─── (Stored in memory)
   Java App ───[ addBatch 2 ]─── (Stored in memory)
   Java App ───[ addBatch 3 ]─── (Stored in memory)
   Java App ──────────[ executeBatch() ]──────────> MySQL (1 Single Network Call)
```

---

## 🎨 Features of the Visualizer

### 1. Interactive Code Explorer
- Highlights the currently executing line of Java code on the left panel.
- Synchronizes local variable allocations (like variables `id`, `name`, `email`, `dept`, and `salary`) with the current code position.

### 2. Live Pipeline Tracker
- Displays the standard stages of the JDBC lifecycle dynamically:
  1. **Load Driver** (`Class.forName()`)
  2. **Establish Connection** (`DriverManager.getConnection()`)
  3. **Create Statement** (`con.prepareStatement()`)
  4. **Execute Statement** (`ps.executeBatch()`)
  5. **Process Result & Free Resources** (`ps.close()`, `con.close()`)

### 3. Real-Time Memory, Batch & Database Diagram
- **Java State (JVM Memory)**: Tracks values loaded from user inputs.
- **Batch Queue**: Displays query cards stacking up inside the in-memory batch.
- **MySQL Database**: Displays the live physical table inserts *only after* `executeBatch()` is invoked.

### 4. Virtual Terminal Console
- Mimics the `stdout` terminal of a running Java program.
- Color-coded messages clarify background events, network actions, and query payloads.

### 5. Control Deck
- **Next Step / Prev Step**: Step forward and backward through the code sequence at your own pace.
- **Reset**: Instantly resets the visualizer state, database records, and logs.

---

## 🛠️ Technology Stack

- **Markup**: Semantic HTML5 structures.
- **Styles**: Custom CSS3 variables, styling layouts with Flexbox and Grid, dark mode styling inspired by GitHub's aesthetics, custom animations (`rowFlash`, `stagePulse`, `ringExpand`), and responsive views.
- **Behavior**: Vanilla JavaScript (ES6+) for execution flow controller, state synchronization, dynamically updated SVG arrows, and UI rendering.

---

## 📂 Project Structure

```text
JDBC_Batch_Processing/
│
├── index.html       # The single-page visualizer containing CSS & Javascript
└── README.md        # Project documentation
```

---

## 🔧 Local Setup & Run

No build tools or heavy installations are required. You can run this visualizer locally in just a few seconds.

### Method 1: Double-Click (Simplest)
1. Clone the repository:
   ```bash
   git clone https://github.com/TejashwiniNM/JDBC_Batch_Processing.git
   ```
2. Open the folder and double-click `index.html` to run it in any modern browser.

### Method 2: Local Server (Recommended for Developers)
To run it on a local server, you can use standard node/python servers:
- **Node.js**:
  ```bash
  npm install -g serve
  serve .
  ```
- **Python**:
  ```bash
  python -m http.server 8000
  ```
Then visit `http://localhost:8000` in your browser.

---

## 📝 JDBC Code Snip Demonstrated
The core Java sequence running inside the visualizer is:
```java
// PreparedStatement is declared outside the loop to be compiled once
ps = con.prepareStatement("INSERT INTO employee VALUES(?,?,?,?,?)");

do {
    // 1. Collect inputs from Scanner
    ps.setInt(1, id);
    ps.setString(2, name);
    ps.setString(3, email);
    ps.setString(4, dept);
    ps.setDouble(5, salary);

    // 2. Add to batch (stores in memory, does NOT touch database)
    ps.addBatch();
    
    System.out.println("Add more employees? (y/n):");
} while (choice.equalsIgnoreCase("y"));

// 3. Execute all batched queries in ONE single database hit
ps.executeBatch();
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE). Feel free to use, modify, and distribute for educational purposes!
