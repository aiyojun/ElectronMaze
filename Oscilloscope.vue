<script setup lang="ts">

import {nextTick, onMounted, onUnmounted, reactive, ref} from "vue";

const sampleRate = ref<HTMLInputElement>()
const timeCanvas = ref<HTMLCanvasElement>()
const freqCanvas = ref<HTMLCanvasElement>()

interface Point {
  x: number,
  y: number
}

interface OscilloscopeState {
  timeCtx: CanvasRenderingContext2D | null,
  freqCtx: CanvasRenderingContext2D | null,
  isDrawing: boolean,
  rawPoints: Point[],
  timeSeries: number[],
  errorMessage: string,
  sampleMessage: string,
}

const states = reactive<OscilloscopeState>({
  timeCtx: null,
  freqCtx: null,
  isDrawing: false,
  rawPoints: [],
  timeSeries: [],
  errorMessage: "",
  sampleMessage: ""
})

const {devicePixelRatio} = window

onMounted(() => {
  states.timeCtx = timeCanvas.value!.getContext('2d');
  states.freqCtx = freqCanvas.value!.getContext('2d');
  layout()
  window.addEventListener('resize', layout)
})

onUnmounted(() => {
  window.removeEventListener('resize', layout)
})

function getMousePos(canvas: HTMLCanvasElement, evt: MouseEvent): Point {
  const rect = canvas.getBoundingClientRect();
  return {
    x: Math.round(evt.clientX - rect.left) * devicePixelRatio,
    y: Math.round(evt.clientY - rect.top) * devicePixelRatio
  };
}

function onMouseDownOnTimeCanvas(e: MouseEvent) {
  states.isDrawing = true;
  states.rawPoints = [];
  states.errorMessage = "";
  states.timeCtx!.beginPath();
  const pos = getMousePos(timeCanvas.value!, e);
  states.rawPoints.push(pos);
  states.timeCtx!.moveTo(pos.x, pos.y);
}

function onMouseMoveOnTimeCanvas(e: MouseEvent) {
  if (!states.isDrawing) return;
  const pos = getMousePos(timeCanvas.value!, e);
  states.rawPoints.push(pos);
  states.timeCtx!.lineTo(pos.x, pos.y);
  states.timeCtx!.stroke();
}

async function layout() {
  if (!timeCanvas.value) return
  await nextTick()
  let cs = window.getComputedStyle(timeCanvas.value);
  console.info("cs1", cs.width, cs.height)
  timeCanvas.value.width = parseFloat(cs.width) * devicePixelRatio
  timeCanvas.value.height = parseFloat(cs.height) * devicePixelRatio
  states.timeCtx!.beginPath()
  states.timeCtx!.moveTo(0, timeCanvas.value.height * 0.5)
  states.timeCtx!.lineTo(timeCanvas.value.width, timeCanvas.value.height * 0.5)
  states.timeCtx!.strokeStyle = "#ddd";
  states.timeCtx!.stroke()
  if (!freqCanvas.value) return
  await nextTick()
  cs = window.getComputedStyle(freqCanvas.value);
  console.info("cs2", cs.width, cs.height)
  freqCanvas.value!.width = parseFloat(cs.width) * devicePixelRatio
  freqCanvas.value!.height = parseFloat(cs.height) * devicePixelRatio
}

function resetOscilloscope() {
  states.timeCtx!.clearRect(0, 0, timeCanvas.value!.width, timeCanvas.value!.height);
  states.freqCtx!.clearRect(0, 0, freqCanvas.value!.width, freqCanvas.value!.height);
  states.rawPoints = [];
  states.timeSeries = [];
  states.sampleMessage = "";
  states.errorMessage = "";
  layout()
}

function finishDraw() {
  if (!states.isDrawing) return;
  states.isDrawing = false;

  if (!validateWaveform()) return;

  states.timeSeries = generateTimeSeries();
  console.info("time series :", states.timeSeries)
  displayData();
}


// ================= 合法性检测 =================

function validateWaveform() {

  if (states.rawPoints.length < 32) {
    states.errorMessage = "路径采样点过少，至少需要 32 个点";
    return false;
  }

  for (let i = 1; i < states.rawPoints.length; i++) {

    if (states.rawPoints[i]!.x < states.rawPoints[i - 1]!.x) {
      states.errorMessage = "时间轴必须单调递增";
      return false;
    }

    if (Math.abs(states.rawPoints[i]!.y - states.rawPoints[i - 1]!.y) > 200) {
      states.errorMessage = "波形跳变过大，请平滑绘制";
      return false;
    }

    if (isNaN(states.rawPoints[i]!.y)) {
      states.errorMessage = "检测到非法数据";
      return false;
    }
  }

  return true;
}

// ================= 时序生成 =================

function generateTimeSeries() {
  const map = new Map();
  states.rawPoints.forEach(p => map.set(p.x, p.y));

  const xs = Array.from(map.keys()).sort((a, b) => a - b);
  const minX = xs[0];
  const maxX = xs[xs.length - 1];

  const result = [];

  for (let x = minX; x <= maxX; x++) {
    if (map.has(x)) {
      result.push(map.get(x));
    } else {
      const prev = xs.filter(v => v < x).pop();
      const next = xs.find(v => v > x);
      if (prev !== undefined && next !== undefined) {
        const y1 = map.get(prev);
        const y2 = map.get(next);
        const y = y1 + (y2 - y1) * (x - prev) / (next - prev);
        result.push(y);
      }
    }
  }

  const mid = timeCanvas.value!.height / 2;
  return result.map(v => mid - v);
}

// ================= 自动生成正弦波 =================
function onGenerateSine() {
  const Fs = parseFloat(sampleRate.value!.value);
  const f = 50;        // 50Hz信号
  const duration = 1;  // 1秒
  const amplitude = 80;

  const N = Fs * duration;

  states.timeSeries = [];

  for (let n = 0; n < N; n++) {
    const t = n / Fs;
    const value = amplitude * Math.sin(2 * Math.PI * f * t);
    states.timeSeries.push(value);
  }

  drawTimeSeries();
  displayData();
  computeFFT();
}

// ================= 绘制时域 =================

function drawTimeSeries() {

  states.timeCtx!.clearRect(0, 0, timeCanvas.value!.width, timeCanvas.value!.height);

  const mid = timeCanvas.value!.height / 2;
  const scaleX = timeCanvas.value!.width / states.timeSeries.length;

  states.timeCtx!.beginPath();
  for (let i = 0; i < states.timeSeries.length; i++) {
    const x = i * scaleX;
    const y = mid - states.timeSeries[i]!;
    if (i === 0) states.timeCtx!.moveTo(x, y);
    else states.timeCtx!.lineTo(x, y);
  }
  states.timeCtx!.strokeStyle = "#00ffff";
  states.timeCtx!.stroke();
}

// ================= FFT =================

function padToPowerOfTwo(arr: number[]) {
  let n = 1;
  while (n < arr.length) n <<= 1;
  const padded = arr.slice();
  while (padded.length < n) padded.push(0);
  return padded;
}

/*function fft(signal: number[]) {
  const N = signal.length;
  if (N <= 1) return [{re: signal[0], im: 0}];

  const even = fft(signal.filter((_, i) => i % 2 === 0));
  const odd = fft(signal.filter((_, i) => i % 2 === 1));
  const result = new Array(N);

  for (let k = 0; k < N / 2; k++) {
    const angle = -2 * Math.PI * k / N;
    const twiddle = {re: Math.cos(angle), im: Math.sin(angle)};
    const t = {
      re: twiddle.re * odd[k].re - twiddle.im * odd[k].im,
      im: twiddle.re * odd[k].im + twiddle.im * odd[k].re
    };
    result[k] = {re: even[k].re + t.re, im: even[k].im + t.im};
    result[k + N / 2] = {re: even[k].re - t.re, im: even[k].im - t.im};
  }
  return result;
}*/

function computeFFT() {
  if (states.timeSeries.length === 0) return;

  const Fs = parseFloat(sampleRate.value!.value);

  const padded = padToPowerOfTwo(states.timeSeries);
  const {real, imag} = fftIterative(padded);
  const magnitude = magnitudeSpectrum(real, imag);
  drawSpectrum(magnitude, Fs, padded.length);

  // const padded=padToPowerOfTwo(timeSeries);
  // const N=padded.length;
  // const spectrum=fft(padded);
  // const magnitude=spectrum.slice(0,N/2).map(c=>Math.sqrt(c.re*c.re+c.im*c.im));
  // drawSpectrum(magnitude,Fs,N);

  console.info("padded : ", padded)
}

// ================= 频谱绘制 =================

function drawSpectrum(mag: number[], Fs: number, N: number) {

  states.freqCtx!.clearRect(0, 0, freqCanvas.value!.width, freqCanvas.value!.height);

  const width = freqCanvas.value!.width;
  const height = freqCanvas.value!.height;
  const maxMag = Math.max(...mag);
  const scaleY = height / maxMag;
  const scaleX = width / mag.length;
  const df = Fs / N;

  // 网格
  states.freqCtx!.strokeStyle = "#ddd";
  const freqCtx = states.freqCtx!
  freqCtx.fillStyle = "#ddd";
  const freqStep = Fs / 10;
  for (let f = 0; f <= Fs / 2; f += freqStep) {
    const x = (f / (Fs / 2)) * width;
    freqCtx.beginPath();
    freqCtx.moveTo(x, 0);
    freqCtx.setLineDash([5, 5])
    freqCtx.lineTo(x, height);
    freqCtx.stroke();
    freqCtx.fillText(f.toFixed(0) + "Hz", x + 2, height - 5);
  }

  // 曲线
  freqCtx.setLineDash([])
  freqCtx.beginPath();
  for (let i = 0; i < mag.length; i++) {
    const x = i * scaleX;
    const y = height - mag[i]! * scaleY;
    if (i === 0) freqCtx.moveTo(x, y);
    else freqCtx.lineTo(x, y);
  }
  freqCtx.strokeStyle = "yellow";
  freqCtx.stroke();

  // 主频
  let peakIndex = mag.indexOf(Math.max(...mag));
  let peakFreq = peakIndex * df;

  freqCtx.fillStyle = "#ddd";
  freqCtx.fillText("Peak: " + peakFreq.toFixed(2) + "Hz", 20, 20);
}

// ================= 工具 =================

function displayData() {
  //   states.sampleMessage = timeSeries.map(p => p.toFixed(2)).join("\n")
  states.sampleMessage = `采样数 : ${states.timeSeries.length}`
}

// ==========================
// 工业级 迭代 FFT 实现
// 输入：实数数组 real[]
// 输出：{ real[], imag[] }
// ==========================
function fftIterative(realInput: number[]) {

  const N = realInput.length;

  if ((N & (N - 1)) !== 0) {
    throw new Error("FFT length must be power of 2");
  }

  const real = realInput.slice();
  const imag = new Array(N).fill(0);

  const levels = Math.log2(N);

  // ==========================
  // 1️⃣ 位反转重排
  // ==========================
  for (let i = 0; i < N; i++) {
    const j = reverseBits(i, levels);
    if (j > i) {
      [real[i], real[j]] = [real[j]!, real[i]!];
      [imag[i], imag[j]] = [imag[j], imag[i]];
    }
  }

  // ==========================
  // 2️⃣ 分层蝶形运算
  // ==========================
  for (let size = 2; size <= N; size <<= 1) {

    const halfSize = size >> 1;
    const tableStep = -2 * Math.PI / size;

    for (let i = 0; i < N; i += size) {

      for (let j = 0; j < halfSize; j++) {

        const k = i + j;
        const l = k + halfSize;

        const angle = tableStep * j;
        const cos = Math.cos(angle);
        const sin = Math.sin(angle);

        const tre = real[l]! * cos - imag[l] * sin;
        const tim = real[l]! * sin + imag[l] * cos;

        real[l] = real[k]! - tre;
        imag[l] = imag[k] - tim;

        real[k]! += tre;
        imag[k] += tim;
      }
    }
  }

  return {real, imag};
}

// ==========================
// 位反转函数
// ==========================
function reverseBits(x: number, bits: number) {
  let y = 0;
  for (let i = 0; i < bits; i++) {
    y = (y << 1) | (x & 1);
    x >>= 1;
  }
  return y;
}

function magnitudeSpectrum(real: number[], imag: number[]) {
  const N = real.length;
  const mag = new Array(N / 2);

  for (let i = 0; i < N / 2; i++) {
    mag[i] = Math.sqrt(real[i]! * real[i]! + imag[i]! * imag[i]!);
  }

  return mag;
}
</script>

<template>
  <div style="position: relative; width: 100%; height: 100%; overflow: hidden;">
    <div class="full-width row border-box" style="height: 42px; line-height: 42px; justify-content: space-between; align-items: center; padding: 0 5px;">
      <div>
        <span style="font-weight: bold; color: yellow; user-select: none;">Oscilloscope Simulator</span>
      </div>
      <div style="font-family: Roboto, 'Times New Roman', Arial, sans-serif;">
        Sampling Rate Fs (Hz):
        <input ref="sampleRate" type="number" id="sampleRate" value="1000">
        <button @click="computeFFT">计算 FFT</button>
        <button @click="onGenerateSine">生成正弦波</button>
        <button @click="resetOscilloscope">清空</button>
      </div>
    </div>
    <div class="column relative full-width px-5 border-box"
         style="height: calc(100% - 42px); overflow: hidden;">
      <div class="full-width row" style="height: 24px; line-height: 24px; justify-content: space-between; align-items: center;">
        <span class="panel-title">Waveform</span>
        <div>
          <span style="text-align: right; font-size: 10px; color: red;">{{ states.errorMessage }}</span>
          <span style="color: rgba(255,255,255,0.5); font-size: 10px;">{{states.sampleMessage}}</span>
        </div>
      </div>
      <div class="column full-width full-height border-box py-5" style="">
        <canvas ref="timeCanvas" id="timeCanvas"
                style="width: 100%; height: 100%; background: rgba(0,0,0,0.25); cursor: crosshair;"
                @mousedown="onMouseDownOnTimeCanvas" @mousemove="onMouseMoveOnTimeCanvas" @mouseup="finishDraw"
                @mouseleave="finishDraw"></canvas>
      </div>
      <div class="full-width panel-title" style="height: 24px; line-height: 24px; ">Spectrum</div>
      <div class="shrink-0 py-5" style="width: 100%; height: 300px; box-sizing: border-box;">
        <canvas ref="freqCanvas" id="freqCanvas" style="width: 100%; height: 100%; background: rgba(0,0,0,0.25)"></canvas>
      </div>
    </div>
  </div>
</template>

<style scoped>
* { font-family: Roboto, 'Microsoft YaHei', Helvetica, sans-serif; }

.px-5 {padding-left: 5px; padding-right: 5px;}
.py-5 {padding-top: 5px; padding-bottom: 5px;}

.relative { position: relative; }
.row { display: flex; }
.column { display: flex; flex-direction: column; }
.full-width { width: 100%; }
.full-height { height: 100%; }
.border-box { box-sizing: border-box; }
.shrink-0 { flex-shrink: 0; }

.panel-title { font-size: 12px; font-weight: bold; color: #ddd; }

button { border-radius: 0; background: transparent; }
</style>