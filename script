let ys = null; // Переменная для SDK
let gameState = 'MENU';
let controlType = 'pc';
let isMuted = false;
let enemies = [];
let particles = [];

const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const container = document.getElementById('game-container');

// --- 1. ИНИЦИАЛИЗАЦИЯ SDK ЯНДЕКСА ---
YaGames.init().then(sdk => {
    ys = sdk;
    console.log("SDK загружен");
    ys.adv.showFullscreenAdv(); // Показываем рекламу при входе
}).catch(err => console.error("Ошибка SDK:", err));

// --- 2. ГЕНЕРАЦИЯ ЗВУКОВ ---
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
function playSfx(freq, type = 'square', duration = 0.1) {
    if (isMuted) return;
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    osc.frequency.exponentialRampToValueAtTime(10, audioCtx.currentTime + duration);
    gain.gain.setValueAtTime(0.05, audioCtx.currentTime);
    gain.connect(audioCtx.destination);
    osc.connect(gain);
    osc.start();
    osc.stop(audioCtx.currentTime + duration);
}

// --- 3. УПРАВЛЕНИЕ ---
function setControl(type) {
    controlType = type;
    document.querySelectorAll('.control-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(`ctrl-${type}`).classList.add('active');
    
    const tips = {
        pc: "МЫШЬ: ЛКМ — стрельба. [F] — экран.",
        mobile: "ТАП: Нажимай по роботам пальцем!",
        console: "ГЕЙМПАД: Стик — прицел, Кнопка А — огонь!"
    };
    document.getElementById('instruction-text').innerText = tips[type];
}

// Механика стрельбы и попадания
canvas.addEventListener('mousedown', (e) => {
    if (gameState !== 'PLAY') return;
    const rect = canvas.getBoundingClientRect();
    const clickX = e.clientX - rect.left;
    const clickY = e.clientY - rect.top;

    playSfx(440, 'square', 0.05); // Звук выстрела
    
    enemies = enemies.filter(en => {
        const dist = Math.hypot(en.x + 25 - clickX, en.y + 15 - clickY);
        if (dist < 45) { // Попадание!
            playSfx(100, 'sawtooth', 0.3); // Звук взрыва
            createExplosion(en.x + 25, en.y + 15);
            container.classList.add('shake');
            setTimeout(() => container.classList.remove('shake'), 150);
            return false;
        }
        return true;
    });
});

// Эффект взрыва (частицы)
function createExplosion(x, y) {
    for (let i = 0; i < 12; i++) {
        particles.push({
            x, y,
            vx: (Math.random() - 0.5) * 12,
            vy: (Math.random() - 0.5) * 12,
            life: 1.0,
            color: Math.random() > 0.5 ? '#00f2ff' : '#ff00ff'
        });
    }
}

// --- 4. ОСНОВНОЙ ЦИКЛ ОБНОВЛЕНИЯ И ОТРИСОВКИ ---
function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    if (gameState === 'PLAY') {
        // Отрисовка "неоновых грядок"
        ctx.fillStyle = '#1a1a2e';
        ctx.fillRect(0, canvas.height - 60, canvas.width, 60);
        ctx.strokeStyle = '#00f2ff';
        ctx.strokeRect(0, canvas.height - 60, canvas.width, 2);

        // Появление и движение врагов
        if (Math.random() < 0.015) {
            enemies.push({ x: canvas.width, y: canvas.height - 110, s: 2 + Math.random() * 2 });
        }
        
        enemies.forEach(en => {
            en.x -= en.s;
            // Мультяшный робот
            ctx.fillStyle = '#333'; ctx.fillRect(en.x, en.y, 50, 35);
            ctx.fillStyle = '#00f2ff'; ctx.fillRect(en.x + 35, en.y + 5, 10, 10);
            ctx.shadowBlur = 10; ctx.shadowColor = '#00f2ff';
            ctx.strokeRect(en.x, en.y, 50, 35); ctx.shadowBlur = 0;
        });

        // Частицы
        particles.forEach(p => {
            p.x += p.vx; p.y += p.vy; p.life -= 0.02;
            ctx.globalAlpha = p.life; ctx.fillStyle = p.color;
            ctx.fillRect(p.x, p.y, 4, 4);
        });
        ctx.globalAlpha = 1;
        particles = particles.filter(p => p.life > 0);

        // Проигрыш (если робот дошел до края)
        if (enemies.some(en => en.x < 0)) {
            gameState = 'MENU';
            enemies = [];
            document.getElementById('main-menu').classList.remove('hidden');
            if (ys) ys.adv.showFullscreenAdv(); // Реклама после проигрыша
        }
    }

    requestAnimationFrame(draw);
}

// --- 5. ОБРАБОТЧИКИ КНОПОК ---
document.getElementById('btn-start').onclick = () => {
    document.getElementById('main-menu').classList.add('hidden');
    gameState = 'PLAY';
};
document.getElementById('btn-how').onclick = () => document.getElementById('instruction-modal').classList.remove('hidden');
document.getElementById('btn-close-how').onclick = () => document.getElementById('instruction-modal').classList.add('hidden');
document.getElementById('btn-mute').onclick = (e) => {
    isMuted = !isMuted;
    e.target.innerText = isMuted ? '🔇' : '🎵';
};
document.getElementById('btn-fullscreen').onclick = () => {
    if (!document.fullscreenElement) container.requestFullscreen();
    else document.exitFullscreen();
};

window.onresize = () => {
    canvas.width = container.clientWidth;
    canvas.height = container.clientHeight;
};

// Запуск
window.onresize();
setControl('pc');
draw();
