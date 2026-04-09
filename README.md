<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DHN AKADEMİ | LGS 2026 FULL BANK</title>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --p: #6c5ce7; --bg: #0b0e14; --sidebar-bg: #121620; --card-bg: #1a1f2b;
            --border: rgba(255,255,255,0.08); --text: #ffffff;
            --success: #00b894; --danger: #ff7675; --warning: #f1c40f;
        }

        body { font-family: 'Outfit', sans-serif; background-color: var(--bg); color: var(--text); margin: 0; display: flex; height: 100vh; overflow: hidden; }

        /* --- SIDEBAR --- */
        .sidebar { width: 280px; background: var(--sidebar-bg); border-right: 1px solid var(--border); display: flex; flex-direction: column; padding: 25px; z-index: 10; }
        .logo { font-size: 26px; font-weight: 800; color: var(--p); text-align: center; margin-bottom: 40px; text-transform: uppercase; letter-spacing: 2px; animation: blink 2s infinite; }
        @keyframes blink { 0%, 100% { opacity: 1; text-shadow: 0 0 20px var(--p); } 50% { opacity: 0.5; text-shadow: none; } }
        .nav-item { padding: 14px 18px; border-radius: 14px; cursor: pointer; transition: 0.2s; font-weight: 500; display: flex; align-items: center; gap: 12px; margin-bottom: 8px; }
        .nav-item:hover { background: rgba(108, 92, 231, 0.1); }
        .nav-item.active { background: var(--p); color: white; }

        /* --- CONTENT --- */
        .content { flex: 1; padding: 40px; overflow-y: auto; display: flex; justify-content: center; align-items: center; background: radial-gradient(circle at top right, #161b29, #0b0e14); position: relative; }
        .card { background: var(--card-bg); padding: 40px; border-radius: 30px; width: 100%; max-width: 800px; box-shadow: 0 30px 60px rgba(0,0,0,0.4); border: 1px solid var(--border); animation: fadeIn 0.4s ease; }
        @keyframes fadeIn { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }
        .hidden { display: none !important; }

        /* --- UI ELEMENTS --- */
        .option { background: rgba(255,255,255,0.05); border: 1px solid var(--border); padding: 18px; border-radius: 15px; margin-top: 12px; cursor: pointer; transition: 0.2s; }
        .option:hover { border-color: var(--p); background: rgba(108, 92, 231, 0.1); }
        .correct { background: var(--success) !important; border-color: var(--success); }
        .wrong { background: var(--danger) !important; border-color: var(--danger); }
        .progress { height: 10px; background: #222; border-radius: 5px; margin-bottom: 25px; overflow: hidden; }
        .progress-bar { height: 100%; background: var(--p); width: 0%; transition: 0.4s; }
        .res-box { display: flex; justify-content: space-around; margin: 25px 0; }
        .res-item { text-align: center; background: rgba(0,0,0,0.2); padding: 15px; border-radius: 15px; min-width: 80px; }
        .res-val { display: block; font-size: 24px; font-weight: 800; color: var(--p); }
        .msg-box { padding: 20px; border-radius: 15px; font-weight: 600; font-size: 18px; margin-top: 20px; border-left: 5px solid; }
        .btn { width: 100%; padding: 16px; background: var(--p); border: none; border-radius: 12px; color: #fff; font-weight: 800; cursor: pointer; }
        input { width: 100%; padding: 16px; margin: 10px 0; border-radius: 12px; border: 1px solid var(--border); background: #000; color: #fff; box-sizing: border-box; }
    </style>
</head>
<body>

    <div id="sidebar" class="sidebar hidden">
        <div class="logo">DHN AKADEMİ</div>
        <div class="nav-group">
            <div class="nav-item" onclick="loadLesson('Matematik', this)">📐 Matematik</div>
            <div class="nav-item" onclick="loadLesson('Türkçe', this)">📚 Türkçe</div>
            <div class="nav-item" onclick="loadLesson('Fen Bilimleri', this)">🧪 Fen Bilimleri</div>
            <div class="nav-item" onclick="loadLesson('İnkılap Tarihi', this)">📜 İnkılap</div>
            <div class="nav-item" onclick="loadLesson('Din Kültürü', this)">🌙 Din Kültürü</div>
        </div>
        <div style="margin-top: auto; color: var(--danger); cursor: pointer; font-weight: bold; text-align: center;" onclick="location.reload()">🚪 Çıkış Yap</div>
    </div>

    <div class="content">
        <div id="auth-box" class="card">
            <h1 style="text-align: center; margin-bottom: 30px;">LGS 2026 PRO</h1>
            <input type="text" id="user" placeholder="Adın ne şampiyon?">
            <input type="password" id="pass" placeholder="Şifren">
            <button class="btn" style="margin-top:15px" onclick="login()">OTURUM AÇ</button>
        </div>

        <div id="unit-box" class="card hidden">
            <h2 id="title" style="margin: 0 0 20px 0; color: var(--p);">Ders Seçiniz</h2>
            <div id="units" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px;"></div>
        </div>

        <div id="quiz-box" class="card hidden">
            <div style="display: flex; justify-content: space-between; margin-bottom: 10px; font-weight: bold;">
                <span id="cur-topic-name">Konu</span>
                <span id="q-count">1/15</span>
            </div>
            <div class="progress"><div id="bar" class="progress-bar"></div></div>
            <h3 id="q-text" style="min-height: 80px;">Soru Yükleniyor...</h3>
            <div id="opts"></div>
        </div>

        <div id="result-box" class="card hidden">
            <h2 style="text-align: center; margin: 0;">Ünite Tamamlandı! 🎯</h2>
            <div class="res-box">
                <div class="res-item"><span class="res-val" id="res-d">0</span><span class="res-label">Doğru</span></div>
                <div class="res-item"><span class="res-val" id="res-y" style="color:var(--danger)">0</span><span class="res-label">Yanlış</span></div>
                <div class="res-item"><span class="res-val" id="res-n" style="color:var(--warning)">0</span><span class="res-label">Net</span></div>
            </div>
            <div id="final-msg" class="msg-box"></div>
            <button class="btn" style="margin-top: 20px;" onclick="showUnits()">DERSLERE DÖN</button>
        </div>
    </div>

<script>
    let curLesson = "", curTopic = "", curIdx = 0;
    let stats = { d: 0, y: 0 };

    const db = {
        'Matematik': {
            'Çarpanlar ve Katlar': [
                {q: "48 ve 72'nin EBOB'u kaçtır?", a: ["12","24","36","48"], c: 1},
                {q: "91 sayısı hakkında hangisi doğrudur?", a: ["Asaldır","Çifttir","7'ye bölünür","3'ün katıdır"], c: 2},
                {q: "EBOB(A, B)=1 ise bu sayılar nasıldır?", a: ["Çift","Ardışık","Aralarında Asal","Eşit"], c: 2},
                {q: "İki zilden biri 12 diğeri 15 dk bir çalıyor. Beraber çaldıktan kaç dk sonra tekrar çalarlar?", a: ["30","45","60","90"], c: 2},
                {q: "En küçük asal sayı kaçtır?", a: ["0","1","2","3"], c: 2},
                {q: "45 sayısının kaç farklı asal çarpanı vardır?", a: ["1","2","3","4"], c: 1},
                {q: "Aralarında asal iki sayının EKOK'u 60 ise çarpımları kaçtır?", a: ["1","30","60","120"], c: 2},
                {q: "Kenarları 12 ve 20 olan dikdörtgen eş karelere bölünecektir. Karenin kenarı en çok kaç olur?", a: ["2","4","5","6"], c: 1},
                {q: "13'ün iki basamaklı en büyük katı?", a: ["78","91","93","98"], c: 1},
                {q: "Ardışık iki doğal sayının EBOB'u kaçtır?", a: ["0","1","2","Çarpımları"], c: 1}
            ],
            'Üslü İfadeler': [
                {q: "2⁻⁴ ifadesinin değeri?", a: ["16","1/16","-16","-8"], c: 1},
                {q: "(-3)⁴ sonucu nedir?", a: ["-81","81","-12","12"], c: 1},
                {q: "5³ . 5⁻² sonucu?", a: ["5","25","125","1"], c: 0},
                {q: "0,00005 sayısının bilimsel gösterimi?", a: ["5.10⁻⁴","5.10⁻⁵","0,5.10⁻⁴","50.10⁻⁶"], c: 1},
                {q: "8⁴ sayısı 2'nin kaçıncı kuvvetidir?", a: ["2¹²","2¹⁶","2⁸","2⁴"], c: 0},
                {q: "1/5⁻² kaça eşittir?", a: ["-25","1/25","25","-1/25"], c: 2},
                {q: "Üssü 0 olan her sayının (sıfır hariç) değeri?", a: ["0","1","Kendisi","Belirsiz"], c: 1},
                {q: "2³ + 2³ toplamı hangisidir?", a: ["2⁶","4³","2⁴","4⁶"], c: 2},
                {q: "Yarımın karesi kaçtır?", a: ["1/4","1/2","2","4"], c: 0},
                {q: "10⁻³ kaç basamaklıdır?", a: ["3","4","2","1"], c: 1}
            ],
            'Kareköklü İfadeler': [
                {q: "√144 + √81 toplamı?", a: ["15","18","21","25"], c: 2},
                {q: "√75 sayısı hangi tam sayılar arasındadır?", a: ["7-8","8-9","9-10","10-11"], c: 1},
                {q: "4√3 ifadesinin kök içine alınmış hali?", a: ["√12","√24","√48","√36"], c: 2},
                {q: "√0,16 kaça eşittir?", a: ["0,4","0,04","4","0,8"], c: 0},
                {q: "Rasyonel olmayan sayılara ne denir?", a: ["Doğal","Tam","İrrasyonel","Asal"], c: 2}
            ]
        },
        'Türkçe': {
            'Fiilimsiler': [
                {q: "'Gülmek sana yakışıyor' türü?", a: ["İsim-fiil","Sıfat-fiil","Zarf-fiil","Fiil"], c: 0},
                {q: "Hangisi sıfat-fiil ekidir?", a: ["-me","-arak","-an","-mak"], c: 2},
                {q: "'Koşarak geldi' türü?", a: ["İsim-fiil","Sıfat-fiil","Zarf-fiil","Zamir"], c: 2},
                {q: "Fiilimsiler ne alamazlar?", a: ["Olumsuzluk eki","Fiil çekim eki","İsim eki","Türetme eki"], c: 1},
                {q: "'-ecek' hangisinde sıfat-fiildir?", a: ["O gelecek","Gelecek hafta","Bunu sevecek","Bize gelecek"], c: 1}
            ],
            'Sözcükte Anlam': [
                {q: "Hangi kelime mecazdır: 'Ağır sözleri beni kırdı.'", a: ["Sözleri","Beni","Ağır","Kırdı"], c: 2},
                {q: "Yol-Yöntem arasındaki ilişki?", a: ["Zıt","Eş Anlam","Sesteş","İlgisiz"], c: 1},
                {q: "Hangi kelime terimdir?", a: ["Saha","Gol","Top","Kaleci"], c: 1}
            ],
            'Cümlede Anlam': [
                {q: "Hangisi özneldir?", a: ["Ankara başkenttir.","Kitap 200 sayfadır.","En güzel renk mordur.","Hava bugün 20 derece."], c: 2},
                {q: "Hangisi neden-sonuç cümlesidir?", a: ["Geldiği için mutlu.","Okursa kazanır.","Gülmek için baktı.","Ali geldi."], c: 0}
            ]
        },
        'Fen Bilimleri': {
            'Mevsimler ve İklim': [
                {q: "21 Haziran'da Güneş nereye dik gelir?", a: ["Ekvator","Oğlak","Yengeç","Kutuplar"], c: 2},
                {q: "İklimi inceleyen bilim dalı?", a: ["Meteoroloji","Klimatoloji","Biyoloji","Jeoloji"], c: 1},
                {q: "Hangi tarih ekinokstur?", a: ["21 Haziran","21 Mart","21 Aralık","15 Temmuz"], c: 1},
                {q: "Rüzgar hangi basınçtan hangisine eser?", a: ["Alçak->Yüksek","Yüksek->Alçak","Sıcak->Soğuk","Nemli->Kuru"], c: 1},
                {q: "Eksen eğikliği kaç derecedir?", a: ["23°27'","33°27'","21°","45°"], c: 0}
            ],
            'DNA ve Genetik Kod': [
                {q: "DNA'nın görev birimi?", a: ["Nükleotit","Gen","Kromozom","Hücre"], c: 1},
                {q: "DNA'nın yapı birimi?", a: ["Gen","Nükleotit","Sitozin","Şeker"], c: 1},
                {q: "Adenin karşısına ne gelir?", a: ["Guanin","Sitozin","Timin","Urasil"], c: 2},
                {q: "Kromozom sayısı hangisi için sabittir?", a: ["Aynı tür","Aynı yaş","Aynı kilo","Aynı boy"], c: 0}
            ]
        },
        'İnkılap Tarihi': {
            'Bir Kahraman Doğuyor': [
                {q: "Atatürk'ün doğduğu yer?", a: ["Selanik","Manastır","Ankara","İstanbul"], c: 0},
                {q: "Atatürk'ün gittiği ilk okul?", a: ["Şemsi Efendi","Mahalle Mektebi","Mülkiye İdadisi","Harbiye"], c: 1},
                {q: "M. Kemal'in ilk askeri başarısı?", a: ["Çanakkale","Trablusgarp","Sakarya","Dumlupınar"], c: 1},
                {q: "Fikir hayatını etkileyen şehir?", a: ["Manastır","Berlin","Londra","Viyana"], c: 0}
            ]
        },
        'Din Kültürü': {
            'Kader İnancı': [
                {q: "Allah'ın planlamasına ne denir?", a: ["Kaza","Kader","Ecel","Ömür"], c: 1},
                {q: "Gerekli tedbir sonrası güvenmek?", a: ["Kaza","Kader","Tevekkül","İhlas"], c: 2},
                {q: "İnsanın sınırlı iradesi?", a: ["Külli İrade","Cüz-i İrade","Sünnetullah","Ecel"], c: 1}
            ]
        }
    };

    function login() { if(!document.getElementById('user').value) return alert("İsim gir kral!"); document.getElementById('auth-box').classList.add('hidden'); document.getElementById('sidebar').classList.remove('hidden'); showUnits(); }
    function showUnits() { document.getElementById('result-box').classList.add('hidden'); document.getElementById('quiz-box').classList.add('hidden'); document.getElementById('unit-box').classList.remove('hidden'); }

    function loadLesson(lesson, el) {
        curLesson = lesson;
        document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active'));
        el.classList.add('active');
        document.getElementById('title').innerText = lesson + " Üniteleri";
        const area = document.getElementById('units'); area.innerHTML = "";
        if(db[lesson]) {
            Object.keys(db[lesson]).forEach(u => {
                const btn = document.createElement('div'); btn.className = "option"; btn.style.textAlign = "center";
                btn.innerText = u; btn.onclick = () => startQuiz(u); area.appendChild(btn);
            });
        }
        showUnits();
    }

    function startQuiz(topic) {
        curTopic = topic; curIdx = 0; stats = { d: 0, y: 0 };
        document.getElementById('unit-box').classList.add('hidden');
        document.getElementById('quiz-box').classList.remove('hidden');
        document.getElementById('cur-topic-name').innerText = topic;
        render();
    }

    function render() {
        const questions = db[curLesson][curTopic];
        const q = questions[curIdx];
        document.getElementById('q-text').innerText = q.q;
        document.getElementById('q-count').innerText = (curIdx+1) + " / " + questions.length;
        document.getElementById('bar').style.width = ((curIdx+1)/questions.length * 100) + "%";
        const area = document.getElementById('opts'); area.innerHTML = "";
        q.a.forEach((o, i) => {
            const d = document.createElement('div'); d.className = "option"; d.innerText = o;
            d.onclick = () => {
                document.querySelectorAll('.option').forEach(opt => opt.style.pointerEvents = "none");
                if(i === q.c) { d.classList.add('correct'); stats.d++; } 
                else { d.classList.add('wrong'); document.querySelectorAll('.option')[q.c].classList.add('correct'); stats.y++; }
                setTimeout(() => { curIdx++; if(curIdx < questions.length) render(); else finish(); }, 1000);
            };
            area.appendChild(d);
        });
    }

    function finish() {
        document.getElementById('quiz-box').classList.add('hidden');
        document.getElementById('result-box').classList.remove('hidden');
        const net = (stats.d - (stats.y / 3)).toFixed(2);
        document.getElementById('res-d').innerText = stats.d;
        document.getElementById('res-y').innerText = stats.y;
        document.getElementById('res-n').innerText = net;
        const msg = document.getElementById('final-msg');
        if(net >= (db[curLesson][curTopic].length * 0.75)) {
            msg.innerText = "HELAL SANA GENCO! Bu iş bitmiş, sen artık bir LGS canavarısın! 🔥";
            msg.style.backgroundColor = "rgba(0, 184, 148, 0.1)"; msg.style.borderColor = "var(--success)";
        } else {
            msg.innerText = "Kendini az geliştirirsen mükemmel ötesisin! Pes etmek yok, tekrar dene. 💪";
            msg.style.backgroundColor = "rgba(241, 196, 15, 0.1)"; msg.style.borderColor = "var(--warning)";
        }
    }
</script>
</body>
</html>
