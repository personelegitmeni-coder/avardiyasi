<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Murat ORTAÇ İtfaiye Portal-A</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --sidebar-bg: #111827;
            --sidebar-accent: #1f2937;
            --fire-red: #dc2626;
            --fire-red-dark: #991b1b;
            --fire-amber: #f59e0b;
            --bg-main: #f1f5f9;
            --topbar-bg: #ffffff;
            --text-dark: #0f172a;
            --text-muted: #64748b;
            --border-light: #e2e8f0;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }

        html, body {
            background-color: var(--bg-main);
            color: var(--text-dark);
            height: 100vh;
            width: 100vw;
            overflow: hidden;
        }

        .app-shell {
            display: flex;
            flex-direction: column;
            width: 100%;
            height: 100vh;
            overflow: hidden;
        }

        /* PORTAL GİRİŞ KİLİDİ EKRANI */
        #portal-lock-screen {
            position: fixed;
            inset: 0;
            background: radial-gradient(circle at top right, #7f1d1d 0%, #111827 65%);
            z-index: 9999;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .lock-box {
            background: #ffffff;
            border-top: 6px solid var(--fire-red);
            border-radius: 20px;
            padding: 36px 30px;
            width: 100%;
            max-width: 400px;
            text-align: center;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45);
        }

        .lock-icon {
            width: 68px;
            height: 68px;
            background: #fef2f2;
            color: var(--fire-red);
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
            margin: 0 auto 18px;
            border: 2px solid #fecaca;
        }

        /* ANA İÇERİK ALANI */
        .main-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            height: 100vh;
            min-width: 0;
            background-color: var(--bg-main);
            position: relative;
        }

        .top-bar {
            min-height: 62px;
            background-color: var(--topbar-bg);
            border-bottom: 1px solid var(--border-light);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 8px 18px;
            gap: 12px;
            flex-wrap: wrap;
        }

        .top-left {
            display: flex;
            align-items: center;
            gap: 12px;
            min-width: 0;
        }

        .brand-mini {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
        }

        .brand-mini-logo {
            width: 38px;
            height: 38px;
            background: linear-gradient(135deg, #b91c1c 0%, #7f1d1d 100%);
            color: #ffffff;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 17px;
            flex-shrink: 0;
        }

        .brand-mini-text strong {
            display: block;
            font-size: 14px;
            font-weight: 800;
            color: var(--text-dark);
            line-height: 1.15;
        }

        .brand-mini-text span {
            display: block;
            font-size: 10.5px;
            font-weight: 700;
            color: var(--fire-red-dark);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .active-tab-badge {
            display: flex;
            align-items: center;
            gap: 8px;
            background: #fef2f2;
            border: 1px solid #fecaca;
            padding: 6px 14px;
            border-radius: 99px;
        }

        .pulse-dot {
            width: 9px;
            height: 9px;
            background-color: var(--fire-red);
            border-radius: 50%;
            flex-shrink: 0;
        }

        #current-page-title {
            font-size: 13.5px;
            font-weight: 800;
            color: var(--fire-red-dark);
            white-space: nowrap;
        }

        .datetime-pill {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: #f8fafc;
            border: 1px solid #cbd5e1;
            color: var(--text-dark);
            padding: 6px 12px;
            border-radius: 99px;
            font-size: 12.5px;
            font-weight: 700;
            white-space: nowrap;
        }

        .datetime-pill i {
            color: var(--fire-red);
        }

        .top-actions {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-shrink: 0;
            flex-wrap: wrap;
        }

        .action-btn {
            background: #ffffff;
            color: var(--text-dark);
            border: 1px solid #cbd5e1;
            padding: 7px 12px;
            border-radius: 8px;
            font-size: 12.5px;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            text-decoration: none;
            white-space: nowrap;
        }

        .action-btn.primary-action {
            background: var(--fire-red);
            color: #ffffff;
            border-color: var(--fire-red);
        }

        .action-btn.call-top-btn {
            background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
            color: #ffffff;
            border-color: #15803d;
        }

        .action-btn.admin-top-btn {
            background: #111827;
            color: #fbbf24;
            border-color: #374151;
        }

        /* ANA EKRAN KART VİTRİNİ */
        #home-cards-view {
            flex: 1;
            overflow-y: auto;
            padding: 24px 20px 36px;
            background-color: var(--bg-main);
        }

        .home-cards-container {
            max-width: 1120px;
            margin: 0 auto;
        }

        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 16px;
        }

        .module-card {
            background: linear-gradient(145deg, #1f2937 0%, #111827 100%);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-top: 4px solid var(--fire-red);
            border-radius: 16px;
            padding: 20px;
            color: #ffffff;
            cursor: pointer;
            text-align: left;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 14px;
            transition: all 0.2s ease;
            box-shadow: 0 8px 20px rgba(15, 23, 42, 0.12);
        }

        .module-card:hover {
            transform: translateY(-3px);
            border-color: rgba(245, 158, 11, 0.55);
            box-shadow: 0 14px 26px rgba(15, 23, 42, 0.2);
        }

        .module-card-top {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .module-card-icon {
            width: 46px;
            height: 46px;
            border-radius: 12px;
            background: rgba(245, 158, 11, 0.16);
            border: 1px solid rgba(245, 158, 11, 0.35);
            color: var(--fire-amber);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            flex-shrink: 0;
        }

        .module-card-arrow {
            color: #9ca3af;
            font-size: 14px;
        }

        .module-card-title {
            font-size: 16px;
            font-weight: 800;
            color: #ffffff;
            line-height: 1.25;
        }

        .module-card-sub {
            font-size: 12.5px;
            color: #cbd5e1;
            margin-top: 4px;
            line-height: 1.35;
        }

        /* IFRAME ALANI */
        .content-viewer {
            flex: 1;
            position: relative;
            width: 100%;
            height: calc(100vh - 62px);
            background: #ffffff;
            overflow: hidden;
            display: none;
        }

        iframe {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            border: none;
            display: block;
            background: #ffffff;
        }

        body.fullscreen-mode .top-bar {
            display: none !important;
        }

        body.fullscreen-mode .content-viewer {
            height: 100vh;
            width: 100vw;
        }

        #exit-fullscreen-btn {
            display: none;
            position: fixed;
            bottom: 18px;
            right: 18px;
            z-index: 2000;
            background: var(--sidebar-bg);
            color: #fff;
            border: 2px solid var(--fire-amber);
            padding: 10px 16px;
            border-radius: 99px;
            font-size: 13px;
            font-weight: 700;
            cursor: pointer;
            align-items: center;
            gap: 8px;
        }

        body.fullscreen-mode #exit-fullscreen-btn {
            display: flex;
        }

        /* ADMIN PANELİ */
        #admin-view {
            display: none;
            flex: 1;
            background-color: var(--bg-main);
            overflow-y: auto;
            padding: 28px 20px;
        }

        .admin-container {
            max-width: 820px;
            margin: 0 auto;
        }

        .admin-card {
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-top: 4px solid var(--fire-red);
            border-radius: 16px;
            padding: 24px;
            margin-bottom: 20px;
        }

        .admin-card h2 {
            font-size: 17px;
            color: var(--text-dark);
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 1px solid var(--border-light);
            padding-bottom: 12px;
        }

        .form-group {
            margin-bottom: 15px;
            text-align: left;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 700;
            color: #334155;
            margin-bottom: 6px;
        }

        .form-control {
            width: 100%;
            padding: 12px 14px;
            background: #f8fafc;
            border: 1px solid #cbd5e1;
            border-radius: 10px;
            color: var(--text-dark);
            font-size: 14px;
        }

        .btn-primary {
            background: var(--fire-red);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 14px;
            cursor: pointer;
            width: 100%;
        }

        .switch-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #f8fafc;
            padding: 16px;
            border-radius: 12px;
            border: 1px solid var(--border-light);
            margin-bottom: 16px;
        }

        .switch {
            position: relative;
            display: inline-block;
            width: 52px;
            height: 28px;
        }

        .switch input { opacity: 0; width: 0; height: 0; }

        .slider {
            position: absolute;
            cursor: pointer;
            inset: 0;
            background-color: #cbd5e1;
            transition: .3s;
            border-radius: 34px;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 20px;
            width: 20px;
            left: 4px;
            bottom: 4px;
            background-color: white;
            transition: .3s;
            border-radius: 50%;
        }

        input:checked + .slider { background-color: #16a34a; }
        input:checked + .slider:before { transform: translateX(24px); }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 12px;
        }

        .info-box {
            background: #f8fafc;
            padding: 14px;
            border-radius: 10px;
            border: 1px solid var(--border-light);
            border-left: 4px solid var(--fire-red);
        }

        .info-box small {
            color: var(--text-muted);
            font-size: 11.5px;
            display: block;
            margin-bottom: 2px;
        }

        .tc-list-wrap {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 10px;
        }

        .tc-chip {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: #f8fafc;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            padding: 6px 10px;
            font-size: 13px;
            font-weight: 700;
            color: var(--text-dark);
        }

        .tc-chip button {
            background: none;
            border: none;
            color: var(--fire-red);
            cursor: pointer;
            font-size: 13px;
            display: inline-flex;
            align-items: center;
        }

        @media (max-width: 768px) {
            .action-btn span {
                display: none;
            }
            .cards-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <div id="portal-lock-screen">
        <div class="lock-box">
            <div class="lock-icon">
                <i class="fa-solid fa-fire-extinguisher"></i>
            </div>
            <h2 style="font-size: 20px; font-weight: 800; color: #0f172a; margin-bottom: 6px;">Murat ORTAÇ İtfaiye Portal-A</h2>
            <p style="font-size: 13px; color: #64748b; margin-bottom: 20px;">Bu portal şifre korumalıdır. Devam etmek için giriş şifresini giriniz.</p>
            <div class="form-group">
                <input type="text" id="portal-pass-input" class="form-control" placeholder="Portal Giriş Şifresi..." onkeypress="if(event.key==='Enter') checkPortalPassword()">
            </div>
            <button class="btn-primary" onclick="checkPortalPassword()">
                <i class="fa-solid fa-unlock-keyhole"></i> SİSTEME GİRİŞ YAP
            </button>
            <p id="portal-lock-error" style="color: #dc2626; font-size: 13px; font-weight: 600; margin-top: 12px; display: none;">Hatalı şifre girdiniz!</p>
        </div>
    </div>

    <button id="exit-fullscreen-btn" onclick="toggleFullscreenMode()">
        <i class="fa-solid fa-compress"></i> Ekranı Daralt
    </button>

    <div class="app-shell">
        <main class="main-content">
            <header class="top-bar">
                <div class="top-left">
                    <div class="brand-mini" onclick="showHomeCards()" title="Ana Kart Ekranına Dön">
                        <div class="brand-mini-logo">
                            <i class="fa-solid fa-fire-flame-curved"></i>
                        </div>
                        <div class="brand-mini-text">
                            <strong>Murat ORTAÇ</strong>
                            <span>İtfaiye Portal-A</span>
                        </div>
                    </div>

                    <div class="active-tab-badge">
                        <span class="pulse-dot"></span>
                        <span id="current-page-title">ANA EKRAN</span>
                    </div>

                    <div class="datetime-pill" id="live-datetime">
                        <i class="fa-regular fa-clock"></i>
                        <span id="datetime-text">--.--.---- --:--:--</span>
                    </div>
                </div>

                <div class="top-actions">
                    <button class="action-btn" id="home-cards-btn" onclick="showHomeCards()" title="Kart Menüsü">
                        <i class="fa-solid fa-grip"></i> <span>Kartlar</span>
                    </button>
                    <button class="action-btn" id="reload-iframe-btn" onclick="reloadIframe()" style="display: none;" title="Sayfayı Yenile">
                        <i class="fa-solid fa-rotate-right"></i> <span>Yenile</span>
                    </button>
                    <button class="action-btn primary-action" id="fullscreen-btn" onclick="toggleFullscreenMode()" style="display: none;" title="Formu Tüm Ekrana Yay">
                        <i class="fa-solid fa-expand"></i> <span>Geniş Ekran</span>
                    </button>
                    <a href="#" id="external-link-btn" target="_blank" rel="noopener noreferrer" class="action-btn" style="display: none;" title="Ayrı Sekmede Aç">
                        <i class="fa-solid fa-up-right-from-square"></i> <span>Yeni Sekme</span>
                    </a>
                    <a href="tel:05323943946" class="action-btn call-top-btn" title="Murat Amiri Ara">
                        <i class="fa-solid fa-phone-volume"></i> <span>Murat Amiri Ara</span>
                    </a>
                    <button class="action-btn admin-top-btn" id="admin-nav-btn" onclick="openAdminSection()" title="Admin Paneli">
                        <i class="fa-solid fa-shield-halved"></i> <span>ADMIN PANELİ</span>
                    </button>
                </div>
            </header>

            <section id="home-cards-view">
                <div class="home-cards-container">
                    <div class="cards-grid" id="cards-grid"></div>
                </div>
            </section>

            <div class="content-viewer" id="content-viewer">
                <iframe id="content-frame" src="" allowfullscreen loading="eager"></iframe>
            </div>

            <div id="admin-view">
                <div class="admin-container">
                    <div id="admin-login-box" class="admin-card" style="max-width: 420px; margin: 30px auto;">
                        <h2><i class="fa-solid fa-user-shield"></i> Yönetici Girişi</h2>
                        <div class="form-group">
                            <label>Admin Kullanıcı Adı (TC)</label>
                            <input type="text" id="admin-user" class="form-control" placeholder="Kullanıcı adınız...">
                        </div>
                        <div class="form-group">
                            <label>Admin Şifresi</label>
                            <input type="password" id="admin-pass" class="form-control" placeholder="Şifreniz..." onkeypress="if(event.key==='Enter') loginAdmin()">
                        </div>
                        <button class="btn-primary" onclick="loginAdmin()">
                            <i class="fa-solid fa-right-to-bracket"></i> PANELİ AÇ
                        </button>
                        <p id="admin-login-error" style="color: #dc2626; font-size: 13px; font-weight: 600; margin-top: 10px; display: none;">Kullanıcı adı veya şifre hatalı!</p>
                    </div>

                    <div id="admin-dashboard" style="display: none;">
                        <div class="admin-card">
                            <div style="display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-light); padding-bottom: 12px; margin-bottom: 16px;">
                                <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-id-card-clip"></i> Yönetici Bilgileri</h2>
                                <button onclick="logoutAdmin()" style="background: #111827; color: #fff; border: none; padding: 7px 14px; border-radius: 8px; cursor: pointer; font-size: 12px; font-weight: 600;">
                                    <i class="fa-solid fa-power-off"></i> Çıkış Yap
                                </button>
                            </div>
                            <div class="info-grid">
                                <div class="info-box">
                                    <small>Yönetici Adı / Ünvan</small>
                                    <strong>Murat ORTAÇ - Vardiya Amiri</strong>
                                </div>
                                <div class="info-box">
                                    <small>Admin Kullanıcı Kodu</small>
                                    <strong>12544424006</strong>
                                </div>
                                <div class="info-box">
                                    <small>İletişim Telefonu</small>
                                    <strong>0532 394 39 46</strong>
                                </div>
                                <div class="info-box">
                                    <small>E-Posta Adresi</small>
                                    <strong>personelegitmeni@gmail.com</strong>
                                </div>
                            </div>
                        </div>

                        <div class="admin-card">
                            <h2><i class="fa-solid fa-lock"></i> Portal Şifre Koruma Ayarları</h2>
                            <p style="font-size: 13px; color: #64748b; margin-bottom: 16px;">
                                Siteye giriş şifresini aktif ettiğinizde, portalı açan personelden şifre veya tanımlı TC numarası istenir. Kapatırsanız herkes doğrudan erişebilir.
                            </p>

                            <div class="switch-row">
                                <div>
                                    <strong style="display: block; font-size: 14.5px; color: #0f172a;">Site Giriş Şifresi Koruması</strong>
                                    <span id="lock-status-text" style="font-size: 12.5px; color: #64748b;">Şu an: Kapalı (Herkese Açık)</span>
                                </div>
                                <label class="switch">
                                    <input type="checkbox" id="site-lock-toggle" onchange="toggleSiteLock()">
                                    <span class="slider"></span>
                                </label>
                            </div>

                            <div class="form-group">
                                <label>Portal Giriş Şifresi (Personel Girişi İçin)</label>
                                <div style="display: flex; gap: 10px;">
                                    <input type="text" id="site-password-setting" class="form-control" placeholder="Örn: 394397">
                                    <button class="btn-primary" style="width: auto; white-space: nowrap;" onclick="saveSitePassword()">
                                        <i class="fa-solid fa-floppy-disk"></i> Şifreyi Kaydet
                                    </button>
                                </div>
                            </div>

                            <div class="form-group">
                                <label>İzinli TC Numaraları (Site Kilitli İken Sadece TC İle Giriş)</label>
                                <div style="display: flex; gap: 10px;">
                                    <input type="text" id="allowed-tc-input" class="form-control" maxlength="11" inputmode="numeric" placeholder="11 haneli TC numarası..." onkeypress="if(event.key==='Enter') { event.preventDefault(); addAllowedTc(); }">
                                    <button class="btn-primary" style="width: auto; white-space: nowrap;" onclick="addAllowedTc()">
                                        <i class="fa-solid fa-user-plus"></i> TC Ekle
                                    </button>
                                </div>
                                <div id="allowed-tc-list" class="tc-list-wrap"></div>
                            </div>

                            <p id="settings-saved-msg" style="color: #16a34a; font-size: 13px; font-weight: 600; display: none; margin-top: 8px;">
                                <i class="fa-solid fa-circle-check"></i> Ayarlar başarıyla kaydedildi!
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <script>
        const ADMIN_USER = "12544424006";
        const ADMIN_PASS = "394397";

        // Google Apps Script Web App URL'nizi buraya ekleyerek tüm cihazlardan merkezi kayıt alabilirsiniz
        const LOG_WEBHOOK_URL = "";

        const menuItems = [
            { title: "FİRMALAR", subtitle: "Tesis & Firma Rehberi", url: "https://personelegitmeni-coder.github.io/firmalar/", icon: "fa-building" },
            { title: "GÜNLÜK LOG", subtitle: "Vardiya Kayıtları", url: "https://personelegitmeni-coder.github.io/log/", icon: "fa-clipboard-list" },
            { title: "HİDRANT", subtitle: "Hidrant Hat & Basınç", url: "https://personelegitmeni-coder.github.io/hidrant/", icon: "fa-faucet-drip" },
            { title: "YSC", subtitle: "Yangın Söndürme Cihazı", url: "https://personelegitmeni-coder.github.io/ysc/", icon: "fa-fire-extinguisher" },
            { title: "EĞİTİMLER", subtitle: "Personel Tatbikat & Eğitim", url: "https://personelegitmeni-coder.github.io/egitimpersonel/", icon: "fa-graduation-cap" },
            { title: "SUNUMLAR", subtitle: "Eğitim Dokümanları", url: "https://personelegitmeni-coder.github.io/sunumlar/", icon: "fa-person-chalkboard" },
            { title: "ARAÇ ARIZALARI", subtitle: "Araç Bakım & Arıza Takip", url: "https://personelegitmeni-coder.github.io/aracarizalari/", icon: "fa-truck-medical" }
        ];

        window.onload = function() {
            updateDateTime();
            setInterval(updateDateTime, 1000);
            renderCards();
            initSiteLock();
            showHomeCards();
        };

        function updateDateTime() {
            const now = new Date();
            const tarih = now.toLocaleDateString("tr-TR", {
                day: "2-digit",
                month: "2-digit",
                year: "numeric"
            });
            const saat = now.toLocaleTimeString("tr-TR", {
                hour: "2-digit",
                minute: "2-digit",
                second: "2-digit"
            });
            const el = document.getElementById("datetime-text");
            if (el) {
                el.innerText = `${tarih} ${saat}`;
            }
        }

        function renderCards() {
            const grid = document.getElementById("cards-grid");
            grid.innerHTML = "";

            menuItems.forEach((item, index) => {
                const card = document.createElement("button");
                card.type = "button";
                card.className = "module-card";
                card.id = "card-btn-" + index;
                card.innerHTML = `
                    <div class="module-card-top">
                        <div class="module-card-icon"><i class="fa-solid ${item.icon}"></i></div>
                        <div class="module-card-arrow"><i class="fa-solid fa-arrow-up-right-from-square"></i></div>
                    </div>
                    <div>
                        <div class="module-card-title">${item.title}</div>
                        <div class="module-card-sub">${item.subtitle}</div>
                    </div>
                `;
                card.onclick = () => loadTab(index);
                grid.appendChild(card);
            });
        }

        function showHomeCards() {
            document.getElementById("admin-nav-btn").classList.remove("active");
            document.getElementById("current-page-title").innerText = "ANA EKRAN";

            document.getElementById("home-cards-view").style.display = "block";
            document.getElementById("content-viewer").style.display = "none";
            document.getElementById("admin-view").style.display = "none";

            document.getElementById("reload-iframe-btn").style.display = "none";
            document.getElementById("fullscreen-btn").style.display = "none";
            document.getElementById("external-link-btn").style.display = "none";
        }

        function loadTab(index) {
            const selected = menuItems[index];
            document.getElementById("admin-nav-btn").classList.remove("active");

            document.getElementById("home-cards-view").style.display = "none";
            document.getElementById("admin-view").style.display = "none";
            document.getElementById("content-viewer").style.display = "block";

            document.getElementById("reload-iframe-btn").style.display = "inline-flex";
            document.getElementById("fullscreen-btn").style.display = "inline-flex";
            document.getElementById("external-link-btn").style.display = "inline-flex";

            document.getElementById("current-page-title").innerText = selected.title;
            document.getElementById("external-link-btn").href = selected.url;

            const frame = document.getElementById("content-frame");
            frame.removeAttribute("srcdoc");
            frame.src = selected.url;
        }

        function reloadIframe() {
            const iframe = document.getElementById("content-frame");
            iframe.src = iframe.src;
        }

        function toggleFullscreenMode() {
            document.body.classList.toggle("fullscreen-mode");
        }

        function openAdminSection() {
            document.getElementById("admin-nav-btn").classList.add("active");
            document.getElementById("current-page-title").innerText = "ADMIN YÖNETİM PANELİ";

            document.getElementById("home-cards-view").style.display = "none";
            document.getElementById("content-viewer").style.display = "none";
            document.getElementById("admin-view").style.display = "block";

            document.getElementById("reload-iframe-btn").style.display = "none";
            document.getElementById("fullscreen-btn").style.display = "none";
            document.getElementById("external-link-btn").style.display = "none";
        }

        function loginAdmin() {
            const user = document.getElementById("admin-user").value.trim();
            const pass = document.getElementById("admin-pass").value.trim();
            const errorMsg = document.getElementById("admin-login-error");

            if (user === ADMIN_USER && pass === ADMIN_PASS) {
                errorMsg.style.display = "none";
                document.getElementById("admin-login-box").style.display = "none";
                document.getElementById("admin-dashboard").style.display = "block";
                loadAdminSettingsUI();
            } else {
                errorMsg.style.display = "block";
            }
        }

        function logoutAdmin() {
            document.getElementById("admin-user").value = "";
            document.getElementById("admin-pass").value = "";
            document.getElementById("admin-dashboard").style.display = "none";
            document.getElementById("admin-login-box").style.display = "block";
        }

        function getAllowedTcList() {
            try {
                const raw = localStorage.getItem("portal_allowed_tc_list");
                const parsed = raw ? JSON.parse(raw) : [];
                return Array.isArray(parsed) ? parsed : [];
            } catch (e) {
                return [];
            }
        }

        function setAllowedTcList(list) {
            localStorage.setItem("portal_allowed_tc_list", JSON.stringify(list));
        }

        function renderAllowedTcList() {
            const container = document.getElementById("allowed-tc-list");
            if (!container) return;
            const list = getAllowedTcList();
            container.innerHTML = "";

            list.forEach((tc) => {
                const chip = document.createElement("span");
                chip.className = "tc-chip";
                chip.innerHTML = `${tc} <button type="button" onclick="removeAllowedTc('${tc}')" title="Sil"><i class="fa-solid fa-xmark"></i></button>`;
                container.appendChild(chip);
            });
        }

        function addAllowedTc() {
            const input = document.getElementById("allowed-tc-input");
            const tc = input.value.replace(/\D/g, "").trim();
            if (tc.length !== 11) {
                alert("Lütfen 11 haneli geçerli bir TC kimlik numarası girin.");
                return;
            }
            const list = getAllowedTcList();
            if (!list.includes(tc)) {
                list.push(tc);
                setAllowedTcList(list);
                renderAllowedTcList();
                showSavedNotification();
            }
            input.value = "";
        }

        function removeAllowedTc(tc) {
            const list = getAllowedTcList().filter(item => item !== tc);
            setAllowedTcList(list);
            renderAllowedTcList();
            showSavedNotification();
        }

        function getDeviceInfo() {
            const ua = navigator.userAgent || "Bilinmiyor";
            const isMobile = /Android|iPhone|iPad|iPod|Mobile/i.test(ua);
            const platform = isMobile ? "Mobil" : "Masaüstü";
            const screenRes = `${window.screen.width}x${window.screen.height}`;
            return `${platform} (${screenRes}) | ${ua}`;
        }

        function getIpLocationInfo() {
            return fetch("https://ipapi.co/json/")
                .then(res => res.ok ? res.json() : null)
                .then(data => {
                    if (!data) return "IP/Konum alınamadı";
                    const parts = [data.city, data.region, data.country_name].filter(Boolean);
                    return `${parts.join(", ") || "Bilinmiyor"} (IP: ${data.ip || "-"})`;
                })
                .catch(() => "IP/Konum alınamadı");
        }

        function getGpsLocationInfo() {
            return new Promise((resolve) => {
                if (!navigator.geolocation) {
                    resolve("GPS desteklenmiyor");
                    return;
                }
                navigator.geolocation.getCurrentPosition(
                    (pos) => {
                        const lat = pos.coords.latitude.toFixed(6);
                        const lon = pos.coords.longitude.toFixed(6);
                        resolve(`GPS: ${lat}, ${lon} (https://maps.google.com/?q=${lat},${lon})`);
                    },
                    () => resolve("GPS izni verilmedi"),
                    { enableHighAccuracy: true, timeout: 4000, maximumAge: 60000 }
                );
            });
        }

        async function recordTcLogin(tc) {
            const now = new Date();
            const tarihSaat = now.toLocaleString("tr-TR");
            const cihaz = getDeviceInfo();
            const [gpsInfo, ipInfo] = await Promise.all([getGpsLocationInfo(), getIpLocationInfo()]);
            const nereden = `${gpsInfo} | ${ipInfo}`;

            const logEntry = {
                tc,
                tarihSaat,
                nereden,
                cihaz
            };

            try {
                const existing = JSON.parse(localStorage.getItem("portal_login_logs") || "[]");
                existing.unshift(logEntry);
                localStorage.setItem("portal_login_logs", JSON.stringify(existing.slice(0, 200)));
            } catch (e) {}

            if (LOG_WEBHOOK_URL) {
                fetch(LOG_WEBHOOK_URL, {
                    method: "POST",
                    mode: "no-cors",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify(logEntry)
                }).catch(() => {});
            }
        }

        function initSiteLock() {
            const isLocked = localStorage.getItem("portal_lock_enabled") === "true";
            const isUnlockedSession = sessionStorage.getItem("portal_unlocked") === "true";

            if (!localStorage.getItem("portal_access_password")) {
                localStorage.setItem("portal_access_password", "394397");
            }

            if (isLocked && !isUnlockedSession) {
                document.getElementById("portal-lock-screen").style.display = "flex";
            } else {
                document.getElementById("portal-lock-screen").style.display = "none";
            }
        }

        function checkPortalPassword() {
            const entered = document.getElementById("portal-pass-input").value.trim();
            const correctPass = localStorage.getItem("portal_access_password") || "394397";
            const allowedTcList = getAllowedTcList();
            const isAllowedTc = /^\d{11}$/.test(entered) && allowedTcList.includes(entered);

            if (entered === correctPass || isAllowedTc) {
                sessionStorage.setItem("portal_unlocked", "true");
                document.getElementById("portal-lock-screen").style.display = "none";
                document.getElementById("portal-lock-error").style.display = "none";
                if (isAllowedTc) {
                    recordTcLogin(entered);
                }
            } else {
                document.getElementById("portal-lock-error").style.display = "block";
            }
        }

        function loadAdminSettingsUI() {
            const isLocked = localStorage.getItem("portal_lock_enabled") === "true";
            const savedPass = localStorage.getItem("portal_access_password") || "394397";

            document.getElementById("site-lock-toggle").checked = isLocked;
            document.getElementById("site-password-setting").value = savedPass;
            updateLockStatusText(isLocked);
            renderAllowedTcList();
        }

        function toggleSiteLock() {
            const isChecked = document.getElementById("site-lock-toggle").checked;
            localStorage.setItem("portal_lock_enabled", isChecked);
            updateLockStatusText(isChecked);
            showSavedNotification();
        }

        function saveSitePassword() {
            const newPass = document.getElementById("site-password-setting").value.trim();
            if (newPass.length < 3) {
                alert("Lütfen en az 3 karakterli bir şifre belirleyin.");
                return;
            }
            localStorage.setItem("portal_access_password", newPass);
            showSavedNotification();
        }

        function updateLockStatusText(isLocked) {
            const statusText = document.getElementById("lock-status-text");
            if (isLocked) {
                statusText.innerText = "Şu an: AKTİF (Girişte Şifre İsteniyor)";
                statusText.style.color = "#16a34a";
            } else {
                statusText.innerText = "Şu an: KAPALI (Herkese Açık)";
                statusText.style.color = "#64748b";
            }
        }

        function showSavedNotification() {
            const msg = document.getElementById("settings-saved-msg");
            msg.style.display = "block";
            setTimeout(() => { msg.style.display = "none"; }, 3000);
        }
    </script>
</body>
</html>
