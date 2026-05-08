<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>FunTrade - KES Trading Platform</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #0f0f1a 0%, #1a1a2e 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #e2e8f0;
            min-height: 100vh;
            padding: 20px;
        }

        /* Main Container */
        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        /* Header */
        .header {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid rgba(249, 115, 22, 0.3);
            padding-bottom: 15px;
            margin-bottom: 25px;
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            font-size: 28px;
        }

        .logo-text {
            font-size: 28px;
            font-weight: 900;
            background: linear-gradient(135deg, #f97316, #ea580c);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .fun-badge {
            background: rgba(249, 115, 22, 0.2);
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }

        /* Wallet Card */
        .wallet-card {
            background: rgba(30, 30, 46, 0.9);
            backdrop-filter: blur(10px);
            padding: 12px 20px;
            border-radius: 16px;
            border: 1px solid rgba(71, 85, 105, 0.6);
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .wallet-item {
            display: flex;
            align-items: center;
            gap: 8px;
            font-family: monospace;
            font-weight: bold;
        }

        /* Buttons */
        button {
            cursor: pointer;
            transition: all 0.2s ease;
            font-weight: 600;
        }

        button:hover {
            transform: translateY(-1px);
        }

        button:active {
            transform: translateY(1px);
        }

        /* Grid Layout */
        .main-grid {
            display: grid;
            grid-template-columns: 1fr 380px;
            gap: 24px;
        }

        @media (max-width: 900px) {
            .main-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Cards */
        .card {
            background: rgba(30, 30, 46, 0.8);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            border: 1px solid rgba(71, 85, 105, 0.5);
            padding: 24px;
            margin-bottom: 20px;
        }

        .rate-card {
            background: linear-gradient(135deg, rgba(30, 30, 46, 0.9), rgba(20, 20, 35, 0.95));
        }

        .rate-value {
            font-size: 48px;
            font-weight: 900;
            color: #f97316;
            font-family: monospace;
        }

        /* Amount Buttons */
        .amount-buttons {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            margin: 15px 0;
        }

        .amount-btn {
            background: #1e293b;
            border: 1px solid #334155;
            padding: 10px 24px;
            border-radius: 12px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s;
        }

        .amount-btn.active {
            background: #f97316;
            border-color: #f97316;
            color: white;
        }

        .amount-btn:hover {
            background: #334155;
        }

        /* Trade Buttons */
        .trade-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            margin: 20px 0;
        }

        .btn-buy {
            background: #059669;
            border: none;
            padding: 14px;
            border-radius: 14px;
            font-size: 20px;
            font-weight: bold;
            color: white;
        }

        .btn-buy:hover {
            background: #047857;
        }

        .btn-sell {
            background: #dc2626;
            border: none;
            padding: 14px;
            border-radius: 14px;
            font-size: 20px;
            font-weight: bold;
            color: white;
        }

        .btn-sell:hover {
            background: #b91c1c;
        }

        /* Chat Box */
        .chat-container {
            background: rgba(30, 30, 46, 0.9);
            border-radius: 20px;
            border: 1px solid rgba(71, 85, 105, 0.5);
            height: 600px;
            display: flex;
            flex-direction: column;
        }

        .chat-header {
            padding: 16px;
            border-bottom: 1px solid #334155;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 16px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .message-system {
            background: rgba(249, 115, 22, 0.1);
            border-left: 3px solid #f97316;
            padding: 8px 12px;
            border-radius: 8px;
            font-size: 13px;
        }

        .message-user {
            background: #1e293b;
            padding: 8px 12px;
            border-radius: 8px;
            font-size: 13px;
        }

        .message-username {
            color: #34d399;
            font-weight: bold;
        }

        .chat-input-area {
            padding: 16px;
            border-top: 1px solid #334155;
            display: flex;
            gap: 10px;
        }

        .chat-input {
            flex: 1;
            background: #0f172a;
            border: 1px solid #334155;
            padding: 10px;
            border-radius: 12px;
            color: white;
            outline: none;
        }

        .chat-input:focus {
            border-color: #f97316;
        }

        .chat-send {
            background: #f97316;
            border: none;
            padding: 10px 20px;
            border-radius: 12px;
            font-weight: bold;
        }

        /* Modal */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        .modal-content {
            background: #1e293b;
            padding: 30px;
            border-radius: 24px;
            width: 350px;
            border: 1px solid #f97316;
        }

        .modal input {
            width: 100%;
            background: #0f172a;
            border: 1px solid #334155;
            padding: 10px;
            border-radius: 10px;
            color: white;
            margin: 10px 0;
            outline: none;
        }

        .modal input:focus {
            border-color: #f97316;
        }

        /* Cookie Banner */
        .cookie-banner {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: #0f172a;
            border-top: 2px solid #f97316;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
            z-index: 100;
        }

        .cookie-btn {
            background: #f97316;
            border: none;
            padding: 8px 24px;
            border-radius: 30px;
            font-weight: bold;
        }

        /* Utility */
        .text-orange {
            color: #f97316;
        }

        .flex-between {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .mt-20 {
            margin-top: 20px;
        }

        .mb-10 {
            margin-bottom: 10px;
        }

        .auth-buttons {
            display: flex;
            gap: 10px;
        }

        .btn-login {
            background: #f97316;
            border: none;
            padding: 8px 20px;
            border-radius: 12px;
        }

        .btn-signup {
            background: #334155;
            border: none;
            padding: 8px 20px;
            border-radius: 12px;
        }

        .btn-logout {
            background: #ef4444;
            border: none;
            padding: 8px 16px;
            border-radius: 10px;
            font-size: 12px;
        }

        .custom-input {
            background: #0f172a;
            border: 1px solid #334155;
            padding: 8px 12px;
            border-radius: 10px;
            width: 120px;
            color: white;
        }

        hr {
            border-color: #334155;
            margin: 15px 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header -->
        <div class="header">
            <div class="logo-area">
                <span class="logo-icon">📈</span>
                <span class="logo-text">FunTrade</span>
                <span class="fun-badge">⚡ Fun Mode</span>
            </div>
            <div id="walletDisplay" class="wallet-card">
                <div class="wallet-item">💰 KES <span id="walletBalance">0.00</span></div>
                <div class="wallet-item">🎮 UNITS <span id="unitBalance">0.0000</span></div>
                <div class="wallet-item">💎 TOTAL <span id="totalWorth">0.00</span> KES</div>
            </div>
            <div id="authButtons" class="auth-buttons"></div>
        </div>

        <!-- Main Grid -->
        <div class="main-grid">
            <!-- Trading Section -->
            <div>
                <!-- Rate Card -->
                <div class="card rate-card">
                    <div class="flex-between">
                        <div>
                            <div style="font-size: 12px; color: #94a3b8;">CURRENT MARKET RATE</div>
                            <div class="rate-value" id="rateValue">0.0000</div>
                            <div style="font-size: 12px;">KES / unit</div>
                        </div>
                        <div style="display: flex; gap: 10px;">
                            <button id="randomizeBtn" style="background: #334155; border: none; padding: 8px 16px; border-radius: 10px;">🎲 Wiggle</button>
                            <button id="resetRateBtn" style="background: #334155; border: none; padding: 8px 16px; border-radius: 10px;">📊 Reset</button>
                        </div>
                    </div>
                    <div style="font-size: 11px; color: #64748b; margin-top: 12px;">
                        🔄 Auto-updates every 20 seconds • Dynamic pricing
                    </div>
                </div>

                <!-- Trade Card -->
                <div class="card">
                    <h3 style="font-size: 20px; margin-bottom: 16px;">💱 Quick Trade</h3>
                    
                    <div style="margin-bottom: 16px;">
                        <div style="margin-bottom: 10px;">📦 Trade Amount (KES)</div>
                        <div class="amount-buttons">
                            <button class="amount-btn" data-amount="100">100 KES</button>
                            <button class="amount-btn" data-amount="200">200 KES</button>
                            <button class="amount-btn" data-amount="500">500 KES</button>
                        </div>
                        <div style="display: flex; gap: 10px; align-items: center;">
                            <span style="font-size: 12px; color: #94a3b8;">Custom:</span>
                            <input type="number" id="customAmount" class="custom-input" placeholder="Amount">
                            <button id="applyCustomBtn" style="background: #334155; border: none; padding: 8px 16px; border-radius: 8px;">Apply</button>
                        </div>
                    </div>

                    <div class="trade-grid">
                        <button id="buyBtn" class="btn-buy">📥 BUY</button>
                        <button id="sellBtn" class="btn-sell">📤 SELL</button>
                    </div>

                    <hr>
                    
                    <div class="flex-between">
                        <button id="withdrawBtn" style="background: #d97706; border: none; padding: 10px 20px; border-radius: 12px;">💰 Withdraw KES</button>
                        <button id="howToTradeBtn" style="background: transparent; border: none; color: #94a3b8; cursor: pointer;">❓ How to Trade</button>
                    </div>
                </div>

                <!-- Stats -->
                <div class="card" style="padding: 12px 20px;">
                    <div style="display: flex; gap: 20px; font-size: 12px; color: #94a3b8;">
                        <span>📊 24h Volume: 3,240 KES</span>
                        <span>👥 Active: 7 traders</span>
                        <span>🎯 0% Fees</span>
                    </div>
                </div>
            </div>

            <!-- Chat Section -->
            <div class="chat-container">
                <div class="chat-header">
                    <span>💬</span>
                    <span style="font-weight: bold;">Live Tavern</span>
                    <span style="font-size: 10px; background: #334155; padding: 2px 8px; border-radius: 10px;">system + chat</span>
                </div>
                <div id="chatMessages" class="chat-messages"></div>
                <div class="chat-input-area">
                    <input type="text" id="chatInput" class="chat-input" placeholder="Login to chat" disabled>
                    <button id="sendChatBtn" class="chat-send" disabled>📨 Send</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Cookie Banner -->
    <div id="cookieBanner" class="cookie-banner">
        <span>🍪 This website uses cookies to enhance the user experience.</span>
        <button id="acceptCookies" class="cookie-btn">I understand</button>
    </div>

    <script>
        // ========== DATA ==========
        let users = [];
        let currentUser = null;
        let currentRate = 42.85;
        let selectedAmount = 100;
        let chatMessages = [];

        // Load from localStorage
        function loadData() {
            const storedUsers = localStorage.getItem('funTrade_users');
            if (storedUsers) {
                users = JSON.parse(storedUsers);
            } else {
                users = [
                    { id: 1, username: "Getta", password: "pass123", walletKES: 720.00, units: 12.35 },
                    { id: 2, username: "TraderJoe", password: "joe123", walletKES: 500.00, units: 0 }
                ];
                saveUsers();
            }

            const storedChat = localStorage.getItem('funTrade_chat');
            if (storedChat) {
                chatMessages = JSON.parse(storedChat);
            } else {
                chatMessages = [
                    { type: "system", sender: "System", text: "CONGRATULATIONS @Getta on your withdrawal of 200.00", timestamp: Date.now() - 3600000 },
                    { type: "system", sender: "System", text: "CONGRATULATIONS @Getta on your withdrawal of 100.00", timestamp: Date.now() - 1800000 },
                    { type: "system", sender: "System", text: "⚡ Fun Mode Activated! Buy/Sell with live rate.", timestamp: Date.now() }
                ];
                saveChat();
            }
        }

        function saveUsers() {
            localStorage.setItem('funTrade_users', JSON.stringify(users));
        }

        function saveChat() {
            localStorage.setItem('funTrade_chat', JSON.stringify(chatMessages));
        }

        function addSystemMessage(text) {
            chatMessages.unshift({ type: "system", sender: "System", text: text, timestamp: Date.now() });
            if (chatMessages.length > 100) chatMessages.pop();
            saveChat();
            renderChat();
        }

        function addUserMessage(username, message) {
            chatMessages.unshift({ type: "user", sender: username, text: message, timestamp: Date.now() });
            if (chatMessages.length > 100) chatMessages.pop();
            saveChat();
            renderChat();
        }

        function renderChat() {
            const container = document.getElementById('chatMessages');
            if (!container) return;
            container.innerHTML = '';
            for (let msg of chatMessages) {
                const div = document.createElement('div');
                if (msg.type === 'system') {
                    div.className = 'message-system';
                    div.innerHTML = `🔔 <strong>System:</strong> ${escapeHtml(msg.text)}`;
                } else {
                    div.className = 'message-user';
                    div.innerHTML = `<span class="message-username">@${escapeHtml(msg.sender)}</span>: ${escapeHtml(msg.text)}`;
                }
                container.appendChild(div);
            }
        }

        function escapeHtml(str) {
            return str.replace(/[&<>]/g, function(m) {
                if (m === '&') return '&amp;';
                if (m === '<') return '&lt;';
                if (m === '>') return '&gt;';
                return m;
            });
        }

        function updateWalletUI() {
            if (currentUser) {
                document.getElementById('walletBalance').innerText = currentUser.walletKES.toFixed(2);
                document.getElementById('unitBalance').innerText = currentUser.units.toFixed(4);
                const totalValue = currentUser.walletKES + (currentUser.units * currentRate);
                document.getElementById('totalWorth').innerText = totalValue.toFixed(2);
            } else {
                document.getElementById('walletBalance').innerText = "0.00";
                document.getElementById('unitBalance').innerText = "0.0000";
                document.getElementById('totalWorth').innerText = "0.00";
            }
        }

        function updateRateUI() {
            document.getElementById('rateValue').innerText = currentRate.toFixed(4);
        }

        function highlightSelectedAmount() {
            document.querySelectorAll('.amount-btn').forEach(btn => {
                const val = parseInt(btn.getAttribute('data-amount'));
                if (val === selectedAmount) {
                    btn.classList.add('active');
                } else {
                    btn.classList.remove('active');
                }
            });
        }

        // Trading Functions
        function buy() {
            if (!currentUser) { alert("🔐 Please login first!"); return; }
            let amount = selectedAmount;
            if (amount <= 0) { alert("Invalid amount"); return; }
            if (currentUser.walletKES < amount) {
                alert(`❌ Insufficient balance! You have KES ${currentUser.walletKES.toFixed(2)}`);
                return;
            }
            const unitsBought = amount / currentRate;
            currentUser.walletKES -= amount;
            currentUser.units += unitsBought;
            
            const index = users.findIndex(u => u.id === currentUser.id);
            if (index !== -1) users[index] = currentUser;
            saveUsers();
            updateWalletUI();
            addSystemMessage(`✨ @${currentUser.username} bought ${unitsBought.toFixed(4)} units for ${amount.toFixed(2)} KES (rate ${currentRate.toFixed(4)})`);
        }

        function sell() {
            if (!currentUser) { alert("🔐 Please login first!"); return; }
            let amount = selectedAmount;
            if (amount <= 0) { alert("Invalid amount"); return; }
            const unitsRequired = amount / currentRate;
            if (currentUser.units < unitsRequired) {
                alert(`❌ Not enough units! You have ${currentUser.units.toFixed(4)} units`);
                return;
            }
            currentUser.units -= unitsRequired;
            currentUser.walletKES += amount;
            
            const index = users.findIndex(u => u.id === currentUser.id);
            if (index !== -1) users[index] = currentUser;
            saveUsers();
            updateWalletUI();
            addSystemMessage(`📉 @${currentUser.username} sold ${unitsRequired.toFixed(4)} units for ${amount.toFixed(2)} KES`);
        }

        function withdraw() {
            if (!currentUser) { alert("Login to withdraw"); return; }
            let amount = prompt("💰 Enter amount to withdraw (KES):", "100");
            if (!amount) return;
            let wd = parseFloat(amount);
            if (isNaN(wd) || wd <= 0) { alert("Invalid amount"); return; }
            if (currentUser.walletKES < wd) {
                alert(`Insufficient balance. Max: ${currentUser.walletKES.toFixed(2)} KES`);
                return;
            }
            currentUser.walletKES -= wd;
            const index = users.findIndex(u => u.id === currentUser.id);
            users[index] = currentUser;
            saveUsers();
            updateWalletUI();
            addSystemMessage(`🏆 CONGRATULATIONS @${currentUser.username} on your withdrawal of ${wd.toFixed(2)}`);
            alert(`✅ Withdrew ${wd.toFixed(2)} KES successfully!`);
        }

        function randomizeRate() {
            let change = (Math.random() - 0.5) * 8;
            let newRate = currentRate * (1 + change / 100);
            newRate = Math.max(1, Math.min(300, newRate));
            currentRate = parseFloat(newRate.toFixed(4));
            updateRateUI();
            addSystemMessage(`📊 Market moved! New rate: ${currentRate.toFixed(4)} KES/unit`);
            if (currentUser) updateWalletUI();
        }

        function resetRate() {
            currentRate = 42.85;
            updateRateUI();
            addSystemMessage(`🔄 Rate stabilized at ${currentRate.toFixed(4)} KES`);
            if (currentUser) updateWalletUI();
        }

        // Auth
        function showLoginModal() {
            showAuthModal('login');
        }

        function showSignupModal() {
            showAuthModal('signup');
        }

        function showAuthModal(mode) {
            const existing = document.getElementById('authModal');
            if (existing) existing.remove();

            const modal = document.createElement('div');
            modal.id = 'authModal';
            modal.className = 'modal';
            modal.innerHTML = `
                <div class="modal-content">
                    <h2 style="margin-bottom: 20px;">${mode === 'login' ? '🔐 Login' : '📝 Sign Up'}</h2>
                    <input type="text" id="modalUsername" placeholder="Username" autocomplete="off">
                    <input type="password" id="modalPassword" placeholder="Password">
                    <div style="display: flex; gap: 10px; margin-top: 20px;">
                        <button id="modalSubmit" style="background: #f97316; flex: 1; padding: 10px; border: none; border-radius: 10px; font-weight: bold;">${mode === 'login' ? 'Login' : 'Create'}</button>
                        <button id="modalClose" style="background: #334155; flex: 1; padding: 10px; border: none; border-radius: 10px;">Cancel</button>
                    </div>
                    <p style="font-size: 11px; color: #64748b; margin-top: 15px;">Demo: Getta/pass123 or TraderJoe/joe123</p>
                </div>
            `;
            document.body.appendChild(modal);

            document.getElementById('modalSubmit').onclick = () => {
                const username = document.getElementById('modalUsername').value.trim();
                const password = document.getElementById('modalPassword').value.trim();
                if (!username || !password) { alert("Fill all fields"); return; }

                if (mode === 'login') {
                    const user = users.find(u => u.username === username && u.password === password);
                    if (user) {
                        currentUser = { ...user };
                        renderAuthUI();
                        updateWalletUI();
                        modal.remove();
                        addSystemMessage(`🎉 @${currentUser.username} joined the arena!`);
                        enableChat(true);
                    } else {
                        alert("Invalid credentials");
                    }
                } else {
                    if (users.find(u => u.username === username)) {
                        alert("Username taken");
                        return;
                    }
                    const newUser = {
                        id: Date.now(),
                        username: username,
                        password: password,
                        walletKES: 500.00,
                        units: 0
                    };
                    users.push(newUser);
                    saveUsers();
                    currentUser = { ...newUser };
                    renderAuthUI();
                    updateWalletUI();
                    modal.remove();
                    addSystemMessage(`🌟 New trader @${username} joined! Welcome bonus 500 KES.`);
                    enableChat(true);
                }
            };

            document.getElementById('modalClose').onclick = () => modal.remove();
        }

        function logout() {
            currentUser = null;
            renderAuthUI();
            updateWalletUI();
            enableChat(false);
            addSystemMessage(`👋 User logged out. See you soon!`);
        }

        function renderAuthUI() {
            const container = document.getElementById('authButtons');
            if (!container) return;
            if (currentUser) {
                container.innerHTML = `
                    <div class="wallet-card" style="padding: 5px 15px;">
                        <span>👤 ${currentUser.username}</span>
                        <button id="logoutBtn" class="btn-logout">Logout</button>
                    </div>
                `;
                document.getElementById('logoutBtn')?.addEventListener('click', logout);
            } else {
                container.innerHTML = `
                    <button id="loginBtn" class="btn-login">Login</button>
                    <button id="signupBtn" class="btn-signup">SignUp</button>
                `;
                document.getElementById('loginBtn')?.addEventListener('click', showLoginModal);
                document.getElementById('signupBtn')?.addEventListener('click', showSignupModal);
            }
        }

        function enableChat(enabled) {
            const input = document.getElementById('chatInput');
            const sendBtn = document.getElementById('sendChatBtn');
            if (input && sendBtn) {
                input.disabled = !enabled;
                sendBtn.disabled = !enabled;
                if (enabled && currentUser) {
                    input.placeholder = `Chat as @${currentUser.username}`;
                } else {
                    input.placeholder = "Login to chat";
                }
            }
        }

        function sendChat() {
            if (!currentUser) { alert("Login to chat"); return; }
            const input = document.getElementById('chatInput');
            const msg = input.value.trim();
            if (msg === "") return;
            addUserMessage(currentUser.username, msg);
            input.value = "";
        }

        // Cookie
        function initCookie() {
            const banner = document.getElementById('cookieBanner');
            if (localStorage.getItem('cookiesAccepted')) {
                if (banner) banner.style.display = 'none';
            } else {
                document.getElementById('acceptCookies')?.addEventListener('click', () => {
                    localStorage.setItem('cookiesAccepted', 'true');
                    if (banner) banner.style.display = 'none';
                });
            }
        }

        // Initialize everything
        function init() {
            loadData();
            renderAuthUI();
            updateRateUI();
            updateWalletUI();
            highlightSelectedAmount();
            renderChat();
            enableChat(false);
            initCookie();

            // Event Listeners
            document.querySelectorAll('.amount-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    selectedAmount = parseInt(btn.getAttribute('data-amount'));
                    highlightSelectedAmount();
                    const customInput = document.getElementById('customAmount');
                    if (customInput) customInput.value = selectedAmount;
                });
            });

            document.getElementById('applyCustomBtn')?.addEventListener('click', () => {
                const val = parseFloat(document.getElementById('customAmount').value);
                if (!isNaN(val) && val > 0) {
                    selectedAmount = val;
                    highlightSelectedAmount();
                } else {
                    alert("Enter a valid positive amount");
                }
            });

            document.getElementById('buyBtn')?.addEventListener('click', buy);
            document.getElementById('sellBtn')?.addEventListener('click', sell);
            document.getElementById('withdrawBtn')?.addEventListener('click', withdraw);
            document.getElementById('randomizeBtn')?.addEventListener('click', randomizeRate);
            document.getElementById('resetRateBtn')?.addEventListener('click', resetRate);
            document.getElementById('sendChatBtn')?.addEventListener('click', sendChat);
            document.getElementById('chatInput')?.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') sendChat();
            });
            document.getElementById('howToTradeBtn')?.addEventListener('click', () => {
                alert("📖 HOW TO TRADE:\n\n1. Login/SignUp (Getta/pass123)\n2. Choose amount (100/200/500 KES)\n3. BUY = spend KES to get units\n4. SELL = sell units for KES\n5. Withdraw KES to see system messages\n6. Chat with other traders!\n7. Rate changes every 20 sec!");
            });

            // Auto rate change every 20 seconds
            setInterval(() => {
                randomizeRate();
            }, 20000);
        }

        // Start app
        init();
    </script>
</body>
</html>
