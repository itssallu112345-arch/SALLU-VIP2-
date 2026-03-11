<!DOCTYPE html>
<html lang="ur">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moji User App & VIP Signals</title>
    <style>
        /* Existing Moji Styles */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        .container { width: 100%; max-width: 400px; }
        .login-card, .dashboard, .signal-screen {
            background: white;
            border-radius: 24px;
            padding: 30px;
            box-shadow: 0 25px 50px rgba(0,0,0,0.3);
            text-align: center;
        }
        .logo { width: 80px; height: 80px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); border-radius: 20px; display: flex; align-items: center; justify-content: center; margin: 0 auto 20px; font-size: 40px; }
        h1, h2 { color: #333; margin-bottom: 10px; }
        .subtitle { color: #666; margin-bottom: 30px; font-size: 14px; }
        .input-group { margin-bottom: 20px; text-align: left; }
        label { display: block; margin-bottom: 8px; color: #555; font-weight: 600; font-size: 14px; }
        input, select { width: 100%; padding: 15px; border: 2px solid #e0e0e0; border-radius: 12px; font-size: 16px; }
        .btn { width: 100%; padding: 16px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border: none; border-radius: 12px; font-size: 18px; font-weight: 600; cursor: pointer; transition: 0.3s; margin-top: 10px; }
        .btn-vip { background: linear-gradient(135deg, #f56565 0%, #c53030 100%); margin-bottom: 15px; }
        .message { padding: 15px; border-radius: 12px; margin-top: 20px; display: none; }
        .success { background: #c6f6d5; color: #22543d; display: block; }
        .error { background: #fed7d7; color: #742a2a; display: block; }
        
        /* Signal Screen Specific Styles */
        .signal-screen { background-color: #000; color: #fff; border: 2px solid red; display: none; }
        .signal-screen h2 { color: red; }
        .signal-screen select { background: #222; color: yellow; height: 150px; }
        #signals-box { margin-top: 20px; background: #111; padding: 10px; border-radius: 8px; border: 1px solid #333; max-height: 200px; overflow-y: auto; text-align: left; }
        .signal-item { padding: 8px; border-bottom: 1px solid #222; color: #00ff00; font-weight: bold; }
        .back-btn { background: #4a5568; margin-top: 10px; }
    </style>
</head>
<body>

    <div class="container">
        <div id="loginScreen" class="login-card">
            <div class="logo">🔐</div>
            <h1>Welcome Back</h1>
            <div id="deviceIdDisplay" style="font-size: 12px; color: #666; margin-bottom: 20px;">Loading ID...</div>
            <div class="input-group">
                <label>Enter Access Key</label>
                <input type="text" id="accessKey" placeholder="MOJI-XXXX-XXXX">
            </div>
            <button class="btn" onclick="verifyKey()">🔓 Unlock Access</button>
            <div id="message" class="message"></div>
        </div>

        <div id="dashboard" class="dashboard" style="display:none;">
            <div class="user-avatar" style="font-size: 50px;">👤</div>
            <h2 id="userName">Welcome!</h2>
            <div id="userPlan" style="color: #667eea; font-weight: bold; margin-bottom: 20px;">Plan</div>
            
            <button class="btn btn-vip" onclick="openSignals()">🚀 Open VIP Signals</button>
            
            <button class="btn back-btn" onclick="logout()">🚪 Logout</button>
        </div>

        <div id="signalScreen" class="signal-screen">
            <h2>SALLU TRADE VIP</h2>
            <p style="color:yellow; font-size: 12px;">Mobile: +9203490214241</p>
            
            <label style="color:white;">Select Pairs (Ctrl+Click):</label>
            <select id="pair-selection" multiple>
                <option value="NZDCAD-OTC">NZDCAD-OTC</option>
              <option value="NZDCHF-OTC">NZDCHF-OTC</option>
              <option value="USDEGP-OTC">USDEGP-OTC</option>
        
              <option value="USDBDT-OTC">USDBDT-OTC</option>
              <option value="USDMXN-OTC">USDMXN-OTC</option>
              <option value="USDINR-OTC">USDINR-OTC</option>
              <option value="USDPKR-OTC">USDPKR-OTC</option>
            <option value="BRLUSD-OTC">BRLUSD-OTC</option>
            <option value="EURUSD-OTC">EURUSD-OTC</option>
            <option value="GBPUSD-OTC">GBPUSD-OTC</option>
            <option value="AUDUSD-OTC">AUDUSD-OTC</option>
            <option value="USDJPY-OTC">USDJPY-OTC</option>
            <option value="USDCAD-OTC">USDCAD-OTC</option>
            <option value="EURGBP-OTC">EURGBP-OTC</option>
            <option value="BITCOIN-OTC">BITCOIN-OTC</option>
            <option value="USCRUDE-OTC">USCRUDE-OTC</option>
            <option value="EURUSD">EURUSD (Real)</option>
            <option value="GBPUSD">GBPUSD (Real)</option>
            <option value="USDJPY">USDJPY (Real)</option>
            <option value="NZDUSD">NZDUSD (Real)</option>
            <option value="NZDJPY">NZDJPY (Real)</option>
       <option value="OIN-OTC">BITCOIN-OTC</option>
            </select>

            <button class="btn" style="background: red;" onclick="generateMultipleSignals()">GENERATE SIGNALS</button>
            
            <div id="signals-box">
                <div id="signal-list" style="color: #666; text-align: center;">Signals will appear here...</div>
            </div>
            <div id="cooldown-message" style="color:red; font-size:12px; margin-top:5px;"></div>
            
            <button class="btn back-btn" onclick="backToDash()">⬅️ Back to Dashboard</button>
        </div>
    </div>

    <script>
        // Device ID Logic
        function getDeviceId() {
            let id = localStorage.getItem('mojiDeviceId') || 'DEV-' + Math.random().toString(36).substring(2, 10).toUpperCase();
            localStorage.setItem('mojiDeviceId', id);
            return id;
        }
        const deviceId = getDeviceId();
        document.getElementById('deviceIdDisplay').textContent = "Device ID: " + deviceId;

        // Login Verification
        function verifyKey() {
            const key = document.getElementById('accessKey').value.trim().toUpperCase();
            const keys = JSON.parse(localStorage.getItem('mojiKeys')) || [];
            const keyData = keys.find(k => k.key === key);

            if (!keyData) {
                showMsg('❌ Invalid Key!', 'error');
                return;
            }
            if (keyData.deviceId !== deviceId) {
                showMsg('❌ Not for this device!', 'error');
                return;
            }

            localStorage.setItem('mojiSession', JSON.stringify({key, isActive: true}));
            showMsg('✅ Verified!', 'success');
            setTimeout(() => { showDashboard(keyData); }, 1000);
        }

        function showDashboard(data) {
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('signalScreen').style.display = 'none';
            document.getElementById('dashboard').style.display = 'block';
            document.getElementById('userName').textContent = "Hello, " + data.customerName;
            document.getElementById('userPlan').textContent = data.planName + " Active";
        }

        function openSignals() {
            document.getElementById('dashboard').style.display = 'none';
            document.getElementById('signalScreen').style.display = 'block';
        }

        function backToDash() {
            document.getElementById('signalScreen').style.display = 'none';
            document.getElementById('dashboard').style.display = 'block';
        }

        function showMsg(txt, cls) {
            const el = document.getElementById('message');
            el.textContent = txt;
            el.className = 'message ' + cls;
        }

        function logout() {
            localStorage.removeItem('mojiSession');
            location.reload();
        }

        // Signal Generation Logic
        let lastClick = null;
        function generateMultipleSignals() {
            const now = new Date();
            if (lastClick && (now - lastClick < 120000)) {
                document.getElementById('cooldown-message').innerText = "WAIT 2 MIN";
                return;
            }

            const selected = Array.from(document.getElementById('pair-selection').selectedOptions);
            if (selected.length === 0) return alert("Select a pair!");

            let html = "";
            const dirs = ["CALL 🚀", "PUT 📉"];
            selected.forEach((opt, i) => {
                const time = new Date(now.getTime() + (i + 1) * 60000).toTimeString().split(" ")[0].slice(0, 5);
                html += `<div class="signal-item"><span>[${time}]</span> ${opt.value} ➡️ ${dirs[Math.floor(Math.random()*2)]}</div>`;
            });
            document.getElementById('signal-list').innerHTML = html;
            lastClick = now;
        }
    </script>
</body>
</html>
