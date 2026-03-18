<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>إشارات التداول الدقيقة</title>
  <style>
    body { 
      font-family: Arial, sans-serif; 
      background: #0d1b2a; 
      color: #ffffff; 
      padding: 20px;
    }
    h2 { color: #ffd700; text-align: center; }
    .signal {
      margin: 10px 0; 
      padding: 12px; 
      border-radius: 8px; 
      background: #1b263b;
      font-size: 18px;
      display: flex;
      justify-content: space-between;
    }
    .buy { color: #00ff00; font-weight: bold; }
    .sell { color: #ff4d4d; font-weight: bold; }
  </style>
</head>
<body>
  <h2>📈 إشارات التداول الدقيقة</h2>
  <div id="signals"></div>

  <script>
    const SIGNALS_API = "https://my-signal-bot.herokuapp.com/signals"; // ضع رابط البوت هنا

    async function fetchSignals() {
      try {
        const res = await fetch(SIGNALS_API);
        const data = await res.json();
        const container = document.getElementById("signals");
        container.innerHTML = "";
        
        data.forEach(signal => {
          const div = document.createElement("div");
          div.className = "signal " + (signal.signal === "BUY" ? "buy" : "sell");
          div.innerHTML = `🕒 ${signal.time} <span>${signal.signal}</span>`;
          container.appendChild(div);
        });
      } catch (error) {
        console.error("خطأ في جلب الإشارات:", error);
        document.getElementById("signals").innerHTML = "<p>خطأ في جلب الإشارات</p>";
      }
    }

    fetchSignals();
    setInterval(fetchSignals, 60000); // تحديث كل دقيقة
  </script>
</body>
</html>
