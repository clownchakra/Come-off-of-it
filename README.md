<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#000000">
<title>come off of it</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;1,400;1,500&family=Cutive+Mono&display=swap');

:root {
–black: #000000;
–white: #f5f2ed;
–dim: #888880;
–accent: #c8b89a;
–font-serif: ‘EB Garamond’, Georgia, serif;
–font-mono: ‘Cutive Mono’, monospace;
}

- {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
  }

html, body {
width: 100%;
height: 100%;
background: var(–black);
color: var(–white);
font-family: var(–font-serif);
overflow: hidden;
touch-action: manipulation;
}

/* SCREENS */
.screen {
position: fixed;
inset: 0;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
padding: 40px 32px;
opacity: 0;
pointer-events: none;
transition: opacity 1.2s ease;
z-index: 10;
}

.screen.active {
opacity: 1;
pointer-events: all;
}

/* BREATH SCREEN */
#screen-breath {
background: var(–black);
}

.breath-text {
font-family: var(–font-serif);
font-size: clamp(18px, 5vw, 26px);
font-style: italic;
color: var(–white);
text-align: center;
line-height: 1.8;
letter-spacing: 0.02em;
opacity: 0;
animation: fadeWord 2s ease forwards;
animation-delay: 0.5s;
}

.breath-sub {
font-family: var(–font-mono);
font-size: clamp(10px, 3vw, 13px);
color: var(–dim);
text-align: center;
letter-spacing: 0.15em;
text-transform: uppercase;
margin-top: 48px;
opacity: 0;
animation: fadeWord 2s ease forwards;
animation-delay: 2.5s;
cursor: pointer;
}

/* VOICE SCREEN */
#screen-voice {
background: var(–black);
}

.voice-instruction {
font-family: var(–font-serif);
font-size: clamp(16px, 4.5vw, 22px);
font-style: italic;
color: var(–white);
text-align: center;
line-height: 1.9;
margin-bottom: 40px;
}

.voice-text-to-read {
font-family: var(–font-mono);
font-size: clamp(12px, 3.5vw, 16px);
color: var(–accent);
text-align: center;
line-height: 2;
letter-spacing: 0.05em;
border-left: 1px solid var(–accent);
padding-left: 20px;
margin: 32px 0;
font-style: normal;
}

.btn {
font-family: var(–font-mono);
font-size: clamp(10px, 3vw, 12px);
color: var(–dim);
letter-spacing: 0.2em;
text-transform: uppercase;
background: none;
border: 1px solid #333;
padding: 14px 28px;
cursor: pointer;
margin-top: 24px;
transition: all 0.3s ease;
}

.btn:active {
border-color: var(–accent);
color: var(–accent);
}

.status-text {
font-family: var(–font-mono);
font-size: 11px;
color: var(–dim);
letter-spacing: 0.1em;
text-align: center;
margin-top: 20px;
min-height: 20px;
}

/* MIRROR SCREEN */
#screen-mirror {
background: var(–black);
padding: 0;
}

#video-container {
position: relative;
width: 100%;
height: 100%;
overflow: hidden;
}

#webcam {
width: 100%;
height: 100%;
object-fit: cover;
transform: scaleX(-1);
filter: grayscale(30%) contrast(1.1);
}

#distortion-canvas {
position: absolute;
inset: 0;
width: 100%;
height: 100%;
opacity: 0;
transition: opacity 1s ease;
}

.mirror-overlay {
position: absolute;
inset: 0;
background: linear-gradient(to bottom, rgba(0,0,0,0.3) 0%, transparent 30%, transparent 70%, rgba(0,0,0,0.6) 100%);
pointer-events: none;
}

.mirror-text {
position: absolute;
bottom: 80px;
left: 0;
right: 0;
text-align: center;
font-family: var(–font-serif);
font-style: italic;
font-size: clamp(14px, 4vw, 20px);
color: rgba(245, 242, 237, 0.85);
letter-spacing: 0.05em;
padding: 0 32px;
opacity: 0;
transition: opacity 1s ease;
}

/* BLOCKED SCREEN */
#screen-blocked {
background: var(–black);
}

.blocked-text {
font-family: var(–font-serif);
font-style: italic;
font-size: clamp(18px, 5vw, 26px);
color: var(–dim);
text-align: center;
line-height: 1.9;
}

/* INTERSECTION SCREEN */
#screen-intersection {
background: var(–black);
padding: 0;
overflow: hidden;
}

#intersection-canvas {
position: absolute;
inset: 0;
width: 100%;
height: 100%;
}

.crossing-guard-container {
position: absolute;
inset: 0;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
z-index: 2;
}

#guard-face {
width: min(180px, 45vw);
height: min(180px, 45vw);
border-radius: 50%;
object-fit: cover;
border: 1px solid rgba(200, 184, 154, 0.3);
filter: grayscale(40%) contrast(1.1);
margin-bottom: 40px;
opacity: 0;
transition: opacity 1.5s ease;
}

.intersection-text {
font-family: var(–font-serif);
font-style: italic;
font-size: clamp(16px, 4.5vw, 22px);
color: var(–white);
text-align: center;
line-height: 1.9;
padding: 0 40px;
opacity: 0;
transition: opacity 1.5s ease;
}

.intersection-sub {
font-family: var(–font-mono);
font-size: clamp(10px, 3vw, 13px);
color: var(–dim);
letter-spacing: 0.25em;
text-transform: lowercase;
margin-top: 32px;
opacity: 0;
transition: opacity 1.5s ease;
cursor: pointer;
}

/* LEXICON SCREEN */
#screen-lexicon {
background: var(–black);
overflow-y: auto;
justify-content: flex-start;
padding: 80px 32px;
-webkit-overflow-scrolling: touch;
}

.lexicon-header {
font-family: var(–font-mono);
font-size: 11px;
letter-spacing: 0.25em;
text-transform: uppercase;
color: var(–dim);
margin-bottom: 64px;
text-align: center;
width: 100%;
}

.lexicon-entry {
margin-bottom: 64px;
width: 100%;
opacity: 0;
transform: translateY(12px);
transition: opacity 0.8s ease, transform 0.8s ease;
}

.lexicon-entry.visible {
opacity: 1;
transform: translateY(0);
}

.lexicon-term {
font-family: var(–font-mono);
font-size: clamp(11px, 3vw, 14px);
letter-spacing: 0.2em;
text-transform: uppercase;
color: var(–accent);
margin-bottom: 16px;
}

.lexicon-def {
font-family: var(–font-serif);
font-size: clamp(17px, 4.5vw, 22px);
line-height: 1.85;
color: var(–white);
font-style: italic;
}

.lexicon-rule {
width: 32px;
height: 1px;
background: #222;
margin: 64px auto;
}

/* ANIMATIONS */
@keyframes fadeWord {
from { opacity: 0; transform: translateY(6px); }
to { opacity: 1; transform: translateY(0); }
}

@keyframes breathe {
0%, 100% { transform: scale(1); opacity: 0.6; }
50% { transform: scale(1.04); opacity: 1; }
}

.breath-indicator {
width: 4px;
height: 4px;
border-radius: 50%;
background: var(–accent);
margin: 40px auto 0;
opacity: 0;
animation: fadeWord 1s ease forwards 1.5s, breathe 4s ease-in-out infinite 2.5s;
}

/* RECORDING INDICATOR */
.recording-dot {
display: inline-block;
width: 6px;
height: 6px;
border-radius: 50%;
background: #c0392b;
margin-right: 8px;
animation: pulse 1s ease-in-out infinite;
}

@keyframes pulse {
0%, 100% { opacity: 1; }
50% { opacity: 0.2; }
}

/* GRAIN OVERLAY */
.grain {
position: fixed;
inset: -50%;
width: 200%;
height: 200%;
opacity: 0.025;
pointer-events: none;
z-index: 100;
background-image: url(“data:image/svg+xml,%3Csvg viewBox=‘0 0 256 256’ xmlns=‘http://www.w3.org/2000/svg’%3E%3Cfilter id=‘noise’%3E%3CfeTurbulence type=‘fractalNoise’ baseFrequency=‘0.9’ numOctaves=‘4’ stitchTiles=‘stitch’/%3E%3C/filter%3E%3Crect width=‘100%25’ height=‘100%25’ filter=‘url(%23noise)’ opacity=‘1’/%3E%3C/svg%3E”);
animation: grain 0.5s steps(1) infinite;
}

@keyframes grain {
0%, 100% { transform: translate(0, 0); }
10% { transform: translate(-2%, -2%); }
20% { transform: translate(2%, 2%); }
30% { transform: translate(-1%, 1%); }
40% { transform: translate(1%, -1%); }
50% { transform: translate(-2%, 1%); }
60% { transform: translate(2%, -2%); }
70% { transform: translate(-1%, -1%); }
80% { transform: translate(1%, 2%); }
90% { transform: translate(-2%, 2%); }
}
</style>

</head>
<body>

<div class="grain"></div>

<!-- SCREEN 1: BREATH -->

<div class="screen active" id="screen-breath">
  <p class="breath-text">take a breath.</p>
  <div class="breath-indicator"></div>
  <p class="breath-sub" id="breath-continue" onclick="goToVoice()">continue →</p>
</div>

<!-- SCREEN 2: VOICE -->

<div class="screen" id="screen-voice">
  <p class="voice-instruction">to hear the crossing,<br>it needs to hear you first.</p>
  <p class="voice-text-to-read">
    "to see the mirror,<br>
    the mirror needs to see you.<br>
    to hear the crossing,<br>
    it needs to hear you first.<br>
    speak clearly.<br>
    this is your voice.<br>
    this is your crossing."
  </p>
  <button class="btn" id="voice-btn" onclick="startVoiceCapture()">begin recording</button>
  <p class="status-text" id="voice-status"></p>
</div>

<!-- SCREEN 3: MIRROR -->

<div class="screen" id="screen-mirror">
  <div id="video-container">
    <video id="webcam" autoplay playsinline muted></video>
    <canvas id="distortion-canvas"></canvas>
    <div class="mirror-overlay"></div>
    <p class="mirror-text" id="mirror-text">to see the mirror, the mirror needs to see you.</p>
  </div>
</div>

<!-- SCREEN 3b: BLOCKED -->

<div class="screen" id="screen-blocked">
  <p class="blocked-text">the mirror requires<br>your presence.</p>
</div>

<!-- SCREEN 4: INTERSECTION -->

<div class="screen" id="screen-intersection">
  <canvas id="intersection-canvas"></canvas>
  <div class="crossing-guard-container">
    <img id="guard-face" src="" alt="">
    <p class="intersection-text" id="intersection-line">you're about to cross something.</p>
    <p class="intersection-sub" id="enter-btn" onclick="goToLexicon()">come off of it →</p>
  </div>
</div>

<!-- SCREEN 5: LEXICON -->

<div class="screen" id="screen-lexicon">
  <p class="lexicon-header">a lexicon for the intersection</p>

  <div class="lexicon-entry" id="entry-reality">
    <p class="lexicon-term">Reality</p>
    <p class="lexicon-def">What thought built and sold you as the whole thing. Names, clocks, memory, status, story. Not a lie exactly — just a map that forgot it was a map. You've been navigating it like it's the territory. It's not.</p>
  </div>

  <div class="lexicon-rule"></div>

  <div class="lexicon-entry" id="entry-truth">
    <p class="lexicon-term">Truth</p>
    <p class="lexicon-def">Thought can't get there. Doesn't matter how smart you are, how much you've read, how long you've meditated. Those are all still thought. Truth doesn't negotiate. It doesn't reward effort. It contacts reality the way the sun contacts a shadow — one direction, no discussion. Truth is that which is.</p>
  </div>

  <div class="lexicon-rule"></div>

  <div class="lexicon-entry" id="entry-thought">
    <p class="lexicon-term">Thought</p>
    <p class="lexicon-def">Slippery. Thinks it's the reporter but it's writing the story. Participates in building reality then acts like it just got here. The part of you trying to solve the problem? Same material as the problem. That's not an insult. That's the game. Know the game.</p>
  </div>

  <div class="lexicon-rule"></div>

  <div class="lexicon-entry" id="entry-love">
    <p class="lexicon-term">Love</p>
    <p class="lexicon-def">Not what you feel for someone. That's attachment wearing a nice shirt. Real love has no object. No direction. No one doing it. It's what's left when the one who loves and the one being loved stop being two different things. Most people never get close.</p>
  </div>

  <div class="lexicon-rule"></div>

  <div class="lexicon-entry" id="entry-intelligence">
    <p class="lexicon-term">Intelligence</p>
    <p class="lexicon-def">Not your GPA. Not your vocabulary. Not how fast you process. That's all thought running laps. Real intelligence is seeing clearly without dragging everything you already know into the room. It's not built. It's uncovered. Slowly or all at once.</p>
  </div>

  <div class="lexicon-rule"></div>

  <div class="lexicon-entry" id="entry-awareness">
    <p class="lexicon-term">Awareness</p>
    <p class="lexicon-def">The room everything happens in. Not a feeling. Not a state. Not something you get on a good day. It was there before the thought that said "I am aware." You don't have it. You are it — once you stop mistaking the furniture for the floor.</p>
  </div>

  <div class="lexicon-rule"></div>

  <div class="lexicon-entry" id="entry-perception">
    <p class="lexicon-term">Perception</p>
    <p class="lexicon-def">Mostly you're not perceiving. You're recognizing. The past shows up, meets the present, and wins. What you think you're seeing is mostly memory with fresh clothes on. Actual perception — clean, unfiltered — is rare. That's what insight feels like when it hits.</p>
  </div>

  <div class="lexicon-rule"></div>

  <div class="lexicon-entry" id="entry-consciousness">
    <p class="lexicon-term">Consciousness</p>
    <p class="lexicon-def">The contents. Everything swimming around in awareness — thoughts, feelings, the story of you, the sensation in your chest, the noise. Not the container. What's in it. Most people spend their whole life rearranging the contents and never once look at what's holding them.</p>
  </div>

</div>

<script>
  let voiceBlob = null;
  let capturedFaceDataURL = null;
  let mediaRecorder = null;
  let recordingChunks = [];
  let stream = null;

  // SCREEN TRANSITIONS
  function showScreen(id) {
    document.querySelectorAll('.screen').forEach(s => {
      s.classList.remove('active');
    });
    setTimeout(() => {
      document.getElementById(id).classList.add('active');
    }, 100);
  }

  // BREATH → VOICE
  function goToVoice() {
    showScreen('screen-voice');
  }

  // VOICE CAPTURE
  async function startVoiceCapture() {
    const btn = document.getElementById('voice-btn');
    const status = document.getElementById('voice-status');

    try {
      const audioStream = await navigator.mediaDevices.getUserMedia({ audio: true });
      mediaRecorder = new MediaRecorder(audioStream);
      recordingChunks = [];

      mediaRecorder.ondataavailable = e => recordingChunks.push(e.data);
      mediaRecorder.onstop = () => {
        voiceBlob = new Blob(recordingChunks, { type: 'audio/webm' });
        audioStream.getTracks().forEach(t => t.stop());
        goToMirror();
      };

      mediaRecorder.start();
      btn.innerHTML = '<span class="recording-dot"></span>recording...';
      btn.onclick = stopVoiceCapture;
      status.textContent = 'read the text aloud, then tap to stop';

      // Auto stop after 30 seconds
      setTimeout(() => {
        if (mediaRecorder && mediaRecorder.state === 'recording') {
          stopVoiceCapture();
        }
      }, 30000);

    } catch (err) {
      status.textContent = 'microphone access needed to continue';
    }
  }

  function stopVoiceCapture() {
    if (mediaRecorder && mediaRecorder.state === 'recording') {
      mediaRecorder.stop();
    }
  }

  // MIRROR
  async function goToMirror() {
    showScreen('screen-mirror');

    try {
      stream = await navigator.mediaDevices.getUserMedia({
        video: { facingMode: 'user', width: { ideal: 1280 }, height: { ideal: 720 } }
      });

      const video = document.getElementById('webcam');
      video.srcObject = stream;
      video.onloadedmetadata = () => {
        video.play();
        startDistortion();

        // Show mirror text after 1s
        setTimeout(() => {
          document.getElementById('mirror-text').style.opacity = '1';
        }, 1000);

        // Capture face after 2s
        setTimeout(() => {
          captureFace();
        }, 2000);

        // Go to intersection after 5s (one breath)
        setTimeout(() => {
          stream.getTracks().forEach(t => t.stop());
          goToIntersection();
        }, 5000);
      };

    } catch (err) {
      showScreen('screen-blocked');
    }
  }

  // FACE CAPTURE
  function captureFace() {
    const video = document.getElementById('webcam');
    const canvas = document.createElement('canvas');
    canvas.width = video.videoWidth;
    canvas.height = video.videoHeight;
    const ctx = canvas.getContext('2d');
    ctx.scale(-1, 1);
    ctx.drawImage(video, -canvas.width, 0);
    capturedFaceDataURL = canvas.toDataURL('image/jpeg', 0.8);
  }

  // DISTORTION EFFECT
  function startDistortion() {
    const video = document.getElementById('webcam');
    const canvas = document.getElementById('distortion-canvas');
    const ctx = canvas.getContext('2d');

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    let phase = 0;
    canvas.style.opacity = '0.4';

    function draw() {
      if (!canvas.parentElement) return;
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      ctx.save();
      ctx.scale(-1, 1);
      ctx.drawImage(video, -canvas.width, 0, canvas.width, canvas.height);
      ctx.restore();

      // Ripple distortion
      const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
      const data = imageData.data;
      const copy = new Uint8ClampedArray(data);

      for (let y = 0; y < canvas.height; y += 2) {
        const offset = Math.sin(y * 0.015 + phase) * 4;
        for (let x = 0; x < canvas.width; x++) {
          const srcX = Math.min(Math.max(Math.floor(x + offset), 0), canvas.width - 1);
          const i = (y * canvas.width + x) * 4;
          const si = (y * canvas.width + srcX) * 4;
          data[i] = copy[si];
          data[i+1] = copy[si+1];
          data[i+2] = copy[si+2];
          data[i+3] = copy[si+3] * 0.3;
        }
      }

      ctx.putImageData(imageData, 0, 0);
      phase += 0.03;
      requestAnimationFrame(draw);
    }

    draw();
  }

  // INTERSECTION
  function goToIntersection() {
    showScreen('screen-intersection');
    drawIntersection();

    // Show face
    if (capturedFaceDataURL) {
      const guard = document.getElementById('guard-face');
      guard.src = capturedFaceDataURL;
      setTimeout(() => { guard.style.opacity = '1'; }, 500);
    }

    // Show text
    setTimeout(() => {
      document.getElementById('intersection-line').style.opacity = '1';
    }, 1200);

    setTimeout(() => {
      document.getElementById('enter-btn').style.opacity = '1';
    }, 2400);

    // Narrate if voice captured
    if (voiceBlob) {
      setTimeout(() => {
        playNarration("you already know something is off.");
      }, 1800);
    }
  }

  // INTERSECTION CANVAS - two roads
  function drawIntersection() {
    const canvas = document.getElementById('intersection-canvas');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    const w = canvas.width;
    const h = canvas.height;
    const cx = w / 2;
    const cy = h / 2;

    // Dark atmosphere
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, w, h);

    // Faint horizon glow
    const grd = ctx.createRadialGradient(cx, cy, 0, cx, cy, w * 0.7);
    grd.addColorStop(0, 'rgba(200, 184, 154, 0.04)');
    grd.addColorStop(1, 'rgba(0,0,0,0)');
    ctx.fillStyle = grd;
    ctx.fillRect(0, 0, w, h);

    // Road left - into darkness
    ctx.strokeStyle = 'rgba(200, 184, 154, 0.12)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.lineTo(0, cy + 60);
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.lineTo(0, cy - 60);
    ctx.stroke();

    // Road right - into darkness
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.lineTo(w, cy + 60);
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.lineTo(w, cy - 60);
    ctx.stroke();

    // Center mark
    ctx.fillStyle = 'rgba(200, 184, 154, 0.15)';
    ctx.beginPath();
    ctx.arc(cx, cy, 2, 0, Math.PI * 2);
    ctx.fill();
  }

  // NARRATION (plays voice sample as AudioBuffer)
  function playNarration(text) {
    // Voice sample playback - placeholder for TTS with voice cloning
    // For now plays the captured audio blob
    if (voiceBlob) {
      const url = URL.createObjectURL(voiceBlob);
      const audio = new Audio(url);
      audio.volume = 0.6;
      audio.play().catch(() => {});
    }
  }

  // LEXICON
  function goToLexicon() {
    showScreen('screen-lexicon');

    // Staggered reveal of entries
    const entries = document.querySelectorAll('.lexicon-entry');
    entries.forEach((entry, i) => {
      setTimeout(() => {
        entry.classList.add('visible');
      }, i * 180);
    });
  }

  // SCROLL-BASED REVEAL for lexicon
  document.getElementById('screen-lexicon').addEventListener('scroll', function() {
    const entries = document.querySelectorAll('.lexicon-entry');
    entries.forEach(entry => {
      const rect = entry.getBoundingClientRect();
      if (rect.top < window.innerHeight * 0.9) {
        entry.classList.add('visible');
      }
    });
  });

  // RESIZE
  window.addEventListener('resize', () => {
    const ic = document.getElementById('intersection-canvas');
    if (ic) {
      ic.width = window.innerWidth;
      ic.height = window.innerHeight;
      drawIntersection();
    }
  });
</script>

</body>
</html>