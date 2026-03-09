<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>

<style>
    :root {
        --primary-gradient: linear-gradient(135deg, #6e8efb, #a777e3);
        --accent-color: #ff4757;
        --bg-color: #f8f9fa;
        --card-bg: #ffffff;
        --text-main: #2d3436;
        --text-sub: #636e72;
        --radius: 20px;
        --shadow: 0 10px 30px rgba(0,0,0,0.08);
    }

    .blogger-digital-card {
        font-family: 'Noto Sans TC', sans-serif;
        max-width: 480px;
        margin: 0 auto;
        padding: 15px;
        background-color: var(--bg-color);
        color: var(--text-main);
    }

    /* 個人資料區 */
    .profile-card {
        background: var(--card-bg);
        border-radius: var(--radius);
        padding: 30px 20px;
        text-align: center;
        box-shadow: var(--shadow);
        margin-bottom: 20px;
        position: relative;
    }
    .profile-card::after {
        content: ''; position: absolute; top: 0; left: 0; right: 0; height: 8px;
        background: var(--primary-gradient); border-radius: var(--radius) var(--radius) 0 0;
    }

    /* 防止 Blogger 圖片跑位 */
    .blogger-digital-card img { max-width: 100%; display: block; }
    .profile-card > img, .profile-card > a > img { display: none !important; }
    .avatar-wrapper img { display: block !important; width: 100% !important; height: 100% !important; object-fit: cover !important; margin: 0 !important; }

    .avatar-wrapper { width: 120px; height: 120px; margin: 0 auto 15px; padding: 5px; background: var(--primary-gradient); border-radius: 50%; }
    .avatar-wrapper img { width: 100%; height: 100%; border-radius: 50%; object-fit: cover; background: #fff; }
    .profile-card h1 { margin: 10px 0 5px; font-size: 26px; }
    .tagline { color: var(--text-sub); font-size: 14px; margin-bottom: 15px; }
    .badges { display: flex; justify-content: center; gap: 8px; flex-wrap: wrap; }
    .badge { background: #f1f2f6; color: var(--text-sub); padding: 5px 12px; border-radius: 30px; font-size: 12px; }

    /* 客戶案例 */
    .section-head { font-size: 18px; font-weight: 700; margin: 25px 0 10px; display: flex; align-items: center; justify-content: space-between; }
    .scroll-hint { font-size: 12px; color: #a4b0be; font-weight: normal; }
    .carousel-container { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; gap: 15px; padding-bottom: 15px; -webkit-overflow-scrolling: touch; }
    .carousel-container::-webkit-scrollbar { display: none; }
    .carousel-item { flex: 0 0 88%; scroll-snap-align: center; background: #fff; border-radius: var(--radius); padding: 10px; box-shadow: var(--shadow); }

    /* 方案卡片 */
    .plan-card { background: #fff; border-radius: var(--radius); padding: 25px; box-shadow: var(--shadow); margin-bottom: 25px; }
    .plan-title { font-size: 22px; font-weight: 700; color: #6e8efb; border-bottom: 1px solid #eee; padding-bottom: 15px; margin-bottom: 20px; text-align: left; }
    .value-item { display: flex; margin-bottom: 20px; text-align: left; }
    .v-icon { width: 28px; height: 28px; background: var(--primary-gradient); color: #fff; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 13px; margin-right: 15px; flex-shrink: 0; margin-top: 3px; }
    .v-text b { display: block; font-size: 16px; margin-bottom: 4px; }
    .v-text p { margin: 0; font-size: 13px; color: var(--text-sub); line-height: 1.6; }

    /* 表單區塊 */
    .kc-scope { max-width: 480px; margin: 20px auto; padding: 25px; background: #ffffff; border-radius: 24px; box-shadow: 0 12px 40px rgba(0, 0, 0, 0.08); box-sizing: border-box; }
    .kc-header { margin-bottom: 25px; border-left: 6px solid #002D5E; padding-left: 15px; text-align: left; }
    .kc-group { margin-bottom: 24px; text-align: left; }
    .kc-label { display: block; font-size: 15px; font-weight: 700; margin-bottom: 8px; color: #1a1a1a; }
    .kc-input, .kc-textarea { width: 100% !important; padding: 12px 15px !important; border: 1.5px solid #eee !important; border-radius: 12px !important; background: #f8f9fa !important; font-size: 16px !important; box-sizing: border-box !important; }
    
    /* 核心變更：調整為雙欄網格 */
    .kc-options {
        display: grid !important;
        grid-template-columns: 1fr 1fr !important; /* 一列兩排 */
        gap: 10px !important;
        width: 100% !important;
    }

    .kc-option { 
        display: flex !important; 
        align-items: center !important; 
        border: 1.5px solid #eee !important; 
        border-radius: 12px !important; 
        padding: 10px !important; /* 略微縮減內距以符合空間 */
        margin-bottom: 0 !important; /* 由 gap 控制 */
        background: #fff !important; 
        cursor: pointer !important; 
        transition: 0.2s; 
        font-size: 14px !important; /* 略微縮小字體以防止折行 */
        min-height: 50px !important;
    }

    .kc-option input { -webkit-appearance: auto !important; appearance: auto !important; width: 18px !important; height: 18px !important; margin: 0 8px 0 0 !important; accent-color: #002D5E !important; flex-shrink: 0 !important; }

    /* 「其他」選項在雙欄模式下橫跨兩欄，確保輸入框有足夠空間 */
    .kc-option:has(.inner-other-input) {
        grid-column: span 2 !important;
    }

    .inner-other-input {
        flex: 1;
        border: none !important;
        border-bottom: 1.5px solid #ccc !important;
        background: transparent !important;
        margin-left: 5px !important;
        padding: 2px 5px !important;
        font-size: 14px !important;
        color: #333 !important;
        min-width: 0; /* 防止溢出 */
    }
    .inner-other-input:focus { outline: none; border-bottom-color: #6e8efb !important; }

    .kc-submit-btn { width: 100%; padding: 18px; background: #002D5E; color: #fff; border: none; border-radius: 50px; font-size: 17px; font-weight: 700; cursor: pointer; box-shadow: 0 8px 20px rgba(0, 45, 94, 0.2); }

    .action-bar { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%); width: 90%; max-width: 480px; display: flex; gap: 10px; z-index: 999; }
    .btn { flex: 1; padding: 18px; border-radius: 50px; text-align: center; text-decoration: none; font-weight: 700; box-shadow: 0 10px 25px rgba(0,0,0,0.2); display: flex; align-items: center; justify-content: center; gap: 8px; color: #fff !important; }
    .btn-line { background: #06c755; }
    .btn-mail { background: #002D5E; }

    .qr-modal { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); display: none; align-items: center; justify-content: center; z-index: 1000; }
    .qr-content { background: #fff; padding: 30px; border-radius: 20px; text-align: center; }
</style>

<div class="blogger-digital-card">
    <div class="profile-card" id="openQR">
        <div class="avatar-wrapper"><img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgUcERRECgq4cGXWlNJ6jiS_b8MuO5XUD7ucdAbBeCPWDoCefT-edX8ipwiJykOmBuc1GSR8Sc78si9FLizTmKOM1B9LKkVYer0-Lux9CE_xjbck9hDATTnuF6IvJrj4gKUAL1ghqJIVfjWrSLEEFkGCc-YC2oMvJOXhyBSE3r0p4UnByGeTKjlAzTire0/s5545/IMG_6782.jpg" alt="Kevin"></div>
        <h1>K粉小編｜在線剪輯中</h1>
        <div class="tagline">優客多媒體行銷・短影音精準流量導購</div>
        <div class="badges"><span class="badge">老闆專心在本業</span><span class="badge">不用學剪片</span><span class="badge">內容精準變現</span></div>
    </div>

    <div class="section-head"><span>🎬 最新客戶案例</span><span class="scroll-hint">左右滑動查看 ➔</span></div>
    <div class="carousel-container">
        <div class="carousel-item"><blockquote class="instagram-media" data-instgrm-permalink="https://www.instagram.com/reel/DVThTv4Ebwv/" data-instgrm-version="14" style="margin:0; width:100%;"></blockquote></div>
        <div class="carousel-item"><blockquote class="instagram-media" data-instgrm-permalink="https://www.instagram.com/reel/DTAx6VriWaH/" data-instgrm-version="14" style="margin:0; width:100%;"></blockquote></div>
        <div class="carousel-item"><blockquote class="instagram-media" data-instgrm-permalink="https://www.instagram.com/reel/DU281m6GKYx/" data-instgrm-version="14" style="margin:0; width:100%;"></blockquote></div>
    </div>

    <div class="section-head">🚀 短影音陪跑方案</div>
    <div class="plan-card">
        <div class="plan-title">高效變現組合 (8片/月)</div>
        <div class="value-item"><div class="v-icon">A</div><div class="v-text"><b>人設定位 | 市場大數據收集</b><p>拒絕盲目拍攝。我們透過大數據找出你的市場缺口，建立具備「高辨識度」與「專家感」的核心人設。</p></div></div>
        <div class="value-item"><div class="v-icon">B</div><div class="v-text"><b>影片主題 | 爆款結構拆解</b><p>運用「黃金3秒鉤子」與「高留存敘事」，確保每支影片都能有效觸及精準潛在客戶。</p></div></div>
        <div class="value-item"><div class="v-icon">C</div><div class="v-text"><b>拍攝主題 | 現場引導講片</b><p>解決面對鏡頭的尷尬。現場專業指導肢體、語氣與神情，讓你的品牌說服力提升 200%。</p></div></div>
        <div class="value-item"><div class="v-icon">D</div><div class="v-text"><b>後製剪片 | 穩定上片運營</b><p>一條龍質感後製，確保月產 8 片高穩定產出，維持帳號權重，搶下平台流量紅利。</p></div></div>
        <div style="background: #fff8f8; padding: 15px; border-radius: 15px; border: 1.5px dashed var(--accent-color); text-align: left; margin-top: 10px;">
            <div style="font-size: 12px; color: var(--text-sub); text-decoration: line-through;">原價 $20,000</div>
            <div style="font-size: 24px; font-weight: 800; color: var(--accent-color);">$15,000<small style="font-size: 12px; color: #666; margin-left: 5px;">/月</small></div>
        </div>
    </div>

    <div class="kc-scope">
        <div class="kc-header"><h2>預約專業 IP 診斷</h2><p>獲取品牌增長機會，安排 1vs1 深度診斷。</p></div>
        <script id="kc-form-definition" type="text/template">
            * [] 品牌 / 公司名稱
            * -() 產業類別:餐飲美食,美髮美容,房地產,電商零售,其他
            * -() 經營核心目標:知名度提升,導流成交,獲取私域客源,加盟招募,其他
            * -[] 遇到的最大痛點:沒時間拍,沒內容劇本,有流量沒轉化,拍攝成本高,其他
            * -() 偏好風格:專業知識,幽默劇情,人物訪談,產品實測,其他
            [[]] 參考對標帳號或具體目標內容
            [] 推薦人名字 (( 若無可不填 ))
        </script>
        <div id="kc-form-fields"></div>
        <button type="button" onclick="window.kcHandleSubmit()" class="kc-submit-btn">產生並開啟 LINE 送出</button>
    </div>
</div>

<div class="action-bar">
    <a href="mailto:imkiv29@outlook.com" class="btn btn-mail"><i class="fa-solid fa-envelope"></i> 寄信給 K粉</a>
    <a href="https://line.me/ti/p/YA_OFGUPxi" class="btn btn-line"><i class="fa-brands fa-line"></i> 線上諮詢</a>
</div>

<div class="qr-modal" id="qrModal"><div class="qr-content"><h3>分享我的名片</h3><div id="qrcode" style="display:flex; justify-content:center; margin: 20px 0;"></div><button onclick="document.getElementById('qrModal').style.display='none'" style="border:none; padding:10px 25px; border-radius:10px; background:#f1f2f6;">關閉</button></div></div>

<script>
(function () {
    var formDef = document.getElementById("kc-form-definition");
    var formFields = document.getElementById("kc-form-fields");
    var formStructure = [];

    function decodeHtml(s){ var t = document.createElement("textarea"); t.innerHTML = s == null ? "" : String(s); return t.value; }
    function esc(str) { return String(str || "").replace(/[&<>"']/g, function (s) { return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[s]; }); }

    function addInput(raw, type) {
        var content = decodeHtml(raw).replace("[[]]", "").replace("[]", "");
        var meta = parseMeta(content);
        var id = "kc_field_" + formStructure.length;
        var html = '<div class="kc-group"><label class="kc-label">' + esc(meta.label) + (meta.required ? '<span class="kc-star">*</span>' : '') + '</label>';
        html += type === "textarea" ? '<textarea id="' + id + '" class="kc-textarea" rows="3" placeholder="請填寫..."></textarea>' : '<input id="' + id + '" class="kc-input" type="text" placeholder="請輸入...">';
        html += '</div>';
        formFields.insertAdjacentHTML("beforeend", html);
        formStructure.push({ id: id, label: meta.label, type: type, required: meta.required });
    }

    function addOptions(raw, type) {
        var parts = decodeHtml(raw).split(":");
        var meta = parseMeta(parts[0] || "");
        var options = (parts[1] || "").split(",").map(function(v){ return v.trim(); }).filter(Boolean);
        var name = "kc_group_" + formStructure.length;
        var html = '<div class="kc-group"><label class="kc-label">' + esc(meta.label) + (meta.required ? '<span class="kc-star">*</span>' : '') + '</label><div class="kc-options">';
        
        for (var i = 0; i < options.length; i++) {
            var opt = options[i];
            var isOther = (opt === "其他");
            var inputId = isOther ? "other_input_" + formStructure.length : "";
            
            html += '<label class="kc-option">';
            html += '<input type="' + type + '" name="' + name + '" value="' + esc(opt) + '"' + (isOther ? ' id="other_radio_'+formStructure.length+'"' : '') + '>';
            html += '<span>' + esc(opt) + '</span>';
            if (isOther) {
                html += '<input type="text" class="inner-other-input" id="' + inputId + '" placeholder="按此填寫..." oninput="document.getElementById(\'other_radio_'+formStructure.length+'\').checked=true;">';
            }
            html += '</label>';
        }
        html += '</div></div>';
        formFields.insertAdjacentHTML("beforeend", html);
        formStructure.push({ name: name, label: meta.label, type: type, required: meta.required, otherId: inputId });
    }

    function parseMeta(text) {
        var required = false, clean = text.trim();
        if (clean.indexOf("*") === 0) { required = true; clean = clean.substring(1).trim(); }
        clean = clean.replace(/^-?\(\)/, "").replace(/^-?\[\]/, "").trim();
        var m = clean.match(/(.+?)\(\((.+?)\)\)/);
        return { label: (m ? m[1] : clean).trim(), required: required };
    }

    window.kcHandleSubmit = function () {
        var msg = "[ 短影音 IP 諮詢預約 ]\n------------------\n";
        for (var i = 0; i < formStructure.length; i++) {
            var item = formStructure[i], val = "";
            if (item.type === "text" || item.type === "textarea") {
                val = document.getElementById(item.id).value.trim();
            } else {
                var selected = document.querySelectorAll('input[name="' + item.name + '"]:checked'), arr = [];
                for (var j = 0; j < selected.length; j++) {
                    var v = selected[j].value;
                    if (v === "其他" && item.otherId) {
                        var otherText = document.getElementById(item.otherId).value.trim();
                        v = "其他(" + (otherText || "未註明") + ")";
                    }
                    arr.push(v);
                }
                val = arr.join(", ");
            }
            if (item.required && !val) { alert("請完成必填項：" + item.label); return; }
            msg += "- " + item.label + ": " + (val || "未填寫") + "\n";
        }
        location.href = "https://line.me/R/oaMessage/%40512jpmlv/?" + encodeURIComponent(msg + "------------------\n(由預約系統產生)");
    };

    var lines = (formDef.textContent || "").split("\n").map(function(l){ return l.trim(); }).filter(Boolean);
    for (var k = 0; k < lines.length; k++) {
        var line = lines[k];
        if (line.indexOf("[[]]") > -1) addInput(line, "textarea");
        else if (line.indexOf("-()") > -1) addOptions(line, "radio");
        else if (line.indexOf("-[]") > -1) addOptions(line, "checkbox");
        else if (line.indexOf("[]") > -1) addInput(line, "text");
    }
})();

const qrModal = document.getElementById('qrModal');
document.getElementById('openQR').addEventListener('click', () => {
    const qrContainer = document.getElementById('qrcode');
    qrContainer.innerHTML = '';
    new QRCode(qrContainer, { text: window.location.href, width: 180, height: 180 });
    qrModal.style.display = 'flex';
});
window.onclick = (e) => { if (e.target == qrModal) qrModal.style.display = 'none'; }
</script>
<script async src="//www.instagram.com/embed.js"></script>
