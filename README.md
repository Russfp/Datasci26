# 🦉 Owl's Orchard 🌳

An interactive, zero-install early childhood learning web application designed for ages 2–6. It turns touchscreen tracing, counting, and voice practice into playful, low-friction activities—combining multi-stroke handwriting validation, real-time phoneme and mouth-articulation coaching, call-and-response storytelling, and an actionable Parent Insights dashboard.

**Live Site:** `https://<your-username>.github.io/<your-repo-name>/` · **Main File:** `index.html`

## ✨ What It Does

| Activity / View | What's Inside |
| :--- | :--- |
| **🔤 ABC Tracing & Phonics** | Full uppercase alphabet (`A–Z`) with directional multi-stroke dotted guides, numbered start badges, phonics audio prompts (*"A is for Apple! Ah, ah, Apple!"*), and visual word cards. |
| **🔢 123 Tracing & Counting** | Complete numbers (`1–30`) with single- and two-digit tracing paths paired with tappable tens-frame counting objects that count aloud as children tap each item. |
| **🎤 Say It! (Speech & Mouth Coach)** | Dedicated **Letters (`A–Z`)** and **Numbers (`1–30`)** practice modes featuring an animated SVG **Mouth & Tongue Articulation Coach**, slow-motion *"Show How"* lip/tongue demonstrations, and live Web Speech API clarity scoring. |
| **📖 Story Time** | Four 4-scene illustrated call-and-response stories (*Barnaby Bear's Picnic*, *Ollie's Counting Rocket*, *Lily's Forest Walk*, *Captain Sam's Sea Adventure*) where Ollie reads aloud and pauses for the child to speak the missing word or number to advance the plot. |
| **📊 Parent Insights (Math-Gated)** | Protected behind a randomized math gate, featuring 4 scannable tabs: **Focus Next** (top 3 prioritized practice areas with offline parent tips), **Speech Log** (mastered vs. emerging phoneme tracking + copyable therapist/parent report), **Tracing** (fine-motor smoothness & stroke hesitation counts), and **Settings** (female voice selector, audio toggles, and one-click printable practice sheets). |

## 🧠 How It Works

* **Strict Sequential Multi-Stroke Validation:** Each character (`A–Z` and `1–30`) is decomposed into ordered stroke polylines with dense checkpoints from the numbered green start dot (`1`, `2`, `3`...) to the golden endpoint tip. Strokes must be traced sequentially to 100% completion before unlocking the next stroke or awarding a star, preventing accidental or premature completion.
* **Animated Articulation Profiles:** Maps every letter and number to one of six visual mouth/tongue postures (*bilabial pop, tongue-tip behind teeth, round lips forward, teeth on lower lip, gentle air stream,* and *open vowel*) so young learners can see how to shape each sound.
* **On-Device Speech & Child-Safe Fallbacks:** Uses the browser's native `SpeechRecognition` / `webkitSpeechRecognition` API to evaluate target phonemes and words locally without transmitting audio to a custom backend, paired with a kid-friendly **"I Said It!"** tap fallback for browsers without microphone permissions.
* **Natural Female Voice-Over & Synthesized SFX:** Automatically ranks available `window.speechSynthesis` voices to select warm, natural female voices with gentle early-childhood pacing, alongside Web Audio API synthesized chimes and celebration fanfare (zero external audio file dependencies).
* **Offline-First & Private by Design:** All stars, mastered letters/numbers, phoneme clarity scores, and stroke hesitation metrics persist locally in `localStorage` (`sprout_sound_progress_v2`), keeping children's learning data strictly on their own device.
* **One-Click Printable Worksheets:** Dynamically generates clean SVG dotted tracing sheets from the child's top **Focus Next** items using dedicated `@media print` stylesheets.

## 🚀 Running Locally or Deploying to GitHub Pages

1. **Run Locally:** Download `index.html` and open it directly in any modern desktop or tablet browser (Chrome, Edge, Safari, or Firefox).
2. **Deploy on GitHub Pages:**
   * Push `index.html` and `README.md` to the root of your GitHub repository.
   * Go to **Settings → Pages**, select your `main` branch and `/ (root)` folder, and click **Save**.
   * Your live interactive app will be published automatically with zero build configuration.
