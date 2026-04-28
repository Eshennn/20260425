<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import confetti from 'canvas-confetti'

// 狀態設定
const isCountdown = ref(false)
const isPhonetic = ref(false)
const isDarkMode = ref(false)
const currentTab = ref('tools') // 'tools' 或 'quiz'

// 時間相關
const currentTime = ref(new Date())
const countdownSeconds = ref(3600) // 預設 60 分鐘
let timer = null
const isTimerWarning = ref(false) // 新增：計時器是否進入警告狀態 (最後10秒)
const isTimerAlerting = ref(false)

// 小組競賽記分板
const teams = ref([
  { name: '第 1 組', score: 0 },
  { name: '第 2 組', score: 0 },
  { name: '第 3 組', score: 0 },
  { name: '第 4 組', score: 0 }
])

// 隨機抽籤機
const rawNameList = ref("王小明\n李小華\n張大強\n陳阿花")
const currentCandidates = ref([])
const currentWinner = ref("等待抽籤")
const isSpinning = ref(false)
const excludeWinner = ref(true)

const startDraw = () => {
  if (isSpinning.value) return
  
  // 初始化名單
  if (currentCandidates.value.length === 0) {
    currentCandidates.value = rawNameList.value.split('\n').filter(n => n.trim() !== '')
  }
  
  if (currentCandidates.value.length === 0) return alert("請輸入名單！")

  isSpinning.value = true
  let counter = 0
  const maxTicks = 20
  const spinInterval = setInterval(() => {
    const randomIndex = Math.floor(Math.random() * currentCandidates.value.length)
    currentWinner.value = currentCandidates.value[randomIndex]
    counter++
    
    if (counter >= maxTicks) {
      clearInterval(spinInterval)
      isSpinning.value = false
      if (excludeWinner.value) {
        currentCandidates.value = currentCandidates.value.filter(n => n !== currentWinner.value)
      }
      triggerConfetti()
    }
  }, 100)
}

const triggerConfetti = () => {
  // 噴灑彩帶特效
  confetti({
    particleCount: 150,
    spread: 70,
    origin: { y: 0.6 },
    colors: ['#f48fb1', '#ffc0cb', '#d81b60', '#ffeb3b'],
    ticks: 200,
    gravity: 1.2
  })
}

// 小組報告計時器
const presentationTime = ref(180) // 預設 3 分鐘
const isPresentationRunning = ref(false)
let presentationInterval = null

const tickAudio = new Audio('https://cdn.pixabay.com/audio/2022/03/10/audio_730603709f.mp3') // 短促滴答聲
const isSoundEnabled = ref(true)
const playAlarm = () => {
  const audio = new Audio('https://cdn.pixabay.com/audio/2022/03/15/audio_730603709f.mp3')
  audio.play().catch(e => console.log('音效播放受限，請先與頁面互動：', e))
}

const togglePresentationTimer = () => {
  isPresentationRunning.value = !isPresentationRunning.value
}

const resetPresentationTimer = () => {
  isPresentationRunning.value = false
  isTimerAlerting.value = false
  isTimerWarning.value = false // 重置時也解除警告狀態
  // 預設回到3分鐘
  setPresetTime(3)
}

const setPresetTime = (mins) => {
  presentationTime.value = mins * 60
  isTimerWarning.value = false // 設定預設時間時解除警告狀態
  isPresentationRunning.value = false
  isTimerAlerting.value = false
}

// 互動測驗卷邏輯
const quizSubmitted = ref(false)
const userAnswers = ref({})
const questions = ref([
  // 第一題、教育科技的英文縮寫是甚麼？ (正確答案為 A)
  {
    id: 1,
    type: 'single',
    question: '教育科技的英文縮寫是甚麼？',
    options: ['ET', 'CS', 'EE', 'IT'],
    answer: 'ET',
    explanation: 'Educational Technology 的縮寫為 ET。'
  },
  // 第二題、下列何者為淡江大學教育科技系的系所網址？ (正確答案為 A)
  {
    id: 2,
    type: 'single',
    question: '下列何者為淡江大學教育科技系的系所網址？',
    options: ['www.et.tku.edu.tw', 'www.csie.tku.edu.tw', 'www.ce.tku.edu.tw', 'www.ee.tku.edu.tw'],
    answer: 'www.et.tku.edu.tw',
    explanation: '淡江大學教育科技系的系所網址是 www.et.tku.edu.tw。'
  },
  // 第三題、淡江大學創校於民國幾年？ (正確答案為 A)
  {
    id: 3,
    type: 'single',
    question: '淡江大學創校於民國幾年？',
    options: ['45', '49', '55', '60'],
    answer: '45',
    explanation: '淡江大學創校於民國45年。'
  },
  // 第四題、請選擇下列程式語言： (1) Python (2) JavaScript (3) HTML (4) Swift (5) C++，屬於哪種題型？ (正確答案為 B )
  {
    id: 4,
    type: 'single',
    question: '以下問題類型為：「請選擇下列程式語言：(1) Python (2) JavaScript (3) HTML (4) Swift (5) C++」，屬於哪種題型？',
    options: ['單選題', '複選題', '是非題', '配合題'],
    answer: '複選題',
    explanation: '此題為提供多個選項讓作答者選取多個正確答案，故為複選題。'
  },
  // 第五題、淡江大學教育科技系位於哪一個校區？ (正確答案為 C)
  {
    id: 5,
    type: 'single',
    question: '淡江大學教育科技系位於哪一個校區？',
    options: ['蘭陽校區', '台北校區', '淡水校區'],
    answer: '淡水校區',
    explanation: '淡江大學教育科技系位於淡水校區。'
  }
])

const quizScore = computed(() => {
  let score = 0
  questions.value.forEach(q => {
    const userAns = userAnswers.value[q.id]
    if (q.type === 'multiple') {
      if (Array.isArray(userAns) && 
          userAns.length === q.answer.length && 
          userAns.every(val => q.answer.includes(val))) {
        score++
      }
    } else {
      if (userAns === q.answer) score++
    }
  })
  return Math.round((score / questions.value.length) * 100)
})

const submitQuiz = () => {
  quizSubmitted.value = true
  triggerConfetti()
}

const resetQuiz = () => {
  quizSubmitted.value = false
  userAnswers.value = {}
  questions.value.forEach(q => { if (q.type === 'multiple') userAnswers.value[q.id] = [] })
}

const shareScore = () => {
  const shareText = `我在《互動測驗》中獲得了 ${quizScore.value} 分！快來挑戰吧！`
  if (navigator.clipboard) {
    navigator.clipboard.writeText(shareText).then(() => {
      alert('成績已複製到剪貼簿，趕快分享給朋友吧！')
    }).catch(err => {
      alert('複製失敗，請嘗試手動截圖。')
    })
  } else {
    alert('您的瀏覽器不支援自動複製，請手動截圖分享。')
  }
}

// 輸入資料
const inputData = ref({
  time: '',
  subject: '',
  teacher: ''
})

// 格式化現在時間 (確保時分秒顯示)
const displayTime = computed(() => {
  const date = currentTime.value
  const h = String(date.getHours()).padStart(2, '0')
  const m = String(date.getMinutes()).padStart(2, '0')
  const s = String(date.getSeconds()).padStart(2, '0')
  return `${h}:${m}:${s}`
})

const formatCountdown = (seconds) => {
  const h = Math.floor(seconds / 3600).toString().padStart(2, '0')
  const m = Math.floor((seconds % 3600) / 60).toString().padStart(2, '0')
  const s = (seconds % 60).toString().padStart(2, '0')
  return `${h}:${m}:${s}`
}
// 更新時間邏輯
onMounted(() => {
  currentTime.value = new Date() // 組件掛載後立即校準時間
  timer = setInterval(() => {
    currentTime.value = new Date() // 確保每秒更新
    if (isCountdown.value && countdownSeconds.value > 0) {
      countdownSeconds.value--
    }

    // 處理報告計時器
    if (isPresentationRunning.value && presentationTime.value > 0) {
      presentationTime.value--
      if (presentationTime.value <= 10 && presentationTime.value > 0) {
        isTimerWarning.value = true // 進入最後10秒，開啟警告狀態
        if (isSoundEnabled.value) {
          tickAudio.play().catch(e => console.log('滴答音效播放受限，請先與頁面互動：', e))
        }
      } else {
        isTimerWarning.value = false // 超過10秒，關閉警告狀態
      }
      if (presentationTime.value === 0) {
        isTimerAlerting.value = true
        isPresentationRunning.value = false
        if (isSoundEnabled.value) { // 結束時播放一次響鈴
          playAlarm()
        }
      }
    }
  }, 1000)
})

onUnmounted(() => {
  clearInterval(timer)
})

// 注音轉換輔助 (簡單示範標籤)
const ruby = (text, pinyin) => {
  return isPhonetic.value ? { text, pinyin } : { text, pinyin: '' }
}
</script>

<template>
  <!-- 載入電子鐘專用字體 -->
  <link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&display=swap" rel="stylesheet">
  <div :class="['container', { 'dark-mode': isDarkMode }]">
    <!-- 頂部導覽列 -->
    <header class="header">
      <a href="https://www.et.tku.edu.tw/" target="_blank" class="nav-btn">
        <template v-if="isPhonetic">
          <ruby>淡<rt>ㄉㄢˋ</rt></ruby><ruby>江<rt>ㄐㄧㄤ</rt></ruby><ruby>教<rt>ㄐㄧㄠˋ</rt></ruby><ruby>科<rt>ㄎㄜ</rt></ruby><ruby>系<rt>ㄒㄧˋ</rt></ruby>
        </template>
        <span v-else>淡江教科系</span>
      </a>
      <h1>
        <template v-if="isPhonetic">
          <ruby>互<rt>ㄏㄨˋ</rt></ruby><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby><ruby>程<rt>ㄔㄥˊ</rt></ruby><ruby>式<rt>ㄕˋ</rt></ruby><ruby>設<rt>ㄕㄜˋ</rt></ruby><ruby>計<rt>ㄐㄧˋ</rt></ruby>_413730531
        </template>
        <span v-else>互動程式設計_413730531</span>
      </h1>
    </header>

    <!-- 功能按鈕區 -->
    <div class="toolbar">
      <button @click="isCountdown = !isCountdown">
        {{ isCountdown ? '切換現在時間' : '切換倒數計時' }}
      </button>
      <button @click="isPhonetic = !isPhonetic">
        {{ isPhonetic ? '切換普通文字' : '切換注音符號' }}
      </button>
      <button @click="isDarkMode = !isDarkMode">
        {{ isDarkMode ? '切換白底黑字' : '切換黑底白字' }}
      </button>
      <button @click="currentTab = currentTab === 'tools' ? 'quiz' : 'tools'" class="tab-btn">
        {{ currentTab === 'tools' ? '進入互動測驗' : '返回監考工具' }}
      </button>
    </div>

    <!-- 監考工具分頁 -->
    <main v-if="currentTab === 'tools'" class="display-area">
      <div class="time-box">
        <h2 v-if="isCountdown">{{ formatCountdown(countdownSeconds) }}</h2>
        <h2 v-else>{{ displayTime }}</h2>
      </div>

      <!-- 輸入表單 -->
      <section class="form-section">
        <div class="input-group">
          <label>監考時間：</label>
          <input v-model="inputData.time" type="text" placeholder="例如: 10:00 - 12:00" />
        </div>
        <div class="input-group">
          <label>考試科目：</label>
          <input v-model="inputData.subject" type="text" placeholder="例如: 網頁設計" />
        </div>
        <div class="input-group">
          <label>監考老師：</label>
          <input v-model="inputData.teacher" type="text" placeholder="請輸入姓名" />
        </div>
      </section>

      <!-- 資訊預覽區 -->
      <section class="info-preview">
        <h3>監考資訊確認</h3>
        <p><strong>時間：</strong> {{ inputData.time }}</p>
        <p><strong>科目：</strong> {{ inputData.subject }}</p>
        <p><strong>老師：</strong> {{ inputData.teacher }}</p>
      </section>

      <!-- 學生抽籤機 -->
      <section class="tool-card draw-section">
        <h3>🎲 學生隨機抽籤機</h3>
        <div class="draw-container">
          <div :class="['winner-display', { 'is-spinning': isSpinning }]">
            {{ currentWinner }}
          </div>
          <div class="draw-controls">
            <textarea v-model="rawNameList" placeholder="輸入名單(一人一行)"></textarea>
            <div class="draw-options">
              <label>
                <input type="checkbox" v-model="excludeWinner"> 排除已抽中
              </label>
              <p>剩餘人數: {{ currentCandidates.length || '尚未開始' }}</p>
              <button @click="startDraw" :disabled="isSpinning">開始抽籤</button>
              <button @click="currentCandidates = []">重置名單</button>
            </div>
          </div>
        </div>
      </section>

      <!-- 小組報告計時器 -->
      <div :class="['tool-card report-timer', { 'timer-flash': isTimerAlerting, 'timer-warning': isTimerWarning }]">
        <h3>⏱️ 小組報告計時器</h3>
        <div class="preset-buttons">
          <button @click="setPresetTime(3)">3分鐘</button>
          <button @click="setPresetTime(5)">5分鐘</button>
          <button @click="setPresetTime(10)">10分鐘</button>
        </div>
        <div class="timer-display">{{ formatCountdown(presentationTime) }}</div>
        <div class="timer-controls">
          <button @click="togglePresentationTimer">{{ isPresentationRunning ? '暫停' : '開始' }}</button>
          <button @click="playAlarm" title="手動響鈴">🔔</button>
          <label class="sound-toggle">
            <input type="checkbox" v-model="isSoundEnabled">
            自動響鈴
          </label>
          <button @click="resetPresentationTimer">重設</button>
        </div>
      </div>

      <!-- 課堂互動工具箱 -->
      <section class="interaction-toolbox">
        <h2 class="toolbox-title">✨ 課堂互動工具箱 ✨</h2>
        
        <!-- 小組競賽記分板 -->
        <div class="tool-card scoreboard">
          <h3>🏆 小組競賽記分板</h3>
          <div class="teams-grid">
            <div v-for="team in teams" :key="team.name" class="team-item">
              <span>{{ team.name }}</span>
              <div class="score-controls">
                <button @click="team.score--" class="score-btn">-</button>
                <span class="score-val">{{ team.score }}</span>
                <button @click="team.score++" class="score-btn">+</button>
              </div>
            </div>
          </div>
        </div>

      </section>

    </main>

    <!-- 互動測驗分頁 -->
    <main v-else-if="currentTab === 'quiz'" class="display-area">
      <div v-if="!quizSubmitted">
        <h2 class="toolbox-title">📝 互動測驗卷</h2>
        <div v-for="q in questions" :key="q.id" class="question-item tool-card">
          <div class="question-text">
            <span class="type-tag">[{{ q.type === 'single' ? '單選題' : '複選題' }}]</span>
            {{ q.id }}. {{ q.question }}
          </div>
          <div class="options-list">
            <label v-for="opt in q.options" :key="opt" class="opt-label">
              <input type="radio" :name="'q'+q.id" :value="opt" v-model="userAnswers[q.id]">
              {{ opt }}
            </label>
          </div>
        </div>
        <button @click="submitQuiz" style="margin-top: 20px; background: #8b5e6e;">提交測驗</button>
      </div>

      <div v-else>
        <h2 class="toolbox-title">📊 測驗結果</h2>
        <div class="score-display">
          您的得分：<span class="score-num">{{ quizScore }}</span> 分
        </div>
        
        <div v-for="q in questions" :key="'res'+q.id" class="question-item tool-card">
          <div class="question-text">{{ q.id }}. {{ q.question }}</div>
          <div class="options-list">
            <div v-for="opt in q.options" :key="opt" 
                 :class="['opt-label', 
                          { 'correct': opt === q.answer, 
                            'wrong': userAnswers[q.id] === opt && opt !== q.answer }]">
              {{ opt }}
              <span v-if="opt === q.answer"> ✅</span>
              <span v-if="userAnswers[q.id] === opt && opt !== q.answer"> ❌</span>
            </div>
          </div>
          <div class="feedback-box">
            <div :class="['result-status', userAnswers[q.id] === q.answer ? 'status-correct' : 'status-error']">
              {{ userAnswers[q.id] === q.answer ? '✨ 恭喜答對！' : '📌 這裡選錯了喔' }}
            </div>
            <div class="correct-info"><strong>正確答案：</strong> <span class="ans-highlight">{{ q.answer }}</span></div>
            <div class="explanation-content"><strong>題目解析：</strong> {{ q.explanation }}</div>
          </div>
        </div>
        <div style="margin-top: 20px; display: flex; gap: 10px; justify-content: center;">
          <button @click="shareScore" style="background: #6a89cc;">分享成績</button>
          <button @click="resetQuiz" style="background: #d4a5a5;">重新挑戰</button>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
/* 基本樣式與響應式設計 */
.container {
  min-height: 100vh;
  padding: 20px;
  font-family: 'Quicksand', 'Nunito', 'Varela Round', 'Microsoft JhengHei', sans-serif;
  font-weight: bold; /* 全域加粗 */
  transition: background-color 0.3s, color 0.3s;
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: #faf3f3; /* 質感米粉色 */
  color: #5d4037; /* 溫暖的深咖啡色 */
}

.dark-mode {
  background-color: #3d2b2f;
  color: #ffb6c1;
}

.header {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  margin-bottom: 30px;
  background: #e8d5d5; /* 霧面粉 */
  padding: 15px;
  border-radius: 50px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
}

.nav-btn {
  position: absolute;
  left: 0;
  padding: 8px 16px;
  background-color: #d4a5a5; /* 乾燥玫瑰色 */
  color: white;
  text-decoration: none;
  border-radius: 4px;
  border-radius: 20px;
  font-size: 14px;
}

h1 {
  font-size: 1.5rem;
  margin: 0;
}

.toolbar {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
  margin-bottom: 30px;
}

button {
  padding: 10px 20px;
  cursor: pointer;
  background: #d4a5a5;
  border: none;
  color: white;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s;
}

.tab-btn {
  background: #8b5e6e;
}

button:active {
  transform: scale(0.95);
}

button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.dark-mode button {
  background: #8e5a6b;
  color: #fff;
}

.display-area {
  width: 100%;
  max-width: 600px;
  text-align: center;
}

.time-box {
  font-size: 3rem;
  margin-bottom: 30px;
  padding: 20px;
  border: 2px solid currentColor;
  border-radius: 30px;
  background: white;
  box-shadow: 0 8px 25px rgba(212, 165, 165, 0.2);
}

.time-box h2 {
  margin: 0;
  font-family: 'Share Tech Mono', monospace;
  font-size: 5rem;
  color: #8b5e6e;
  text-shadow: 0 0 15px rgba(139, 94, 110, 0.3);
  letter-spacing: 5px;
  line-height: 1;
}

.form-section {
  background: rgba(255, 255, 255, 0.8);
  padding: 20px;
  border-radius: 20px;
  margin-bottom: 20px;
  border: 1px solid #e8d5d5;
}

.input-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
  text-align: left;
}

.input-group input {
  padding: 10px;
  margin-top: 5px;
  border-radius: 15px;
  border: 2px solid #e8d5d5;
  font-weight: bold;
}

.info-preview {
  text-align: left;
  border-top: 1px dashed #ccc;
  padding-top: 20px;
  margin-bottom: 40px;
}

/* 課堂工具箱樣式 */
.interaction-toolbox {
  width: 100%;
  margin-top: 40px;
  border-top: 3px solid #e8d5d5;
  padding-top: 20px;
}

.toolbox-title {
  color: #9e7777;
  margin-bottom: 20px;
}

.tool-card {
  background: white;
  border-radius: 25px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
}

/* 抽籤機樣式 */
.draw-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.winner-display {
  font-size: 2rem;
  padding: 20px;
  background: #faf3f3;
  border: 3px dashed #d4a5a5;
  border-radius: 20px;
  color: #8b5e6e;
  font-weight: bold;
}

.is-spinning {
  animation: bounce 0.1s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-5px); }
}

/* 獲勝者彈出效果 */
.winner-display:not(.is-spinning) {
  animation: pop-in 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

@keyframes pop-in {
  0% { transform: scale(0.5); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

.draw-controls textarea {
  width: 100%;
  height: 80px;
  border-radius: 15px;
  padding: 10px;
  border: 2px solid #e8d5d5;
  font-family: inherit;
  font-weight: bold;
  margin-bottom: 10px;
}

.draw-options {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
  align-items: center;
}

/* 計時器警示 */
.timer-flash {
  animation: flash-bg 0.5s infinite;
}

@keyframes flash-bg {
  0%, 100% { background-color: white; }
  50% { background-color: #ff80ab; color: white; }
}

.timer-warning .timer-display {
  color: #ff0000; /* 警告時變為紅色 */
  animation: pulse-red 1s infinite alternate; /* 輕微閃爍 */
}

.preset-buttons {
  margin-bottom: 10px;
  display: flex;
  justify-content: center;
  gap: 5px;
}

.teams-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 15px;
}

.team-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 10px;
  background: #fff5f7;
  border-radius: 15px;
}

.score-controls {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
}

.score-btn {
  width: 30px;
  height: 30px;
  padding: 0;
  line-height: 30px;
  border-radius: 50%;
}

.score-val {
  font-weight: bold;
  font-size: 1.2rem;
}

.timer-display {
  font-size: 2.5rem;
  font-weight: bold;
  color: #8b5e6e;
  margin: 10px 0;
}

.timer-controls {
  display: flex;
  justify-content: center;
  gap: 10px;
}

.sound-toggle {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 0.9rem;
  cursor: pointer;
  color: #8b5e6e;
}

/* 測驗卷樣式 */
.question-item {
  text-align: left;
  padding: 15px;
  border-bottom: 2px solid #faf3f3;
  margin-bottom: 15px;
}

.question-text {
  font-size: 1.1rem;
  margin-bottom: 10px;
}

.type-tag {
  font-size: 0.8rem;
  color: #9e7777;
}

.options-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.opt-label {
  padding: 10px;
  border-radius: 10px;
  background: #faf3f3;
  border: 1px solid transparent; /* 預設透明邊框，避免 hover 時內容跳動 */
  cursor: pointer;
  transition: background 0.3s, transform 0.2s ease-out, box-shadow 0.2s ease-out;
  transform: scale(1); /* 確保初始狀態 */
}

.opt-label:hover {
  transform: scale(1.02); /* 滑鼠滑過時放大 2% */
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); /* 增加陰影效果 */
  background: #ffe0e6; /* 輕微改變背景色 */
}

.opt-label.correct {
  background: #d4edda;
  border: 1px solid #c3e6cb;
}

.opt-label.wrong {
  background: #f8d7da;
  border: 1px solid #f5c6cb;
}

.feedback-box {
  margin-top: 10px;
  padding: 10px;
  background: #fdf6e3; /* 柔和的鵝黃底色 */
  border-radius: 10px;
  font-size: 0.9rem;
  border-left: 5px solid #d4a5a5;
  text-align: left;
}

.result-status {
  font-weight: bold;
  margin-bottom: 5px;
  font-size: 1rem;
}

.status-correct { color: #2d5a27; }
.status-error { color: #a94442; }

.correct-info {
  margin-bottom: 5px;
  color: #8b5e6e;
}

.ans-highlight {
  color: #d81b60;
  text-decoration: underline;
}

.score-display {
  font-size: 1.5rem;
  margin-bottom: 15px;
}

.score-num {
  color: #d4a5a5;
  font-size: 2rem;
  display: inline-block;
  animation: score-pop-bounce 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275) both;
}

@keyframes score-pop-bounce {
  0% {
    transform: scale(0);
    opacity: 0;
  }
  60% {
    transform: scale(1.4) translateY(-20px);
    opacity: 1;
  }
  100% {
    transform: scale(1) translateY(0);
  }
}

@keyframes pulse-red {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(1.02); opacity: 0.9; }
}

rt {
  font-size: 0.6em;
  color: #ff6600;
}

/* 手機版調整 */
@media (max-width: 600px) {
  .header {
    flex-direction: column;
    gap: 15px;
  }
  .nav-btn {
    position: static;
  }
  .time-box {
    font-size: 2rem;
  }
}
</style>
