# ts
# counter
// Select elements
const textDisplay = document.querySelector<HTMLParagraphElement>('#text')!;
const textInput = document.querySelector<HTMLTextAreaElement>('#inp')!;
const timeDisplay = document.querySelector<HTMLParagraphElement>('#tm')!;
const wordDisplay = document.querySelector<HTMLParagraphElement>('#word')!;
const startBtn = document.querySelector<HTMLButtonElement>('#start')!;
const stopBtn = document.querySelector<HTMLButtonElement>('#stop')!;

// Sample texts
const texts: string[] = [
  "The quick brown fox jumps over the lazy dog.",
  "Typing fast requires both practice and accuracy.",
  "JavaScript and TypeScript are powerful languages for the web.",
  "Success comes to those who never give up and keep learning.",
  "Patience and persistence are the keys to mastering programming.",
  "Learning to code opens doors to endless opportunities."
];

let startTime: number;
let timer: number;
let isRunning = false;
let selectedText = "";
let elapsedSeconds = 0;

// Function to start typing test
function startTest(): void {
  if (isRunning) return;
  
  isRunning = true;
  selectedText = texts[Math.floor(Math.random() * texts.length)];
  textDisplay.textContent = selectedText;

  textInput.disabled = false;
  textInput.value = "";
  textInput.focus();

  elapsedSeconds = 0;
  timeDisplay.textContent = "Time: 0s";
  wordDisplay.textContent = "WPM: 0";

  startTime = Date.now();

  // Timer updates every second
  timer = window.setInterval(() => {
    elapsedSeconds++;
    updateStats();
  }, 1000);
}

// Function to stop typing test
function stopTest(auto: boolean = false): void {
  if (!isRunning) return;

  isRunning = false;
  clearInterval(timer);
  textInput.disabled = true;

  updateStats();

  const accuracy = calculateAccuracy(textInput.value, selectedText);
  const finalText = `WPM: ${getWPM()} | Accuracy: ${accuracy}%`;

  wordDisplay.textContent = finalText;

  if (auto) {
    alert(`✅ You finished!\n${finalText}`);
  }
}

// Function to count words
function countWords(text: string): number {
  const words = text.trim().split(/\s+/);
  return words.filter(w => w.length > 0).length;
}

// Function to calculate WPM
function getWPM(): number {
  const wordCount = countWords(textInput.value);
  const minutes = elapsedSeconds / 60;
  return minutes > 0 ? Math.round(wordCount / minutes) : 0;
}

// Function to calculate accuracy
function calculateAccuracy(typed: string, original: string): number {
  const typedChars = typed.trim().split("");
  const originalChars = original.trim().split("");
  let correct = 0;

  for (let i = 0; i < typedChars.length; i++) {
    if (typedChars[i] === originalChars[i]) correct++;
  }

  const accuracy = (correct / originalChars.length) * 100;
  return Math.round(accuracy);
}

// Function to update live stats (time & WPM)
function updateStats(): void {
  timeDisplay.textContent = `Time: ${elapsedSeconds}s`;
  wordDisplay.textContent = `WPM: ${getWPM()}`;
}

// Event listeners
startBtn.addEventListener('click', startTest);
stopBtn.addEventListener('click', () => stopTest(false));

// Auto-stop when user finishes typing
textInput.addEventListener('input', () => {
  updateStats();
  if (isRunning && textInput.value.trim() === selectedText.trim()) {
    stopTest(true);
  }
});
