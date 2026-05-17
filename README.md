<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>智能安全监控系统 | 数据中心全栈可观测性</title>
    <!-- Chart.js 核心库 -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <!-- 辅助库：日期处理 -->
    <script src="https://cdn.jsdelivr.net/npm/dayjs@1.11.10/dayjs.min.js"></script>
    <!-- Font Awesome 6 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
        }
        body {
            background: #0b0f1c;
            color: #eef2ff;
            overflow-x: auto;
        }
        /* 登录界面 */
        .login-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 20% 30%, #0a0e1a, #03050b);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            backdrop-filter: blur(4px);
        }
        .login-card {
            background: rgba(20, 28, 44, 0.9);
            backdrop-filter: blur(16px);
            border-radius: 2rem;
            padding: 2.5rem;
            width: 380px;
            border: 1px solid rgba(56, 128, 255, 0.4);
            box-shadow: 0 20px 35px rgba(0,0,0,0.5);
        }
        .login-card h2 { text-align: center; margin-bottom: 1.5rem; color: #fff; }
        .input-field { margin-bottom: 1.2rem; }
        .input-field input { width: 100%; padding: 12px 16px; background: #111827; border: 1px solid #2d3a5e; border-radius: 40px; color: white; }
        .login-btn { width: 100%; background: #2b6ef0; border: none; padding: 12px; border-radius: 40px; font-weight: bold; color: white; cursor: pointer; margin-top: 0.5rem; }
        .error-text { color: #ff8a7a; text-align: center; margin-top: 1rem; font-size: 0.8rem; }
        /* 主面板 */
        .dashboard { display: none; padding: 1.5rem; max-width: 1600px; margin: 0 auto; }
        .navbar { display: flex; justify-content: space-between; align-items: center; background: #0f1422cc; backdrop-filter: blur(8px); border-radius: 60px; padding: 0.75rem 2rem; margin-bottom: 2rem; border: 1px solid #2a3456; }
        .logo { font-size: 1.5rem; font-weight: 700; background: linear-gradient(135deg, #3b82f6, #a855f7); -webkit-background-clip: text; background-clip: text; color: transparent; }
        .logout { background: #2d3748; border: none; padding: 6px 20px; border-radius: 30px; color: #f0f0f0; cursor: pointer; }
        .stats-row { display: flex; gap: 1.2rem; flex-wrap: wrap; margin-bottom: 2rem; }
        .stat-card { background: #101624cc; backdrop-filter: blur(4px); border-radius: 1.5rem; padding: 1rem 1.5rem; flex: 1; min-width: 150px; border-left: 4px solid #3b82f6; }
        .grid-2col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1.5rem; margin-bottom: 2rem; }
        .card { background: #0f1422cc; backdrop-filter: blur(4px); border-radius: 1.5rem; padding: 1.2rem; border: 1px solid #293158; }
        .card-title { font-size: 1.2rem; font-weight: 600; margin-bottom: 1rem; display: flex; align-items: center; gap: 0.5rem; border-left: 3px solid #3b82f6; padding-left: 12px; }
        .disk-table { overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; font-size: 0.8rem; }
        th, td { text-align: left; padding: 10px 8px; border-bottom: 1px solid #2a3450; }
        .warning-level { padding: 2px 8px; border-radius: 20px; font-weight: bold; font-size: 0.7rem; display: inline-block; }
        .severe { background: #dc2626; color: white; }
        .general { background: #f59e0b; color: black; }
        .healthy { background: #10b981; }
        .btn-sm { background: #1f2a48; border: none; color: white; padding: 4px 12px; border-radius: 20px; cursor: pointer; font-size: 0.7rem; margin-left: 8px; }
        .flex-between { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; }
        .time-buttons { display: flex; gap: 8px; margin-bottom: 1rem; flex-wrap: wrap; }
        .time-btn { background: #1e2a3a; border: none; padding: 4px 12px; border-radius: 40px; color: #ccc; cursor: pointer; }
        .time-btn.active { background: #3b82f6; color: white; }
        canvas { max-height: 280px; width: 100%; }
        .alert-scroll { max-height: 280px; overflow-y: auto; }
        .alert-item { background: #1e1a2f; margin-bottom: 0.6rem; padding: 10px; border-radius: 16px; border-left: 5px solid #f97316; font-size: 0.8rem; }
        .badge-os { background: #2563eb; border-radius: 20px; padding: 2px 8px; font-size: 0.7rem; }
        @media (max-width: 800px) { .grid-2col { grid-template-columns: 1fr; } }
    </style>
</head>
<body>
<div id="loginWrapper" class="login-overlay">
    <div class="login-card">
        <h2><i class="fas fa-shield-hog"></i> 智能安全监控系统</h2>
        <div class="input-field"><input type="text" id="loginUser" placeholder="用户名" value="admin"></div>
        <div class="input-field"><input type="password" id="loginPass" placeholder="密码" value="secure123"></div>
        <button class="login-btn" id="loginBtn"><i class="fas fa-key"></i> 安全登录</button>
        <div id="loginMsg" class="error-text"></div>
        <div style="text-align:center; margin-top:1rem; font-size:0.7rem;">演示账户: admin / secure123</div>
    </div>
</div>
<div id="mainDashboard" class="dashboard">
    <div class="navbar">
        <div class="logo"><i class="fas fa-chart-line"></i> 智能安全监控系统 | 数据中心全栈可观测性</div>
        <button class="logout" id="logoutBtn"><i class="fas fa-sign-out-alt"></i> 注销</button>
    </div>
    <!-- 全局操作栏 -->
    <div class="flex-between" style="margin-bottom: 20px;">
        <div><i class="fas fa-calendar-alt"></i> 预测引擎每日动态更新 | 当前模拟日期: <span id="simulatedDate">2025-04-01</span></div>
        <button id="dailyUpdateBtn" class="btn-sm" style="background:#2563eb;"><i class="fas fa-sync-alt"></i> 模拟每日数据更新 (健康预测+资源预测)</button>
    </div>
    <!-- 资源概览卡片 -->
    <div class="stats-row">
        <div class="stat-card"><i class="fas fa-microchip"></i> CPU 平均使用率 <br> <span id="cpuAvg">-</span>%</div>
        <div class="stat-card"><i class="fas fa-memory"></i> 内存占用 <br> <span id="memAvg">-</span>%</div>
        <div class="stat-card"><i class="fas fa-database"></i> 存储总使用率 <br> <span id="storageAvg">-</span>%</div>
        <div class="stat-card"><i class="fas fa-network-wired"></i> 网络吞吐量 <br> <span id="netAvg">-</span> Mbps</div>
    </div>
    <!-- 分类统计 & 磁盘健康表格 -->
    <div class="grid-2col">
        <div class="card">
            <div class="card-title"><i class="fas fa-chart-pie"></i> 按介质类型/OS平台 健康分类统计</div>
            <canvas id="classifyChart" style="height:220px; width:100%"></canvas>
            <div class="flex-between" style="margin-top: 10px;"><span><i class="fab fa-windows"></i> Windows健康均分: <span id="winHealthAvg">--</span>%</span><span><i class="fab fa-linux"></i> Linux健康均分: <span id="linuxHealthAvg">--</span>%</span></div>
        </div>
        <div class="card">
            <div class="card-title"><i class="fas fa-exclamation-triangle"></i> 实时预警列表 (严重/一般)</div>
            <div id="alertListContainer" class="alert-scroll">加载预警中...</div>
        </div>
    </div>
    <!-- 磁盘详细表格 (定位信息) -->
    <div class="card" style="margin-bottom: 1.5rem;">
        <div class="card-title"><i class="fas fa-hdd"></i> 物理磁盘健康清单 & 故障预测定位</div>
        <div class="disk-table">
            <table id="diskTable">
                <thead><tr><th>品牌</th><th>类型</th><th>型号</th><th>序列号</th><th>主机名</th><th>健康度(%)</th><th>预警等级</th><th>症状描述</th></tr></thead>
                <tbody id="diskTableBody"></tbody>
            </table>
        </div>
    </div>
    <!-- 资源历史+预测图表 (支持时间跨度) -->
    <div class="card">
        <div class="card-title"><i class="fas fa-chart-line"></i> 资源性能预测报告 (CPU/内存/存储/网络) 
            <div class="time-buttons" id="timeRangeButtons">
                <button data-days="1" class="time-btn">未来1天</button><button data-days="7" class="time-btn">7天</button><button data-days="14" class="time-btn">14天</button><button data-days="30" class="time-btn active">30天</button><button data-days="90" class="time-btn">90天</button>
            </div>
        </div>
        <canvas id="resourceForecastChart" style="height:300px"></canvas>
        <div class="flex-between" style="margin-top: 10px;"><span>✅ 基于时序线性回归，每日更新预测曲线</span><span><i class="fas fa-chart-simple"></i> 显示历史+未来预测</span></div>
    </div>
</div>
<script>
    // ---------- 模拟数据中心核心数据 ----------
    let currentSimDate = dayjs("2025-04-01");
    // 磁盘数据集 (包含品牌,类型,型号,序列号,主机名,健康度初始,平台)
    let disks = [
        { brand:"Seagate", type:"机械硬盘", model:"ST2000NM000A", serial:"SG12345A", host:"DC-PROD-01", os:"Linux", health:82.5, historyHealth:[] },
        { brand:"Western Digital", type:"机械硬盘", model:"WD141KRYZ", serial:"WD9876BC", host:"DC-PROD-02", os:"Windows", health:91.0, historyHealth:[] },
        { brand:"Samsung", type:"闪存盘(SSD)", model:"PM9A3", serial:"MZQL29654", host:"DC-CACHE-01", os:"Linux", health:64.3, historyHealth:[] },
        { brand:"Intel", type:"闪存盘(SSD)", model:"D5-P5316", serial:"INT7654DF", host:"DC-DB-01", os:"Windows", health:73.2, historyHealth:[] },
        { brand:"Toshiba", type:"机械硬盘", model:"MG08ACA16TE", serial:"TOS2345KJ", host:"DC-BACKUP-01", os:"Linux", health:68.9, historyHealth:[] },
        { brand:"Micron", type:"闪存盘(SSD)", model:"7450 PRO", serial:"MIC9982X", host:"DC-VDI-01", os:"Windows", health:88.7, historyHealth:[] },
        { brand:"Kioxia", type:"闪存盘(SSD)", model:"CD8-R", serial:"KIO987T", host:"DC-AI-01", os:"Linux", health:55.2, historyHealth:[] }
    ];
    // 资源历史序列 (CPU,内存,存储,网络) 最近30天数据, 每天生成
    let resourceHistory = { cpu: [], mem: [], storage: [], network: [] };
    // 初始化历史数据 (过去30天)
    function initResourceHistory() {
        for(let i=0;i<30;i++) {
            let baseCpu = 35 + Math.sin(i*0.3)*12 + Math.random()*8;
            let baseMem = 48 + Math.cos(i*0.2)*10 + Math.random()*7;
            let baseStorage = 55 + Math.sin(i*0.25)*6 + Math.random()*5;
            let baseNet = 120 + Math.sin(i*0.4)*30 + Math.random()*25;
            resourceHistory.cpu.push(parseFloat(Math.min(98,Math.max(5,baseCpu)).toFixed(1)));
            resourceHistory.mem.push(parseFloat(Math.min(95,Math.max(15,baseMem)).toFixed(1)));
            resourceHistory.storage.push(parseFloat(Math.min(85,Math.max(30,baseStorage)).toFixed(1)));
            resourceHistory.network.push(parseFloat(Math.min(550,Math.max(60,baseNet)).toFixed(1)));
        }
    }
    // 为每个磁盘生成历史健康序列(30天)基于当前健康，模拟衰减趋势
    function initDiskHistory() {
        disks.forEach(disk => {
            let hist = [];
            let cur = disk.health;
            // 逆推30天 模拟缓慢衰减
            for(let i=29;i>=0;i--) {
                let daysBefore = 29-i;
                let degrade = daysBefore * (Math.random()*0.12 + 0.05);
                let val = Math.min(100, Math.max(20, cur + degrade - (Math.random()*2)));
                hist.push(parseFloat(val.toFixed(1)));
            }
            disk.historyHealth = hist;
        });
    }
    // 预测未来N天健康值(线性回归) 返回数组长度N
    function predictFutureHealth(historyArray, days) {
        let len = historyArray.length;
        let recent = historyArray.slice(-14); // 取最近14天
        let n = recent.length;
        let sumX=0,sumY=0,sumXY=0,sumX2=0;
        for(let i=0;i<n;i++){ sumX+=i; sumY+=recent[i]; sumXY+=i*recent[i]; sumX2+=i*i; }
        let slope = (n*sumXY-sumX*sumY)/(n*sumX2-sumX*sumX) || 0;
        let intercept = (sumY-slope*sumX)/n;
        let pred = [];
        for(let step=1;step<=days;step++){
            let val = intercept + slope*(n-1+step);
            val = Math.min(100,Math.max(0,val));
            pred.push(parseFloat(val.toFixed(1)));
        }
        return pred;
    }
    // 资源预测(基于历史30天) 未来days天
    function predictResource(resourceKey, days) {
        let hist = resourceHistory[resourceKey];
        let len=hist.length;
        let recent=hist.slice(-20);
        let n=recent.length;
        let sumX=0,sumY=0,sumXY=0,sumX2=0;
        for(let i=0;i<n;i++){ sumX+=i; sumY+=recent[i]; sumXY+=i*recent[i]; sumX2+=i*i; }
        let slope=(n*sumXY-sumX*sumY)/(n*sumX2-sumX*sumX)||0;
        let intercept=(sumY-slope*sumX)/n;
        let pred=[];
        for(let step=1;step<=days;step++){
            let val=intercept+slope*(n-1+step);
            val=Math.min(98,Math.max(0,val));
            pred.push(parseFloat(val.toFixed(1)));
        }
        return pred;
    }
    // 更新每日数据（模拟新的一天，健康衰退+资源变化）
    function dailyUpdate() {
        currentSimDate = currentSimDate.add(1,'day');
        document.getElementById('simulatedDate').innerText = currentSimDate.format('YYYY-MM-DD');
        // 磁盘健康更新：衰减0.2~1.3%，闪存额外加快
        disks.forEach(disk => {
            let degrade = (Math.random() * 0.6 + 0.2) * (disk.type.includes("闪存") ? 1.4 : 1.0);
            let newHealth = Math.max(5, disk.health - degrade);
            disk.health = parseFloat(newHealth.toFixed(1));
            // 更新历史数组（移除最旧）
            disk.historyHealth.push(disk.health);
            if(disk.historyHealth.length > 30) disk.historyHealth.shift();
        });
        // 资源数据模拟：增加轻微趋势漂移
        let newCpu = resourceHistory.cpu[resourceHistory.cpu.length-1] + (Math.random()-0.5)*3;
        newCpu = Math.min(98, Math.max(5, newCpu));
        let newMem = resourceHistory.mem[resourceHistory.mem.length-1] + (Math.random()-0.5)*2.5;
        newMem = Math.min(95, Math.max(10, newMem));
        let newStorage = resourceHistory.storage[resourceHistory.storage.length-1] + (Math.random()-0.4)*1.8;
        newStorage = Math.min(90, Math.max(25, newStorage));
        let newNet = resourceHistory.network[resourceHistory.network.length-1] + (Math.random()-0.5)*15;
        newNet = Math.min(650, Math.max(40, newNet));
        resourceHistory.cpu.push(parseFloat(newCpu.toFixed(1)));
        resourceHistory.mem.push(parseFloat(newMem.toFixed(1)));
        resourceHistory.storage.push(parseFloat(newStorage.toFixed(1)));
        resourceHistory.network.push(parseFloat(newNet.toFixed(1)));
        if(resourceHistory.cpu.length>30) resourceHistory.cpu.shift();
        if(resourceHistory.mem.length>30) resourceHistory.mem.shift();
        if(resourceHistory.storage.length>30) resourceHistory.storage.shift();
        if(resourceHistory.network.length>30) resourceHistory.network.shift();
        // 刷新整体UI
        refreshDashboard();
    }
    // 生成预警规则：提前6周(42天)一般预警，提前2周(14天)严重预警 根据未来预测的健康度趋势
    function generateAlerts() {
        let alerts = [];
        disks.forEach(disk => {
            let future42 = predictFutureHealth(disk.historyHealth, 42);
            let future14 = predictFutureHealth(disk.historyHealth, 14);
            let minHealth42 = Math.min(...future42);
            let minHealth14 = Math.min(...future14);
            let todayHealth = disk.health;
            let symptoms = [];
            if(minHealth14 < 60) {
                let severity = "严重预警";
                if(minHealth14 < 45) symptoms.push("坏块/重映射计数激增，读写延迟异常"); else symptoms.push("IO错误率升高，校验错误增加");
                alerts.push({disk, level:"严重", desc:`${severity}: 预计2周内健康度降至${minHealth14}%，${symptoms.join(";")}`, week:"2周"});
            } else if(minHealth42 < 65) {
                symptoms.push("介质磨损加速，备用空间消耗，存在潜在故障风险");
                alerts.push({disk, level:"一般", desc:`一般预警(提前6周): 预计6周内健康度${minHealth42}%，${symptoms.join()}`, week:"6周"});
            }
            // 额外基于当前健康状态严重
            if(todayHealth < 55) alerts.push({disk, level:"严重", desc:`当前健康度过低(${todayHealth}%)，立即替换，故障征兆: 频繁掉盘或SMART错误`, week:"立即"});
        });
        return alerts;
    }
    // 刷新表格、预警列表、分类统计、资源卡片、图表
    function refreshDashboard() {
        // 磁盘表格
        let tbody = document.getElementById('diskTableBody');
        tbody.innerHTML = "";
        disks.forEach(d => {
            let warnLevel = "";
            let symptomTxt = "-";
            let future14 = Math.min(...predictFutureHealth(d.historyHealth,14));
            let future42 = Math.min(...predictFutureHealth(d.historyHealth,42));
            if(d.health<55 || future14<60) { warnLevel = "<span class='warning-level severe'>严重</span>"; symptomTxt = future14<60?"2周内高故障概率，建议立即更换":"坏道/磨损严重";}
            else if(d.health<75 || future42<65) { warnLevel = "<span class='warning-level general'>一般预警</span>"; symptomTxt = future42<65?"6周内健康恶化风险":"IO性能下降";}
            else warnLevel = "<span class='warning-level healthy'>健康</span>";
            let row = `<tr><td>${d.brand}</td><td>${d.type}</td><td>${d.model}</td><td>${d.serial}</td><td>${d.host}</td><td>${d.health}</td><td>${warnLevel}</td><td>${symptomTxt}</td></tr>`;
            tbody.insertAdjacentHTML('beforeend', row);
        });
        // 预警列表
        let alerts = generateAlerts();
        let alertContainer = document.getElementById('alertListContainer');
        if(alerts.length===0) alertContainer.innerHTML = '<div class="alert-item">✅ 无故障预警，所有磁盘健康趋势平稳</div>';
        else {
            alertContainer.innerHTML = alerts.map(a => `<div class="alert-item"><i class="fas fa-bell"></i> <strong>${a.level==='严重'?'🔴 严重预警':'🟠 一般预警'}</strong> 磁盘 ${a.disk.brand} ${a.disk.model} (SN:${a.disk.serial}) 主机:${a.disk.host}<br> ${a.desc}</div>`).join('');
        }
        // 分类统计（按介质类型和操作系统平台）
        let hddHealth = disks.filter(d=>d.type==="机械硬盘").map(d=>d.health);
        let ssdHealth = disks.filter(d=>d.type.includes("闪存")).map(d=>d.health);
        let winHealth = disks.filter(d=>d.os==="Windows").map(d=>d.health);
        let linuxHealth = disks.filter(d=>d.os==="Linux").map(d=>d.health);
        let avgWin = winHealth.length? (winHealth.reduce((a,b)=>a+b,0)/winHealth.length).toFixed(1):0;
        let avgLinux = linuxHealth.length? (linuxHealth.reduce((a,b)=>a+b,0)/linuxHealth.length).toFixed(1):0;
        document.getElementById('winHealthAvg').innerText = avgWin;
        document.getElementById('linuxHealthAvg').innerText = avgLinux;
        // 更新饼图/柱状图 (简单柱状组)
        if(window.classChart) window.classChart.destroy();
        let ctx = document.getElementById('classifyChart').getContext('2d');
        window.classChart = new Chart(ctx, {
            type: 'bar',
            data: { labels: ['机械硬盘平均健康', '闪存盘平均健康', 'Windows平台', 'Linux平台'], datasets: [{ label: '健康度 (%)', data: [ (hddHealth.reduce((a,b)=>a+b,0)/hddHealth.length).toFixed(1), (ssdHealth.reduce((a,b)=>a+b,0)/ssdHealth.length).toFixed(1), avgWin, avgLinux ], backgroundColor: ['#3b82f6','#8b5cf6','#10b981','#f59e0b'] }] },
            options: { responsive: true, maintainAspectRatio: true, plugins: { legend: { position: 'top', labels: { color: '#ccc' } } } }
        });
        // 资源平均值卡片
        let lastCpu = resourceHistory.cpu.slice(-7).reduce((a,b)=>a+b,0)/7;
        let lastMem = resourceHistory.mem.slice(-7).reduce((a,b)=>a+b,0)/7;
        let lastStorage = resourceHistory.storage.slice(-7).reduce((a,b)=>a+b,0)/7;
        let lastNet = resourceHistory.network.slice(-7).reduce((a,b)=>a+b,0)/7;
        document.getElementById('cpuAvg').innerText = lastCpu.toFixed(1);
        document.getElementById('memAvg').innerText = lastMem.toFixed(1);
        document.getElementById('storageAvg').innerText = lastStorage.toFixed(1);
        document.getElementById('netAvg').innerText = lastNet.toFixed(1);
        // 重绘资源预测图（当前选中的时间跨度）
        drawResourceChart();
    }
    let currentForecastDays = 30;
    let resourceChart = null;
    function drawResourceChart() {
        let days = currentForecastDays;
        // 构建历史+预测标签: 历史30天 + 未来days天
        let histLabels = resourceHistory.cpu.map((_,idx)=>`D-${29-idx}`).reverse();
        let futureLabels = [];
        for(let i=1;i<=days;i++) futureLabels.push(`+${i}d`);
        let allLabels = [...histLabels, ...futureLabels];
        let cpuHist = [...resourceHistory.cpu];
        let memHist = [...resourceHistory.mem];
        let storHist = [...resourceHistory.storage];
        let netHist = [...resourceHistory.network];
        let cpuPred = predictResource('cpu', days);
        let memPred = predictResource('mem', days);
        let storPred = predictResource('storage', days);
        let netPred = predictResource('network', days);
        let cpuFull = [...cpuHist, ...cpuPred];
        let memFull = [...memHist, ...memPred];
        let storFull = [...storHist, ...storPred];
        let netFull = [...netHist, ...netPred];
        if(resourceChart) resourceChart.destroy();
        let ctxRes = document.getElementById('resourceForecastChart').getContext('2d');
        resourceChart = new Chart(ctxRes, {
            type: 'line',
            data: { labels: allLabels, datasets: [
                { label: 'CPU 使用率 (%)', data: cpuFull, borderColor: '#ef4444', tension: 0.2, fill: false, pointRadius: 1, borderWidth: 2 },
                { label: '内存占用 (%)', data: memFull, borderColor: '#f97316', tension: 0.2, fill: false, pointRadius: 1 },
                { label: '存储空间 (%)', data: storFull, borderColor: '#eab308', tension: 0.2, fill: false, pointRadius: 1 },
                { label: '网络吞吐 (Mbps)', data: netFull, borderColor: '#22c55e', tension: 0.2, fill: false, pointRadius: 1, yAxisID: 'y1' }
            ] },
            options: { responsive: true, interaction: { mode: 'index' }, scales: { y: { title: { display: true, text: '资源占用率 (%)', color: '#ccc' }, min: 0, max: 100 }, y1: { position: 'right', title: { text: '网络吞吐 (Mbps)', color: '#ccc' }, min: 0, max: 800, grid: { drawOnChartArea: false } } }, plugins: { tooltip: { mode: 'index' }, legend: { labels: { color: '#ddd' } } } }
        });
    }
    // 时间切换
    function bindTimeButtons() {
        document.querySelectorAll('#timeRangeButtons .time-btn').forEach(btn => {
            btn.addEventListener('click', (e) => {
                document.querySelectorAll('#timeRangeButtons .time-btn').forEach(b=>b.classList.remove('active'));
                btn.classList.add('active');
                let days = parseInt(btn.getAttribute('data-days'));
                currentForecastDays = days;
                drawResourceChart();
            });
        });
    }
    // 登录逻辑
    function initLogin() {
        document.getElementById('loginBtn').onclick = () => {
            let u = document.getElementById('loginUser').value;
            let p = document.getElementById('loginPass').value;
            if(u === 'admin' && p === 'secure123') {
                document.getElementById('loginWrapper').style.display = 'none';
                document.getElementById('mainDashboard').style.display = 'block';
                // 初始化模拟数据
                initResourceHistory();
                initDiskHistory();
                refreshDashboard();
                bindTimeButtons();
                document.getElementById('dailyUpdateBtn').onclick = () => dailyUpdate();
                document.getElementById('logoutBtn').onclick = () => {
                    document.getElementById('loginWrapper').style.display = 'flex';
                    document.getElementById('mainDashboard').style.display = 'none';
                };
            } else {
                document.getElementById('loginMsg').innerText = "用户名或密码错误 (admin/secure123)";
            }
        };
    }
    initLogin();
</script>
</body>
</html>
