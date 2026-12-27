### Fath Shahril

B.Eng. Computer Engineering (Honours) student at the Faculty of Electronics and Computer Technology and Engineering (FTKEK), Universiti Teknikal Malaysia Melaka (UTeM). My work focuses on CPU-only edge inference on ARM/Raspberry Pi, computer vision, audio signal processing, and embedded hardware integration for clinical decision-support prototypes.

#### Selected Project

**[SenseGuard](https://github.com/shimatta-ichigo/SenseGuard)** (`v0.1.0`, MIT License)  
Offline, non-invasive multi-modal behavioral screening research prototype running on Raspberry Pi 4 Model B (`8 GB`, `aarch64`):
- Combines four contactless modalities (eye gaze tracking, repetitive upper-body movement, child auditory reaction and vocal prosody, and dual-camera postural balance) via renormalized decision-level fusion (`0.30 / 0.30 / 0.25 / 0.15`).
- Pairs frozen pretrained edge models (`MediaPipe FaceLandmarker`, `BlazePose Lite`, `Silero VAD v5 ONNX`) with portable pure-NumPy JSON calibrators cross-validated across 9 public ASD/TD cohorts (deployed ROC-AUC: `0.8086` Gaze 1D, `0.7402` Movement, `0.6638` Audio RT, `0.6704` Balance RGB).
- Built with Starlette and Uvicorn ASGI binary WebSockets (`/ws/video`, `/ws`), a zero-scroll 16:9 clinical summary dashboard, per-station ZIP recording exports, Bluetooth Classic SPP (`/dev/rfcomm0`) 58 mm ESC/POS thermal receipt printing, and 64 automated tests verified in GitHub Actions CI.

#### Technical Stack

| Domain | Tools & Libraries |
| :--- | :--- |
| Languages | Python, JavaScript, HTML/CSS, Bash, PowerShell |
| ML & Signal Processing | MediaPipe, ONNX Runtime, scikit-learn, NumPy, SciPy, OpenCV, Librosa |
| Embedded & Backend | Raspberry Pi 4B (`aarch64`), Linux V4L2/ALSA/RFCOMM, Starlette, Uvicorn, WebSockets, ESC/POS |
