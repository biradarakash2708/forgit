
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QuickTrack - Delivery Tracking</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f3f6fb;
    color: #222;
}

header {
    background: #172554;
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

.hero {
    text-align: center;
    padding: 65px 20px;
    background: #1e40af;
    color: white;
}

.hero h1 {
    font-size: 38px;
    margin-bottom: 12px;
}

.hero p {
    margin-bottom: 20px;
}

.search-box {
    display: flex;
    max-width: 550px;
    margin: auto;
    background: white;
    padding: 7px;
    border-radius: 8px;
}

.search-box input {
    flex: 1;
    min-width: 0;
    padding: 14px;
    border: none;
    outline: none;
    font-size: 16px;
}

.search-box button {
    background: #f59e0b;
    border: none;
    padding: 14px 22px;
    color: white;
    font-weight: bold;
    border-radius: 6px;
    cursor: pointer;
}

.search-box button:hover {
    background: #d97706;
}

.hint {
    margin-top: 15px;
    font-size: 13px;
}

#error {
    color: #ffe0e0;
    margin-top: 12px;
}

.tracking-card {
    max-width: 850px;
    margin: 40px auto;
    background: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 5px 20px #00000012;
}

.hidden {
    display: none;
}

.order-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-bottom: 30px;
}

.order-header p {
    margin-top: 8px;
    color: #777;
}

.status {
    background: #dbeafe;
    color: #1d4ed8;
    padding: 9px 15px;
    border-radius: 20px;
    font-size: 13px;
}

.delivery-info {
    display: flex;
    justify-content: space-between;
    background: #f8fafc;
    padding: 20px;
    border-radius: 8px;
    margin-bottom: 30px;
    gap: 15px;
}

.delivery-info small {
    color: #777;
}

.delivery-info h3 {
    margin-top: 8px;
    font-size: 17px;
}

.progress-bar {
    height: 9px;
    background: #e5e7eb;
    border-radius: 10px;
    margin: 25px 0;
    overflow: hidden;
}

#progress {
    height: 100%;
    width: 0%;
    background: #2563eb;
    transition: width 0.5s;
}

.steps {
    display: flex;
    justify-content: space-between;
    text-align: center;
    margin-bottom: 35px;
}

.step {
    flex: 1;
    color: #999;
    font-size: 13px;
}

.circle {
    width: 32px;
    height: 32px;
    border-radius: 50%;
    background: #e5e7eb;
    color: #777;
    margin: 0 auto 10px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: bold;
}

.step.active {
    color: #2563eb;
    font-weight: bold;
}

.step.active .circle {
    background: #2563eb;
    color: white;
}

hr {
    border: 0;
    border-top: 1px solid #eee;
    margin: 25px 0;
}

#timeline {
    margin-top: 25px;
    border-left: 3px solid #2563eb;
    padding-left: 20px;
}

.event {
    position: relative;
    margin-bottom: 25px;
}

.event::before {
    content: "";
    position: absolute;
    left: -27px;
    top: 3px;
    width: 11px;
    height: 11px;
    background: #2563eb;
    border-radius: 50%;
}

.event p {
    color: #777;
    font-size: 13px;
    margin-top: 5px;
}

footer {
    text-align: center;
    padding: 25px;
    color: #777;
}

@media(max-width: 600px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 0 8px;
    }

    .hero h1 {
        font-size: 28px;
    }

    .tracking-card {
        margin: 20px 12px;
        padding: 18px;
    }

    .steps {
        gap: 5px;
    }

    .step {
        font-size: 10px;
    }

    .delivery-info h3 {
        font-size: 14px;
    }

    .search-box button {
        padding: 12px;
    }
}
</style>
</head>

<body>

<header>
    <h2>📦 QuickTrack</h2>
    <nav>
        <a href="#">Home</a>
        <a href="#">Track Order</a>
        <a href="#">Contact</a>
    </nav>
</header>

<section class="hero">
    <h1>Track Your Delivery</h1>
    <p>Know exactly where your package is.</p>

    <div class="search-box">
        <input type="text" id="trackingId"
            placeholder="Enter Tracking ID">
        <button onclick="trackOrder()">Track Now</button>
    </div>

    <p class="hint">Try: QT12345, QT67890, QT11111</p>
    <p id="error"></p>
</section>

<main id="trackingResult" class="tracking-card hidden">

    <div class="order-header">
        <div>
            <h2>Shipment Details</h2>
            <p>Tracking ID: <strong id="orderId"></strong></p>
        </div>
        <span class="status" id="status"></span>
    </div>

    <div class="delivery-info">
        <div>
            <small>Expected Delivery</small>
            <h3 id="deliveryDate"></h3>
        </div>

        <div>
            <small>Current Location</small>
            <h3 id="location"></h3>
        </div>
    </div>

    <h3>Delivery Progress</h3>

    <div class="progress-bar">
        <div id="progress"></div>
    </div>

    <div class="steps">
        <div class="step" id="step1">
            <div class="circle">✓</div>
            <p>Order Placed</p>
        </div>

        <div class="step" id="step2">
            <div class="circle">✓</div>
            <p>Shipped</p>
        </div>

        <div class="step" id="step3">
            <div class="circle">✓</div>
            <p>Out for Delivery</p>
        </div>

        <div class="step" id="step4">
            <div class="circle">✓</div>
            <p>Delivered</p>
        </div>
    </div>

    <hr>

    <h3>Shipment Timeline</h3>
    <div id="timeline"></div>

</main>

<footer>
    <p>© 2026 QuickTrack. All Rights Reserved.</p>
</footer>

<script>
const orders = {
    "QT12345": {
        status: "In Transit",
        progress: 50,
        location: "Pune",
        date: "24 Dec 2026",
        currentStep: 2,
        events: [
            ["Order Placed", "18 Dec 2026 - 10:30 AM"],
            ["Package Shipped", "19 Dec 2026 - 09:00 AM"],
            ["Arrived at Pune Hub", "19 Dec 2026 - 04:30 PM"]
        ]
    },

    "QT67890": {
        status: "Out for Delivery",
        progress: 75,
        location: "Mumbai",
        date: "20 Dec 2026",
        currentStep: 3,
        events: [
            ["Order Placed", "17 Dec 2026"],
            ["Package Shipped", "18 Dec 2026"],
            ["Reached Mumbai Hub", "19 Dec 2026"],
            ["Out for Delivery", "19 Dec 2026 - 09:00 AM"]
        ]
    },

    "QT11111": {
        status: "Delivered",
        progress: 100,
        location: "Bangalore",
        date: "19 Dec 2026",
        currentStep: 4,
        events: [
            ["Order Placed", "16 Dec 2026"],
            ["Package Shipped", "17 Dec 2026"],
            ["Out for Delivery", "19 Dec 2026"],
            ["Delivered Successfully", "19 Dec 2026 - 02:30 PM"]
        ]
    }
};

function trackOrder() {

    const id = document.getElementById("trackingId")
        .value.trim().toUpperCase();

    const result = document.getElementById("trackingResult");
    const error = document.getElementById("error");

    if (!id) {
        error.textContent = "Please enter a tracking ID.";
        result.classList.add("hidden");
        return;
    }

    const order = orders[id];

    if (!order) {
        error.textContent = "Invalid tracking ID. Please try again.";
        result.classList.add("hidden");
        return;
    }

    error.textContent = "";
    result.classList.remove("hidden");

    document.getElementById("orderId").textContent = id;
    document.getElementById("status").textContent = order.status;
    document.getElementById("location").textContent = order.location;
    document.getElementById("deliveryDate").textContent = order.date;

    document.getElementById("progress").style.width =
        order.progress + "%";

    // Update delivery steps
    for (let i = 1; i <= 4; i++) {
        const step = document.getElementById("step" + i);

        if (i <= order.currentStep) {
            step.classList.add("active");
        } else {
            step.classList.remove("active");
        }
    }

    // Update timeline
    const timeline = document.getElementById("timeline");

    timeline.innerHTML = "";

    order.events.slice().reverse().forEach(event => {

        const div = document.createElement("div");
        div.className = "event";

        const title = document.createElement("h4");
        title.textContent = event[0];

        const date = document.createElement("p");
        date.textContent = event[1];

        div.appendChild(title);
        div.appendChild(date);

        timeline.appendChild(div);
    });

    result.scrollIntoView({
        behavior: "smooth",
        block: "start"
    });
}

// Enter key support
document.getElementById("trackingId")
.addEventListener("keydown", function(event) {
    if (event.key === "Enter") {
        trackOrder();
    }
});
</script>

</body>
</html>
