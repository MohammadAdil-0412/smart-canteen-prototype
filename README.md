💻 Web Page Program: Smart Canteen Intelligence
1. The Data Structure (JavaScript)
We'll use a simple JavaScript array to store the simulated waste data, as setting up a backend DB takes too much hackathon time.
2. File Structure
You will need three files:
 * index.html (The Dashboard)
 * input.html (The Simulated Waste Input Station)
 * style.css (Shared Styles)
File 1: input.html (The Waste Input Station)
This is the simulated interface for users to log waste.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Waste Input Station</title>
    <link rel="stylesheet" href="style.css">
</head>
<body class="input-page">
    <header>
        <h1>🗑️ Waste Logging Station</h1>
        <p>Simulate logging discarded food waste.</p>
    </header>

    <main class="container">
        <div id="input-form">
            <label for="plate-id">Plate ID / User Code (Optional)</label>
            <input type="text" id="plate-id" value="USER-404" required>

            <label for="category">Food Item Wasted</label>
            <select id="category" required>
                <option value="Rice">Rice</option>
                <option value="Bread/Roti">Bread/Roti</option>
                <option value="Vegetable">Vegetable Curry</option>
                <option value="Meat">Meat/Protein</option>
                <option value="Dessert">Dessert</option>
            </select>

            <label for="weight">Waste Weight (grams)</label>
            <input type="number" id="weight" value="150" min="1" required>

            <button onclick="logWaste()">Log Waste Data</button>
        </div>
        <p id="message" style="margin-top: 20px; font-weight: bold;"></p>
        <p><a href="index.html">Go to Manager Dashboard</a></p>
    </main>

    <script>
        const STORAGE_KEY = 'canteenWasteData';

        function logWaste() {
            const plateId = document.getElementById('plate-id').value;
            const category = document.getElementById('category').value;
            const weight = parseFloat(document.getElementById('weight').value);
            const messageEl = document.getElementById('message');

            if (isNaN(weight) || weight <= 0) {
                messageEl.textContent = "Please enter a valid waste weight.";
                messageEl.style.color = 'red';
                return;
            }

            const wasteEntry = {
                plateId: plateId,
                category: category,
                weight: weight, // in grams
                timestamp: new Date().toISOString()
            };

            // Retrieve existing data or initialize an empty array
            let storedData = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
            
            // Add new entry
            storedData.push(wasteEntry);
            
            // Save updated data to Local Storage
            localStorage.setItem(STORAGE_KEY, JSON.stringify(storedData));

            messageEl.textContent = `✅ Successfully logged ${weight}g of ${category} waste!`;
            messageEl.style.color = 'green';
            
            // Clear or reset inputs for next log (optional)
            document.getElementById('weight').value = 50; 
            document.getElementById('plate-id').value = 'USER-' + Math.floor(Math.random() * 900 + 100);
        }

        // Initialize with a random user ID for quick demo
        window.onload = () => {
             document.getElementById('plate-id').value = 'USER-' + M
File 2: index.html (The Dashboard)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Canteen Intelligence Dashboard</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
</head>
<body>
    <header>
        <h1>📊 Canteen Intelligence Dashboard</h1>
        <p>Smart Zero-Waste Management System</p>
    </header>

    <main class="container">
        <div id="kpi-grid">
            <div class="kpi-card total-waste">
                <h2>Total Waste Today</h2>
                <p id="total-waste-display">0.0 kg</p>
            </div>
            <div class="kpi-card reduction-target">
                <h2>Reduction Target</h2>
                <p>15% vs Baseline</p>
            </div>
            <div class="kpi-card alert-status">
                <h2>Waste Alert Status</h2>
                <p id="alert-display" class="status-ok">STATUS: OK</p>
            </div>
        </div>

        <section class="chart-section">
            <h2>Top Wasted Categories (By Weight)</h2>
            <canvas id="wasteChart"></canvas>
        </section>

        <section class="suggestions">
            <h2>🍴 Actionable Intelligence</h2>
            <p id="suggestions-text">No immediate action needed. Monitor 'Rice' waste closely.</p>
        </section>

        <p><a href="input.html">Go to Waste Input Station</a></p>
    </main>

    <script>
        const STORAGE_KEY = 'canteenWasteData';
        let wasteChart; // To hold the Chart.js instance

        function loadAndDisplayData() {
            const storedData = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
            
            // --- 1. Calculate Total Waste and Category Breakdown ---
            let totalWeight = 0;
            const categoryMap = {};

            storedData.forEach(entry => {
                totalWeight += entry.weight;
                categoryMap[entry.category] = (categoryMap[entry.category] || 0) + entry.weight;
            });

            // --- 2. Update KPI Displays ---
            document.getElementById('total-waste-display').textContent = 
                `${(totalWeight / 1000).toFixed(2)} kg`; // Convert grams to kg

            // --- 3. Update Alert Status and Suggestions ---
            const totalKg = totalWeight / 1000;
            const alertEl = document.getElementById('alert-display');
            const suggestionsEl = document.getElementById('suggestions-text');

            if (totalKg > 15) { // Arbitrary high threshold for demo
                alertEl.textContent = "ALERT: HIGH WASTE VOLUME";
                alertEl.className = 'status-alert';
                suggestionsEl.textContent = "URGENT: Waste exceeded 15kg. Review 'Rice' portion sizes immediately to reduce costs.";
            } else {
                alertEl.textContent = "STATUS: OK";
                alertEl.className = 'status-ok';
                suggestionsEl.textContent = `No immediate action needed. Total waste is manageable at ${totalKg.toFixed(2)}kg.`;
            }

            // --- 4. Prepare and Render Chart ---
            const categories = Object.keys(categoryMap);
            const weights = Object.values(categoryMap);

            renderChart(categories, weights);
        }

        function renderChart(labels, data) {
            const ctx = document.getElementById('wasteChart').getContext('2d');
            
            // Destroy previous chart instance to avoid conflicts
            if (wasteChart) {
                wasteChart.destroy();
            }

            wasteChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: labels,
                    datasets: [{
                        label: 'Weight (grams)',
                        data: data,
                        backgroundColor: [
                            '#FF6384',
                            '#36A2EB',
                            '#FFCE56',
                            '#4BC0C0',
                            '#9966FF'
                        ],
                        hoverOffset: 4
                    }]
                },
                options: {
                    responsive: true,
                    scales: {
                        y: {
                            beginAtZero: true
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        },
                        title: {
                            display: true,
                            text: 'Waste Breakdown'
                        }
                    }
                }
            });
        }

        // Load data when the page loads
        window.onload = loadAndDisplayData;
        
        // Auto-refresh for a dynamic hackathon demo effect
        setInterval(loadAndDisplayData, 60000); // Refreshes data every 5 seconds
    </script>
</body>
</html>
File 3: style.css (Shared Styles)
body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
    background-color: #f4f7f6;
    color: #333;
}

header {
    background-color: #007bff;
    color: white;
    padding: 20px 0;
    text-align: center;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

header h1 {
    margin: 0;
    font-size: 2em;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 30px auto;
    padding: 20px;
    background: white;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

/* --- Input Station Styles --- */
.input-page .container {
    max-width: 600px;
    text-align: center;
}

#input-form label {
    display: block;
    text-align: left;
    margin: 15px 0 5px;
    font-weight: bold;
}

#input-form input, #input-form select {
    width: 100%;
    padding: 10px;
    margin-bottom: 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
    box-sizing: border-box; /* Important for padding/width */
}

#input-form button {
    background-color: #28a745;
    color: white;
    padding: 15px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-size: 1.1em;
    margin-top: 20px;
    width: 100%;
}

#input-form button:hover {
    background-color: #218838;
}


/* --- Dashboard Styles --- */
#kpi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-bottom: 30px;
}

.kpi-card {
    background-color: #e9ecef;
    padding: 20px;
    border-radius: 8px;
    text-align: center;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.kpi-card h2 {
    font-size: 1em;
    color: #555;
    margin-top: 0;
}

.kpi-card p {
    font-size: 2.5em;
    font-weight: bold;
    margin: 5px 0 0;
}

.chart-section {
    padding: 20px;
    background: #ffffff;
    border-radius: 8px;
    margin-bottom: 30px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.suggestions {
    background-color: #fff3cd; /* Light warning color */
    border-left: 5px solid #ffc107;
    padding: 15px;
    margin-bottom: 30px;
    border-radius: 4px;
}

.suggestions h2 {
    color: #856404;
    margin-top: 0;
}

.status-ok {
    color: #28a745;
}

.status-alert {
    color: #dc3545;
    animation: pulse 1s infinite alternate;
}

@keyframes pulse {
    from { opacity: 1; }
    to { opacity: 0.7; }
}

a {
    color: #007bff;
    text-decoration: none;
    font-weight: bold;
}
