<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SIRZON - Official</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root { --green: #2e7d32; --light-green: #e8f5e9; --lime: #CDDC39; --bg: #f4f7f6; }
        body { font-family: 'Segoe UI', sans-serif; margin: 0; padding-bottom: 80px; background: var(--bg); font-size: 14px; }
        
        /* Header */
        .header { background: var(--green); color: white; padding: 10px 15px; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 1000; box-shadow: 0 2px 5px rgba(0,0,0,0.2); }
        .user-profile { cursor: pointer; display: flex; align-items: center; gap: 8px; }
        
        /* Menu */
        .side-menu { position: fixed; top: 0; left: -100%; width: 260px; height: 100%; background: white; z-index: 5001; transition: 0.3s; box-shadow: 2px 0 10px rgba(0,0,0,0.2); padding: 20px; box-sizing: border-box; }
        .side-menu.active { left: 0; }
        .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); z-index: 5000; display: none; }

        /* Auth Screens */
        .auth-screen { position: fixed; top:0; left:0; width: 100%; height: 100%; background: var(--green); z-index: 6000; display: flex; align-items: center; justify-content: center; padding: 20px; box-sizing: border-box; }
        .auth-box { background: white; padding: 25px; border-radius: 12px; width: 100%; max-width: 350px; box-shadow: 0 10px 25px rgba(0,0,0,0.3); }
        
        .container { padding: 15px; }
        .card { background: white; padding: 15px; border-radius: 8px; margin-bottom: 15px; box-shadow: 0 2px 4px rgba(0,0,0,0.08); position: relative; }
        h3 { margin-top: 0; color: var(--green); border-bottom: 2px solid var(--lime); display: inline-block; padding-bottom: 3px; }
        
        input, select, textarea { width: 100%; padding: 10px; margin: 8px 0; border: 1px solid #ccc; border-radius: 5px; box-sizing: border-box; font-size: 14px; }
        button { width: 100%; padding: 12px; background: var(--green); color: white; border: none; border-radius: 5px; font-weight: bold; cursor: pointer; margin-top: 5px; transition: 0.2s; }
        button:active { transform: scale(0.98); }

        /* Search Boxes */
        .search-bar { padding: 10px 10px 10px 35px; border: 2px solid var(--lime); background: #fff url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="%232e7d32" class="bi bi-search" viewBox="0 0 16 16"><path d="M11.742 10.344a6.5 6.5 0 1 0-1.397 1.398h-.001c.03.04.062.078.098.115l3.85 3.85a1 1 0 0 0 1.415-1.414l-3.85-3.85a1.007 1.007 0 0 0-.115-.1zM12 6.5a5.5 5.5 0 1 1-11 0 5.5 5.5 0 0 1 11 0z"/></svg>') no-repeat 10px center; }

        /* Navigation */
        .bottom-nav { position: fixed; bottom: 0; width: 100%; background: white; display: flex; justify-content: space-around; padding: 10px 0; border-top: 1px solid #ddd; box-shadow: 0 -2px 10px rgba(0,0,0,0.05); }
        .nav-btn { background: none; border: none; color: #666; font-size: 11px; display: flex; flex-direction: column; align-items: center; gap: 4px; flex: 1; }
        .nav-btn.active { color: var(--green); font-weight: bold; }
        .nav-btn i { font-size: 20px; }

        .tab-content { display: none; }
        .tab-content.active { display: block; }
        
        .badge { background: var(--light-green); color: var(--green); padding: 2px 6px; border-radius: 4px; font-size: 11px; font-family: monospace; }
    </style>
</head>
<body>

<div id="overlay" class="overlay" onclick="toggleMenu()"></div>
<div id="side-menu" class="side-menu">
    <h2 style="color:var(--green); margin-bottom: 5px;">SIRZON</h2>
    <p style="margin-top:0; color:#666;">Control Panel</p>
    <hr>
    <p><b>User:</b> <span id="menu-user">--</span></p>
    <p><b>Post:</b> <span id="menu-role">--</span></p>
    <hr>
    <button onclick="showChangePass()"><i class="fa fa-key"></i> Change Password</button>
    <button style="background:#d32f2f; margin-top:10px;" onclick="location.reload()"><i class="fa fa-sign-out-alt"></i> Logout</button>
</div>

<!-- SINGLE TIME REGISTRATION SCREEN -->
<div id="reg-screen" class="auth-screen" style="display:none;">
    <div class="auth-box">
        <h3>Admin Registration</h3>
        <p style="font-size: 12px; color: #666;">Set up your company for the first time.</p>
        <input type="text" id="reg-comp" placeholder="Company Name">
        <input type="text" id="reg-adm" placeholder="Admin Name">
        <input type="password" id="reg-pass" placeholder="Set Password">
        <button onclick="register()">Create Account</button>
    </div>
</div>

<!-- LOGIN SCREEN -->
<div id="login-screen" class="auth-screen" style="display:none;">
    <div class="auth-box">
        <h3>SIRZON Login</h3>
        <select id="l-role">
            <option value="Admin">Admin</option>
            <option value="Manager">Manager</option>
            <option value="Member">Member</option>
        </select>
        <input type="text" id="l-code" placeholder="Company Code">
        <input type="text" id="l-id" placeholder="User ID / Admin ID">
        <input type="password" id="l-pass" placeholder="Password">
        <button onclick="login()">Enter System</button>
    </div>
</div>

<!-- MAIN APP -->
<div id="main-app" style="display:none;">
    <div class="header">
        <div class="user-profile" onclick="toggleMenu()"><i class="fa fa-bars"></i> <span id="top-user-name"></span></div>
        <div style="font-weight:900; font-size:20px; letter-spacing: 1px;">SIRZON</div>
    </div>

    <div class="container">
        <!-- HOME (TRANSACTION) -->
        <div id="tab-home" class="tab-content active">
            <div class="card">
                <h3>Transaction</h3>
                <input type="text" class="search-bar" placeholder="Search Member Name/ID..." onkeyup="searchSelect('ent-mem', this.value)">
                <select id="ent-mem"></select>
                <input type="date" id="ent-date">
                <input type="number" id="ent-sav" placeholder="Savings In">
                <input type="number" id="ent-int" placeholder="Interest In">
                <input type="number" id="ent-loan" placeholder="Loan Amount">
                <input type="number" id="ent-oth" placeholder="Other">
                <textarea id="ent-desc" placeholder="Description / Note"></textarea>
                <button onclick="saveTrans()">Save Data</button>
            </div>
            <input type="text" class="search-bar" placeholder="Search History (Name/ID/Branch)..." onkeyup="filterDiv('trans-hist', this.value)">
            <div id="trans-hist"></div>
        </div>

        <!-- LOAN SUBMIT -->
        <div id="tab-loan" class="tab-content">
            <div class="card">
                <h3>Loan Processing</h3>
                <input type="text" class="search-bar" placeholder="Search Member..." onkeyup="searchSelect('loan-mem', this.value)">
                <select id="loan-mem"></select>
                <input type="date" id="loan-date">
                <input type="number" id="loan-amt" placeholder="Amount">
                <input type="number" id="loan-per" placeholder="Interest %">
                <input type="text" id="loan-ten" placeholder="Tenure (e.g. 12 Months)">
                <button onclick="saveLoan()">Submit Loan</button>
            </div>
        </div>

        <!-- BRANCHES -->
        <div id="tab-branch" class="tab-content">
            <div class="card">
                <h3>New Branch</h3>
                <input type="text" id="br-name" placeholder="Branch Name">
                <input type="text" id="br-mngr" placeholder="Manager Name">
                <input type="password" id="br-pass" placeholder="Password">
                <input type="text" id="br-addr" placeholder="Branch Address">
                <button onclick="saveBranch()">Create Branch</button>
            </div>
            <input type="text" class="search-bar" placeholder="Search Branch..." onkeyup="filterDiv('br-list', this.value)">
            <div id="br-list"></div>
        </div>

        <!-- TEAM -->
        <div id="tab-team" class="tab-content">
            <div class="card">
                <h3>New Member</h3>
                <input type="text" id="m-name" placeholder="Full Name">
                
                <div style="background: var(--light-green); padding: 10px; border-radius: 5px; margin: 5px 0;">
                    <small>Search Branch:</small>
                    <input type="text" class="search-bar" style="font-size: 12px;" placeholder="Filter Branches..." onkeyup="searchSelect('m-br-sel', this.value)">
                    <select id="m-br-sel"></select>
                </div>

                <input type="number" id="m-mob" placeholder="Mobile Number">
                <input type="text" id="m-addr" placeholder="Full Address">
                <input type="password" id="m-pass" placeholder="Set Member Password">
                <button onclick="saveMember()">Add to Team</button>
            </div>
            <input type="text" class="search-bar" placeholder="Search Team (ID/Name)..." onkeyup="filterDiv('mem-list', this.value)">
            <div id="mem-list"></div>
        </div>

        <!-- ACCOUNT -->
        <div id="tab-acc" class="tab-content">
            <div class="card" style="background:var(--green); color:white;">
                <h2 style="margin-top:0">Statement</h2>
                <div style="display: flex; flex-direction: column; gap: 10px;">
                    <div style="display:flex; justify-content:space-between;"><span>Total Savings:</span> <b id="acc-ts">0</b></div>
                    <div style="display:flex; justify-content:space-between;"><span>Rem. Savings:</span> <b id="acc-rs">0</b></div>
                    <div style="display:flex; justify-content:space-between;"><span>Rem. Interest:</span> <b id="acc-ri">0</b></div>
                    <hr style="width:100%; opacity: 0.3;">
                    <div style="display:flex; justify-content:space-between; font-size: 18px;"><span>Total Earnings:</span> <b id="acc-re">0</b></div>
                </div>
            </div>
        </div>
    </div>

    <div class="bottom-nav">
        <button class="nav-btn active" onclick="showTab('tab-home', this)"><i class="fa fa-home"></i>Home</button>
        <button class="nav-btn" onclick="showTab('tab-loan', this)"><i class="fa fa-file-invoice-dollar"></i>Loan</button>
        <button id="nav-br-btn" class="nav-btn" onclick="showTab('tab-branch', this)"><i class="fa fa-sitemap"></i>Branches</button>
        <button class="nav-btn" onclick="showTab('tab-team', this)"><i class="fa fa-user-plus"></i>Team</button>
        <button class="nav-btn" onclick="showTab('tab-acc', this)"><i class="fa fa-chart-line"></i>Account</button>
    </div>
</div>

<script>
    let db = {
        conf: JSON.parse(localStorage.getItem('sz_db_conf')) || null,
        brs: JSON.parse(localStorage.getItem('sz_db_brs')) || [],
        mems: JSON.parse(localStorage.getItem('sz_db_mems')) || [],
        data: JSON.parse(localStorage.getItem('sz_db_data')) || []
    };
    let user = null;

    window.onload = () => {
        // Critical: Logic to check if registered or not
        if(!db.conf) {
            document.getElementById('reg-screen').style.display='flex';
        } else {
            document.getElementById('login-screen').style.display='flex';
        }
    };

    function toggleMenu() { 
        let m = document.getElementById('side-menu');
        let o = document.getElementById('overlay');
        m.classList.toggle('active');
        o.style.display = m.classList.contains('active') ? 'block' : 'none';
    }

    function g10() { return Math.floor(1000000000 + Math.random() * 9000000000).toString(); }

    function register() {
        let cn = document.getElementById('reg-comp').value;
        let an = document.getElementById('reg-adm').value;
        let ap = document.getElementById('reg-pass').value;
        
        if(!cn || !an || !ap) return alert("Please fill all fields");

        db.conf = { comp: cn, adm: an, pass: ap, code: g10(), admId: "ADMIN-1" };
        localStorage.setItem('sz_db_conf', JSON.stringify(db.conf));
        alert("Registration Successful!\nCompany Code: " + db.conf.code + "\nYour Admin ID: " + db.conf.admId);
        location.reload();
    }

    function login() {
        let r = document.getElementById('l-role').value;
        let c = document.getElementById('l-code').value;
        let id = document.getElementById('l-id').value;
        let p = document.getElementById('l-pass').value;

        if(r==='Admin' && c===db.conf.code && id===db.conf.admId && p===db.conf.pass) user = { role:'Admin', name: db.conf.adm };
        else if(r==='Manager') {
            let b = db.brs.find(x => x.code===c && x.id===id && x.pass===p);
            if(b) user = { role:'Manager', name: b.mngr, branch: b.name };
        } else if(r==='Member') {
            let m = db.mems.find(x => x.id===id && x.pass===p);
            if(m) user = { role:'Member', name: m.name, id: m.id, branch: m.branch };
        }

        if(user) {
            document.getElementById('login-screen').style.display='none';
            document.getElementById('main-app').style.display='block';
            document.getElementById('top-user-name').innerText = user.name;
            document.getElementById('menu-user').innerText = user.name;
            document.getElementById('menu-role').innerText = user.role;
            if(user.role !== 'Admin') document.getElementById('nav-br-btn').style.display='none';
            render();
        } else alert("Access Denied: Check Code/ID/Password");
    }

    function saveBranch() {
        let n = document.getElementById('br-name').value;
        if(!n) return alert("Enter Branch Name");
        let b = { name: n, mngr: document.getElementById('br-mngr').value, pass: document.getElementById('br-pass').value, addr: document.getElementById('br-addr').value, id: "BR-" + Math.floor(100+Math.random()*900), code: db.conf.code };
        db.brs.push(b); localStorage.setItem('sz_db_brs', JSON.stringify(db.brs));
        alert("Branch Created. Manager ID: " + b.id); render();
    }

    function saveMember() {
        let n = document.getElementById('m-name').value;
        if(!n) return alert("Enter Member Name");
        let m = { name: n, branch: document.getElementById('m-br-sel').value, mob: document.getElementById('m-mob').value, addr: document.getElementById('m-addr').value, pass: document.getElementById('m-pass').value, id: "MEM-" + Math.floor(1000+Math.random()*9000) };
        db.mems.push(m); localStorage.setItem('sz_db_mems', JSON.stringify(db.mems));
        alert("Member Added. ID: " + m.id); render();
    }

    function saveTrans() {
        let d = { mId: document.getElementById('ent-mem').value, date: document.getElementById('ent-date').value, sav: parseFloat(document.getElementById('ent-sav').value)||0, int: parseFloat(document.getElementById('ent-int').value)||0, loan: parseFloat(document.getElementById('ent-loan').value)||0, oth: parseFloat(document.getElementById('ent-oth').value)||0, desc: document.getElementById('ent-desc').value, type:'trans' };
        if(!d.mId) return alert("Select Member");
        db.data.push(d); localStorage.setItem('sz_db_data', JSON.stringify(db.data));
        render();
    }

    function saveLoan() {
        let d = { mId: document.getElementById('loan-mem').value, date: document.getElementById('loan-date').value, loan: parseFloat(document.getElementById('loan-amt').value)||0, per: document.getElementById('loan-per').value, ten: document.getElementById('loan-ten').value, type:'loan' };
        if(!d.mId) return alert("Select Member");
        db.data.push(d); localStorage.setItem('sz_db_data', JSON.stringify(db.data));
        alert("Loan Record Saved"); render();
    }

    function render() {
        let mSel = document.getElementById('ent-mem'); mSel.innerHTML = '<option value="">-- Choose Member --</option>';
        let lSel = document.getElementById('loan-mem'); lSel.innerHTML = '<option value="">-- Choose Member --</option>';
        let bSel = document.getElementById('m-br-sel'); bSel.innerHTML = '<option value="">-- Choose Branch --</option>';
        
        db.mems.forEach(m => { 
            let opt = `<option value="${m.id}">${m.name} (${m.id})</option>`;
            mSel.innerHTML += opt; lSel.innerHTML += opt; 
        });
        db.brs.forEach(b => bSel.innerHTML += `<option value="${b.name}">${b.name}</option>`);

        let hD = document.getElementById('trans-hist'); hD.innerHTML = "";
        db.data.slice().reverse().forEach(e => {
            let m = db.mems.find(x => x.id == e.mId);
            if(user.role==='Member' && e.mId !== user.id) return;
            hD.innerHTML += `<div class="card"><b>${m?m.name:'--'}</b> <span class="badge">${m?m.branch:''}</span><br><small>ID: ${e.mId} | ${e.date}</small><br>S:${e.sav} | I:${e.int} | L:${e.loan}</div>`;
        });

        let bL = document.getElementById('br-list'); bL.innerHTML = "";
        db.brs.forEach(b => bL.innerHTML += `<div class="card"><b>${b.name}</b> <span class="badge">ID: ${b.id}</span><br>Manager: ${b.mngr}</div>`);

        let mL = document.getElementById('mem-list'); mL.innerHTML = "";
        db.mems.forEach(m => mL.innerHTML += `<div class="card"><b>${m.name}</b> <span class="badge">${m.branch}</span><br>ID: ${m.id} | Mob: ${m.mob}</div>`);

        let ts = db.data.reduce((a,b)=>a+(b.sav||0), 0);
        let ti = db.data.reduce((a,b)=>a+(b.int||0), 0);
        let tl = db.data.reduce((a,b)=>a+(b.loan||0), 0);
        document.getElementById('acc-ts').innerText = ts;
        document.getElementById('acc-rs').innerText = ts - tl;
        document.getElementById('acc-ri').innerText = ti;
        document.getElementById('acc-re').innerText = (ts + ti) - tl;
    }

    function showTab(id, btn) {
        document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
        document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
        document.getElementById(id).classList.add('active'); btn.classList.add('active');
    }

    function searchSelect(id, val) {
        let s = document.getElementById(id); let f = val.toLowerCase();
        for (let i = 0; i < s.options.length; i++) {
            if (s.options[i].text.toLowerCase().indexOf(f) > -1) { s.selectedIndex = i; break; }
        }
    }
    function filterDiv(id, val) {
        let f = val.toLowerCase();
        let items = document.getElementById(id).getElementsByClassName('card');
        for (let it of items) { it.style.display = it.innerText.toLowerCase().includes(f) ? "" : "none"; }
    }
    function showChangePass() {
        let np = prompt("Enter New Password:");
        if(np) {
            db.conf.pass = np; localStorage.setItem('sz_db_conf', JSON.stringify(db.conf));
            alert("Admin Password Updated.");
        }
    }
</script>
</body>
</html>
