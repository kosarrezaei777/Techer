<meta name='viewport' content='width=device-width, initial-scale=1'/><!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>قطار الفبا - سرکار خانم کوثر رضایی</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body { height: 100%; }
  body {
    font-family: 'Vazirmatn', 'Segoe UI', Tahoma, sans-serif;
    background: linear-gradient(135deg, #FEF3C7, #DBEAFE, #FCE7F3);
    display: flex; align-items: center; justify-content: center;
    min-height: 100vh; overflow: hidden; padding: 10px;
    user-select: none; -webkit-user-select: none;
    -webkit-tap-highlight-color: transparent;
  }
  .screen {
    display: none; flex-direction: column; align-items: center;
    width: min(900px, 100%); height: min(700px, 100vh);
    background: rgba(255,255,255,0.95);
    border-radius: 32px; padding: 24px; text-align: center;
    box-shadow: 0 20px 60px rgba(0,0,0,0.15);
    position: relative; overflow: hidden;
  }
  .screen.active { display: flex; }

  /* ---------- Welcome ---------- */
  .teacher-badge {
    position: absolute; top: 18px; right: 18px;
    background: linear-gradient(90deg, #F472B6, #FB7185);
    color: #fff; padding: 8px 16px; border-radius: 20px;
    font-size: 0.9rem; font-weight: bold;
    box-shadow: 0 4px 12px rgba(251,113,133,0.4);
  }
  .train-emoji {
    font-size: 5rem; margin: 18px 0 8px;
    animation: chug 1.5s infinite;
  }
  @keyframes chug {
    0%, 100% { transform: translateY(0) rotate(-2deg); }
    50% { transform: translateY(-8px) rotate(2deg); }
  }
  h1 {
    font-size: 2.4rem; color: #1E40AF; margin-bottom: 6px;
    text-shadow: 2px 2px 0 #DBEAFE;
  }
  .subtitle { font-size: 1.05rem; color: #6B7280; margin-bottom: 18px; }
  input[type="text"] {
    font-family: inherit; font-size: 1.3rem; padding: 14px 20px;
    border: 3px solid #93C5FD; border-radius: 20px;
    width: 80%; max-width: 320px; text-align: center;
    outline: none; margin: 8px 0; background: #fff;
    transition: border 0.3s, box-shadow 0.3s;
  }
  input[type="text"]:focus {
    border-color: #3B82F6; box-shadow: 0 0 0 4px rgba(59,130,246,0.15);
  }
  .big-btn {
    font-family: inherit; font-size: 1.25rem; font-weight: bold;
    background: linear-gradient(135deg, #22C55E, #16A34A);
    color: #fff; border: none; padding: 16px 42px;
    border-radius: 24px; cursor: pointer;
    box-shadow: 0 8px 0 #15803D, 0 12px 20px rgba(0,0,0,0.15);
    transition: all 0.1s; margin-top: 12px;
  }
  .big-btn:active {
    transform: translateY(6px);
    box-shadow: 0 2px 0 #15803D, 0 4px 10px rgba(0,0,0,0.15);
  }
  .big-btn:disabled { opacity: 0.4; cursor: not-allowed; }
  .footer-note {
    font-size: 0.82rem; color: #9CA3AF;
    margin-top: auto; padding-top: 14px;
  }

  /* ---------- Game ---------- */
  .restart-btn {
    position: absolute; top: 18px; left: 18px;
    background: #FDE68A; border: 2px solid #F59E0B;
    border-radius: 12px; padding: 6px 12px;
    font-family: inherit; font-size: 0.85rem;
    font-weight: bold; color: #92400E; cursor: pointer;
  }
  .hud {
    display: flex; justify-content: space-between; align-items: center;
    width: 100%; padding: 10px 16px;
    background: #FEF9C3; border-radius: 20px; margin-bottom: 10px;
    font-size: 0.95rem; font-weight: bold; color: #1E40AF;
    flex-shrink: 0;
  }
  .hud > div { display: flex; align-items: center; gap: 5px; }
  .hud .stars { color: #F59E0B; }

  .prompt {
    font-size: 1.6rem; font-weight: bold; color: #1E3A8A;
    margin: 8px 0 6px; min-height: 52px;
    display: flex; align-items: center; justify-content: center;
    gap: 8px; flex-wrap: wrap; flex-shrink: 0;
  }
  .prompt .letter {
    display: inline-block; font-size: 2.6rem;
    padding: 0 12px; border-radius: 12px;
    animation: pulse 1.2s infinite;
    font-family: 'Comic Sans MS', sans-serif;
  }
  .prompt .letter.I { color: #3B82F6; background: #DBEAFE; }
  .prompt .letter.J { color: #22C55E; background: #DCFCE7; }
  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.12); }
  }
  .sound-btn {
    background: #FDE68A; border: 2px solid #F59E0B;
    border-radius: 50%; width: 46px; height: 46px;
    font-size: 1.3rem; cursor: pointer;
    display: inline-flex; align-items: center; justify-content: center;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    transition: transform 0.1s;
  }
  .sound-btn:active { transform: scale(0.9); }

  .sound-hint {
    font-size: 1rem; color: #6B7280;
    background: #F3F4F6; padding: 8px 16px; border-radius: 16px;
    margin-bottom: 10px; flex-shrink: 0;
    font-weight: bold;
  }
  .sound-hint b { color: #1E40AF; font-family: 'Comic Sans MS', sans-serif; }

  .cards {
    display: flex; justify-content: center; align-items: center;
    gap: 14px; flex: 1; width: 100%;
    flex-wrap: wrap; min-height: 190px;
  }
  .card {
    width: 140px; height: 180px; background: #fff;
    border-radius: 24px; display: flex;
    align-items: center; justify-content: center;
    font-size: 5rem; font-weight: bold;
    cursor: pointer; border: 4px solid #E5E7EB;
    font-family: 'Comic Sans MS', sans-serif;
    box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;
  }
  .card:hover { transform: translateY(-8px) scale(1.05); border-color: #FBBF24; }
  .card:active { transform: scale(0.95); }
  .card.I { color: #3B82F6; }
  .card.J { color: #22C55E; }
  .card.other { color: #6B7280; }
  .card.correct {
    animation: bounce 0.6s;
    border-color: #22C55E; box-shadow: 0 0 30px #22C55E;
    background: #DCFCE7; color: #16A34A;
  }
  .card.wrong {
    animation: shake 0.4s;
    border-color: #EF4444; background: #FEE2E2;
  }
  .card.hint { animation: glow 1s infinite; }
  @keyframes bounce {
    0%, 100% { transform: translateY(0) scale(1); }
    30% { transform: translateY(-24px) scale(1.15); }
    60% { transform: translateY(-12px) scale(1.1); }
  }
  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-10px); }
    75% { transform: translateX(10px); }
  }
  @keyframes glow {
    0%, 100% { box-shadow: 0 8px 20px rgba(0,0,0,0.1); }
    50% { box-shadow: 0 0 30px #FBBF24, 0 0 50px #FBBF24; border-color: #FBBF24; }
  }

  .feedback {
    font-size: 1.15rem; font-weight: bold;
    min-height: 34px; margin-top: 6px;
    color: #F59E0B; flex-shrink: 0;
  }
  .feedback.happy { color: #16A34A; }

  /* ---------- Reward ---------- */
  .reward-title {
    font-size: 2.2rem; color: #F59E0B; margin: 8px 0;
    animation: pulse 1.2s infinite;
  }
  .certificate {
    background: linear-gradient(135deg, #FEF3C7, #FDE68A);
    border: 6px double #D97706; border-radius: 24px;
    padding: 18px 22px; margin: 10px auto;
    max-width: 520px; width: 92%; flex: 1;
    display: flex; flex-direction: column;
    justify-content: center; align-items: center;
    gap: 6px; overflow-y: auto;
  }
  .cert-title { font-size: 1.15rem; color: #78350F; font-weight: bold; }
  .cert-name {
    font-size: 1.9rem; font-weight: bold; color: #92400E;
    margin: 4px 0; padding: 4px 16px;
    background: rgba(255,255,255,0.6); border-radius: 12px;
  }
  .cert-msg { font-size: 1rem; color: #78350F; }
  .cert-stars {
    font-size: 1.7rem; margin: 4px 0; letter-spacing: 2px;
  }
  .cert-teacher {
    font-size: 1rem; color: #92400E; margin-top: 6px;
    background: rgba(255,255,255,0.6);
    padding: 6px 16px; border-radius: 12px; font-weight: bold;
  }

  .confetti {
    position: fixed; top: -20px; width: 12px; height: 12px;
    border-radius: 50%; z-index: 100;
    pointer-events: none;
    animation: fall 3s linear forwards;
  }
  @keyframes fall {
    to { transform: translateY(110vh) rotate(720deg); opacity: 0; }
  }

  @media (max-width: 600px) {
    h1 { font-size: 1.8rem; }
    .card { width: 90px; height: 120px; font-size: 3rem; border-width: 3px; }
    .cards { gap: 10px; }
    .prompt { font-size: 1.25rem; }
    .prompt .letter { font-size: 2rem; }
    .hud { font-size: 0.8rem; padding: 8px 12px; }
    .teacher-badge { font-size: 0.78rem; padding: 6px 12px; }
    .big-btn { font-size: 1.05rem; padding: 14px 32px; }
    .sound-btn { width: 40px; height: 40px; font-size: 1.1rem; }
    .sound-hint { font-size: 0.85rem; padding: 6px 12px; }
  }
</style>
</head>
<body>

<!-- ===== Welcome ===== -->
<div class="screen active" id="screen-welcome">
  <div class="teacher-badge">👩‍🏫 معلم: سرکار خانم کوثر رضایی</div>
  <div class="train-emoji">🚂</div>
  <h1>قطار الفبا</h1>
  <p class="subtitle">بیا با هم حروف A تا J رو یاد بگیریم!</p>
  <input type="text" id="nameInput" placeholder="اسمت رو بنویس..." maxlength="20" autocomplete="off">
  <button class="big-btn" id="startBtn" disabled>شروع بازی! 🎮</button>
  <p class="footer-note">آموزش فونیکس A تا J · مخصوص پیش‌دبستانی · خانم رضایی</p>
</div>

<!-- ===== Game ===== -->
<div class="screen" id="screen-game">
  <button class="restart-btn" id="restartBtn">🔄 از اول</button>
  <div class="hud">
    <div>👤 <span id="hudName"></span></div>
    <div>مرحله <span id="hudRound">1</span>/<span id="hudTotal">12</span></div>
    <div class="stars">⭐ <span id="hudStars">0</span></div>
  </div>
  <div class="prompt" id="prompt"></div>
  <div class="sound-hint" id="soundHint"></div>
  <div class="cards" id="cards"></div>
  <div class="feedback" id="feedback"></div>
</div>

<!-- ===== Reward ===== -->
<div class="screen" id="screen-reward">
  <div class="reward-title">🎉 آفرین! 🎉</div>
  <div class="certificate">
    <div class="cert-title">🏆 گواهی پایان بازی 🏆</div>
    <div class="cert-name" id="certName"></div>
    <div class="cert-msg">با موفقیت حروف A تا J رو یاد گرفتی!</div>
    <div class="cert-stars" id="certStars"></div>
    <div class="cert-teacher">👩‍🏫 معلم: خانم رضایی</div>
  </div>
  <button class="big-btn" id="againBtn">دوباره بازی! 🔄</button>
</div>

<script>
// ================= Letter Data (A–J) =================
// sound = تلفظ تقریبی صدا برای TTS؛ word = واژه نمونه
const LETTER_DATA = {
  A: { sound: 'ah',  word: 'apple',  soundFa: 'اَ' },
  B: { sound: 'buh', word: 'ball',   soundFa: 'ب' },
  C: { sound: 'kuh', word: 'cat',    soundFa: 'ک' },
  D: { sound: 'duh', word: 'dog',    soundFa: 'د' },
  E: { sound: 'eh',  word: 'egg',    soundFa: 'اِ' },
  F: { sound: 'fuh', word: 'fish',   soundFa: 'ف' },
  G: { sound: 'guh', word: 'goat',   soundFa: 'گ' },
  H: { sound: 'huh', word: 'hat',    soundFa: 'ه' },
  I: { sound: 'ih',  word: 'igloo',  soundFa: 'ای کوتاه' },
  J: { sound: 'juh', word: 'jam',    soundFa: 'ج' },
};

// ================= Rounds (12 مرحله) =================
// I و J دو بار تکرار می‌شوند؛ بقیه حروف A–J یک بار مرور می‌شوند
const ROUNDS = [
  { target: 'I', cards: ['I', 'B', 'C'] },
  { target: 'J', cards: ['J', 'D', 'E'] },
  { target: 'A', cards: ['A', 'F', 'G'] },
  { target: 'B', cards: ['H', 'B', 'I'] },
  { target: 'C', cards: ['J', 'C', 'A'] },
  { target: 'D', cards: ['D', 'E', 'F'] },
  { target: 'I', cards: ['G', 'I', 'H'] },
  { target: 'J', cards: ['J', 'A', 'B'] },
  { target: 'E', cards: ['C', 'E', 'D'] },
  { target: 'F', cards: ['F', 'G', 'H'] },
  { target: 'G', cards: ['I', 'J', 'G'] },
  { target: 'H', cards: ['H', 'A', 'B'] },
];

const state = {
  name: '',
  round: 0,
  stars: 0,
  locked: false,
  currentRound: null,
};

// ================= Audio =================
let audioCtx = null;
function ensureAudio() {
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    if (audioCtx.state === 'suspended') audioCtx.resume();
  } catch (e) {}
}
function playTone(freq, dur, type = 'sine', vol = 0.25) {
  if (!audioCtx) return;
  try {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.value = freq;
    gain.gain.setValueAtTime(vol, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start();
    osc.stop(audioCtx.currentTime + dur);
  } catch (e) {}
}
function playCorrect() {
  ensureAudio();
  playTone(523.25, 0.15, 'sine', 0.3);
  setTimeout(() => playTone(659.25, 0.15, 'sine', 0.3), 100);
  setTimeout(() => playTone(783.99, 0.3, 'sine', 0.3), 200);
}
function playWrong() {
  ensureAudio();
  playTone(220, 0.25, 'sawtooth', 0.15);
}
function playFanfare() {
  ensureAudio();
  [523.25, 659.25, 783.99, 1046.5].forEach((f, i) =>
    setTimeout(() => playTone(f, 0.35, 'sine', 0.3), i * 150)
  );
}
function playTrain() {
  ensureAudio();
  [200, 220, 200, 220].forEach((f, i) =>
    setTimeout(() => playTone(f, 0.1, 'sawtooth', 0.15), i * 150)
  );
}

// ================= Speech =================
function speak(text, lang = 'en-US', rate = 0.85) {
  if (!('speechSynthesis' in window)) return;
  try {
    speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(text);
    u.lang = lang;
    u.rate = rate;
    u.pitch = 1.15;
    u.volume = 1;
    speechSynthesis.speak(u);
  } catch (e) {}
}

// جمله کامل برای هر حرف: نام حرف + صدا + واژه
function roundSpeech(letter) {
  const d = LETTER_DATA[letter];
  if (letter === 'I') {
    return `Find the letter I. I says ih. Igloo. Insect.`;
  }
  if (letter === 'J') {
    return `Find the letter J. J says juh. Jam. Jump.`;
  }
  return `Find the letter ${letter}. ${letter} says ${d.sound}. ${d.word}.`;
}

// جمله تشویق با تکرار صدا
function praiseSpeech(letter) {
  const d = LETTER_DATA[letter];
  if (letter === 'I') return `Great job! I says ih. Igloo.`;
  if (letter === 'J') return `Great job! J says juh. Jam.`;
  return `Great job! ${letter} says ${d.sound}. ${d.word}.`;
}

// ================= Helpers =================
function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}
function confetti() {
  const colors = ['#3B82F6', '#22C55E', '#F59E0B', '#EC4899', '#8B5CF6', '#FBBF24', '#EF4444'];
  for (let i = 0; i < 45; i++) {
    const el = document.createElement('div');
    el.className = 'confetti';
    el.style.left = Math.random() * 100 + 'vw';
    el.style.background = colors[Math.floor(Math.random() * colors.length)];
    el.style.animationDelay = Math.random() * 0.6 + 's';
    el.style.width = el.style.height = (Math.random() * 10 + 6) + 'px';
    if (Math.random() > 0.5) el.style.borderRadius = '0';
    document.body.appendChild(el);
    setTimeout(() => el.remove(), 3600);
  }
}

// ================= Welcome =================
const nameInput = document.getElementById('nameInput');
const startBtn = document.getElementById('startBtn');

nameInput.addEventListener('input', () => {
  startBtn.disabled = nameInput.value.trim().length === 0;
});
nameInput.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && !startBtn.disabled) startBtn.click();
});

startBtn.addEventListener('click', () => {
  ensureAudio();
  playTrain();
  state.name = nameInput.value.trim() || 'دوست خوب';
  state.round = 0;
  state.stars = 0;
  showScreen('screen-game');
  setTimeout(loadRound, 250);
});

// ================= Game =================
function loadRound() {
  state.locked = false;
  const r = state.currentRound = ROUNDS[state.round];
  const cards = shuffle(r.cards);
  const d = LETTER_DATA[r.target];

  document.getElementById('hudName').textContent = state.name;
  document.getElementById('hudRound').textContent = state.round + 1;
  document.getElementById('hudTotal').textContent = ROUNDS.length;
  document.getElementById('hudStars').textContent = state.stars;

  const promptEl = document.getElementById('prompt');
  promptEl.innerHTML = `
    <span>حرف</span>
    <span class="letter ${r.target === 'I' ? 'I' : r.target === 'J' ? 'J' : ''}" dir="ltr">${r.target}</span>
    <span>رو پیدا کن!</span>
    <button class="sound-btn" id="soundBtn" title="صدا را بشنو">🔊</button>
  `;
  document.getElementById('soundBtn').addEventListener('click', () => {
    ensureAudio();
    playTone(660, 0.12, 'sine', 0.2);
    setTimeout(() => speak(roundSpeech(r.target)), 150);
  });

  // نمایش راهنمای صدا زیر سؤال
  const hintEl = document.getElementById('soundHint');
  hintEl.innerHTML = `🔊 <b>${r.target}</b> says <b>${d.sound}</b> -- مثل <b>${d.word}</b>`;
  hintEl.dir = 'ltr';

  const cardsEl = document.getElementById('cards');
  cardsEl.innerHTML = '';
  cards.forEach(letter => {
    const card = document.createElement('div');
    card.className = 'card';
    card.classList.add(letter === 'I' ? 'I' : letter === 'J' ? 'J' : 'other');
    card.textContent = letter;
    card.dataset.letter = letter;
    card.addEventListener('click', () => onCardClick(card, letter));
    cardsEl.appendChild(card);
  });

  const fb = document.getElementById('feedback');
  fb.textContent = '';
  fb.classList.remove('happy');

  setTimeout(() => speak(roundSpeech(r.target)), 450);
}

function onCardClick(card, letter) {
  if (state.locked) return;
  const target = state.currentRound.target;
  const d = LETTER_DATA[target];
  const fb = document.getElementById('feedback');

  if (letter === target) {
    state.locked = true;
    card.classList.remove('hint');
    card.classList.add('correct');
    state.stars++;
    document.getElementById('hudStars').textContent = state.stars;

    fb.textContent = `🎉 آفرین! ${target} says ${d.sound}`;
    fb.classList.add('happy');

    playCorrect();
    confetti();
    setTimeout(() => speak(praiseSpeech(target)), 250);

    setTimeout(() => {
      state.round++;
      if (state.round >= ROUNDS.length) showReward();
      else loadRound();
    }, 2300);
  } else {
    card.classList.add('wrong');
    playWrong();
    fb.textContent = `🤔 دوباره تلاش کن! ${target} says ${d.sound}`;
    fb.classList.remove('happy');

    setTimeout(() => card.classList.remove('wrong'), 500);

    // راهنمایی ملایم بعد از یک اشتباه
    setTimeout(() => {
      if (state.locked) return;
      const correctCard = document.querySelector(`.card[data-letter="${target}"]`);
      if (correctCard) correctCard.classList.add('hint');
      speak(`${target} says ${d.sound}.`);
    }, 900);
  }
}

// ================= Reward =================
function showReward() {
  showScreen('screen-reward');
  document.getElementById('certName').textContent = state.name;
  document.getElementById('certStars').textContent = '⭐'.repeat(state.stars);

  playFanfare();
  setTimeout(confetti, 300);
  setTimeout(confetti, 800);
  speak("You did it! You are a superstar!");
}

document.getElementById('againBtn').addEventListener('click', () => {
  state.round = 0;
  state.stars = 0;
  showScreen('screen-game');
  setTimeout(loadRound, 250);
});

document.getElementById('restartBtn').addEventListener('click', () => {
  state.round = 0;
  state.stars = 0;
  showScreen('screen-game');
  setTimeout(loadRound, 250);
});

// جلوگیری از منوی کلیک راست روی کارت‌ها (برای تبلت)
document.addEventListener('contextmenu', e => {
  if (e.target.classList && e.target.classList.contains('card')) e.preventDefault();
});
</script>
</body>
</html>
