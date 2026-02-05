<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Infinity | Crafted by Samsad Khan</title>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Dancing+Script:wght@600&family=Lora:ital,wght@0,400;1,500&family=Montserrat:wght@100;300;500&display=swap" rel="stylesheet">
    <style>
        :root { --dark: #050505; --gold: #c5a059; --glass: rgba(255, 255, 255, 0.02); }
        * { box-sizing: border-box; }
        body, html { margin: 0; padding: 0; background: var(--dark); color: #fff; font-family: 'Montserrat', sans-serif; scroll-behavior: smooth; overflow-x: hidden; }
        
        #bg { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1; background: radial-gradient(circle at center, #1a140a 0%, #030303 100%); }

        /* --- ROYAL ENTRANCE SECTION --- */
        .entrance-wrapper { height: 100vh; display: flex; justify-content: center; align-items: center; perspective: 1000px; }
        .royal-card { 
            background: rgba(15, 15, 15, 0.95); backdrop-filter: blur(40px); padding: 60px 30px; 
            width: 90%; max-width: 480px; border: 1px solid rgba(197, 160, 89, 0.3); 
            text-align: center; position: relative; box-shadow: 0 40px 100px rgba(0,0,0,0.8);
            animation: cardFloat 5s infinite ease-in-out;
        }
        @keyframes cardFloat { 0%, 100% { transform: translateY(0) rotateX(1deg); } 50% { transform: translateY(-10px) rotateX(-1deg); } }
        
        .title-gold { font-family: 'Cinzel', serif; font-size: 0.7rem; letter-spacing: 10px; color: var(--gold); margin-bottom: 40px; display: block; }
        .input-box { position: relative; margin-bottom: 35px; }
        .input-box label { display: block; font-size: 0.55rem; letter-spacing: 3px; color: var(--gold); text-transform: uppercase; margin-bottom: 8px; opacity: 0.7; }
        .input-box input { background: transparent; border: none; border-bottom: 1px solid rgba(197, 160, 89, 0.2); color: #fff; width: 100%; padding: 10px; font-size: 1.1rem; font-family: 'Lora', serif; text-align: center; outline: none; transition: 0.5s; }
        .input-box input:focus { border-bottom: 1px solid var(--gold); letter-spacing: 2px; }

        .btn-gold { background: transparent; border: 1px solid var(--gold); color: var(--gold); padding: 15px 35px; font-family: 'Cinzel'; letter-spacing: 5px; font-size: 0.7rem; cursor: pointer; transition: 0.5s; }
        .btn-gold:hover { background: var(--gold); color: #000; box-shadow: 0 0 30px rgba(197, 160, 89, 0.3); }

        /* --- MULTI-SHARE DRAWER --- */
        #shareZone { display: none; margin-top: 30px; animation: slideUp 0.8s ease; border-top: 1px solid rgba(255,255,255,0.1); padding-top: 25px; }
        @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .share-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 15px; }
        .share-btn { 
            background: rgba(255,255,255,0.03); border: 1px solid rgba(197, 160, 89, 0.15); color: #fff; 
            padding: 10px 5px; font-size: 0.55rem; letter-spacing: 1px; cursor: pointer; border-radius: 4px; 
            transition: 0.3s; text-decoration: none; display: flex; flex-direction: column; align-items: center; 
        }
        .share-btn:hover { background: var(--gold); color: #000; border-color: var(--gold); }
        .share-btn span { font-size: 1rem; margin-bottom: 4px; display: block; }

        /* --- JOURNAL CONTENT --- */
        #journal { display: none; opacity: 0; transition: 2s; }
        .hero { height: 100vh; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; }
        .names { font-family: 'Dancing Script', cursive; font-size: 5rem; color: var(--gold); margin: 0; text-shadow: 0 0 20px rgba(197, 160, 89, 0.3); }
        
        .love-card { max-width: 550px; margin: 0 auto 150px auto; padding: 50px 30px; border-left: 1px solid var(--gold); background: rgba(255, 255, 255, 0.01); opacity: 0; transform: translateY(50px); transition: 1.5s; }
        .love-card.active { opacity: 1; transform: translateY(0); }
        .chapter-tag { font-family: 'Cinzel', serif; font-size: 0.55rem; color: var(--gold); letter-spacing: 5px; margin-bottom: 20px; display: block; }
        .poetry { font-family: 'Lora', serif; font-size: 1.6rem; line-height: 2.3; font-style: italic; color: #f0f0f0; }

        /* --- SAMSAD KHAN SPECIAL FOOTER --- */
        .premium-footer { margin-top: 100px; padding: 100px 20px; text-align: center; background: linear-gradient(to top, rgba(197, 160, 89, 0.05), transparent); border-top: 1px solid rgba(197, 160, 89, 0.1); }
        .crafted-msg { font-family: 'Lora', serif; font-style: italic; font-size: 0.9rem; color: #aaa; line-height: 1.8; max-width: 450px; margin: 0 auto 35px auto; }
        .samsad-name { font-family: 'Cinzel', serif; font-size: 1.5rem; color: var(--gold); font-weight: 700; letter-spacing: 6px; text-shadow: 0 0 15px rgba(197, 160, 89, 0.4); }
        .auth-badge { font-size: 0.55rem; letter-spacing: 3px; color: #666; display: block; margin-top: 10px; text-transform: uppercase; }
        .copyright { font-size: 0.5rem; color: #333; margin-top: 50px; letter-spacing: 3px; }
    </style>
</head>
<body>

<div id="bg"></div>

<div class="entrance-wrapper" id="setup">
    <div class="royal-card">
        <span class="title-gold">THE PRIVATE ARCHIVE</span>
        <div class="input-box">
            <label>Master of Ceremony</label>
            <input type="text" id="bfName" placeholder="Your Name">
        </div>
        <div class="input-box">
            <label>The Muse</label>
            <input type="text" id="gfName" placeholder="Her Name">
        </div>
        
        <button class="btn-gold" id="genBtn" onclick="generateLink()">GENERATE MAGIC</button>

        <div id="shareZone">
            <p style="font-size: 0.5rem; color: var(--gold); letter-spacing: 4px; margin-bottom: 15px;">SELECT SHARE PLATFORM</p>
            <div class="share-grid">
                <a href="#" class="share-btn" onclick="share('wa')"><span>💬</span>WhatsApp</a>
                <a href="#" class="share-btn" onclick="share('tg')"><span>✈️</span>Telegram</a>
                <a href="#" class="share-btn" onclick="share('ig')"><span>📸</span>Instagram</a>
                <a href="#" class="share-btn" onclick="share('sn')"><span>👻</span>Snapchat</a>
                <a href="#" class="share-btn" onclick="share('ml')"><span>📧</span>Email</a>
                <a href="#" class="share-btn" onclick="share('sms')"><span>📱</span>SMS</a>
            </div>
            <p style="font-size: 0.45rem; color: #555; margin-top: 20px;">*Instagram & Snap will copy link to clipboard</p>
        </div>
    </div>
</div>

<div id="journal">
    <div class="hero">
        <h1 class="names" id="displayNames">Names</h1>
        <p style="letter-spacing: 12px; color: #444; font-size: 0.6rem; margin-top: 20px;">A SAMSAD KHAN PRODUCTION</p>
    </div>

    <div class="love-card">
        <span class="chapter-tag">CHAPTER I: SUKOON</span>
        <div class="poetry">"तुम्हारी एक मुस्कुराहट मेरे अंधेरे जहाँ में उजाला कर देती है, <br> तुम वो सुकून हो जिसे मैं हर दुआ में माँगता हूँ।"</div>
    </div>
    
    <div class="love-card">
        <span class="chapter-tag">CHAPTER II: KHYAL</span>
        <div class="poetry">"हजारों उलझनों के बीच, तुम्हारा ख्याल ही मेरे <br> मुस्कुराने की इकलौती वजह है।"</div>
    </div>

    <div class="love-card">
        <span class="chapter-tag">CHAPTER III: JAHAN</span>
        <div class="poetry">"लोग खूबसूरती ढूंढते हैं, <br> मैंने तुममें अपना पूरा जहाँ ढूंढ लिया है।"</div>
    </div>

    <div class="love-card" style="border: 1px solid var(--gold);">
        <span class="chapter-tag">THE ETERNAL VOW</span>
        <div class="poetry">"वक़्त बदलेगा, मौसम बदलेंगे, <br> मगर इन आँखों में तुम्हारी अहमियत कभी नहीं बदलेगी।" <br><br> 💍 ❤️</div>
    </div>

    <footer>
        <div class="premium-footer">
            <div class="crafted-msg">
                "Har ek line ko dil se code kiya hai, har ek ehsaas ko mehnat se piroya hai... <br> Taaki aapka ye pal hamesha ke liye yaadgar ban jaye."
            </div>
            <div class="dev-info">
                <span class="samsad-name">SAMSAD KHAN</span>
                <span class="auth-badge">Original Creator & Developer</span>
            </div>
            <p class="copyright">ALL RIGHTS RESERVED &copy; 2026 • HANDCRAFTED WITH SOUL</p>
        </div>
    </footer>
</div>

<script>
    // URL Check (GF Entry)
    window.onload = function() {
        const p = new URLSearchParams(window.location.search);
        if(p.get('from')) revealMagic(p.get('from'), p.get('to'));
    };

    function generateLink() {
        const bf = document.getElementById('bfName').value;
        const gf = document.getElementById('gfName').value;
        if(!bf || !gf) return alert("Bhai, dono naam fill kijiye!");
        document.getElementById('genBtn').style.display = 'none';
        document.getElementById('shareZone').style.display = 'block';
    }

    function share(p) {
        const bf = document.getElementById('bfName').value;
        const gf = document.getElementById('gfName').value;
        const url = window.location.href.split('?')[0] + `?from=${encodeURIComponent(bf)}&to=${encodeURIComponent(gf)}`;
        const msg = `Suno ${gf}, maine tumhare liye kuch bohot special banaya hai... Ise dekho: ${url}`;

        if(p === 'wa') window.open(`https://api.whatsapp.com/send?text=${encodeURIComponent(msg)}`);
        else if(p === 'tg') window.open(`https://t.me/share/url?url=${encodeURIComponent(url)}&text=${encodeURIComponent(msg)}`);
        else if(p === 'ml') window.open(`mailto:?subject=A Special Message&body=${encodeURIComponent(msg)}`);
        else if(p === 'sms') window.open(`sms:?body=${encodeURIComponent(msg)}`);
        else {
            navigator.clipboard.writeText(msg);
            alert("Link Clipboard par copy ho gaya hai! Ab aap Instagram/Snapchat par paste kar sakte hain.");
        }
    }

    function revealMagic(bf, gf) {
        document.getElementById('setup').style.display = 'none';
        document.getElementById('displayNames').innerText = `${bf} & ${gf}`;
        const journal = document.getElementById('journal');
        journal.style.display = 'block';
        setTimeout(() => { journal.style.opacity = '1'; checkScroll(); }, 100);
    }

    window.addEventListener('scroll', checkScroll);
    function checkScroll() {
        document.querySelectorAll('.love-card').forEach(card => {
            if(card.getBoundingClientRect().top < window.innerHeight - 100) card.classList.add('active');
        });
    }
</script>
</body>
</html>
