# 🎨 Air Canvas using Hand Gestures

An interactive **Air Canvas** application that lets users draw in the air using **hand gestures**, powered by **OpenCV**, **MediaPipe**, and **NumPy**. The webcam captures hand movements, and drawings appear on a virtual canvas in real time.

---

## 🚀 Features

- 🖐️ Real-time hand tracking using MediaPipe
- ✏️ Draw using **index finger**
- 🎨 Color selection using **index + middle finger**
- 🧽 Eraser mode
- 🖼️ On-screen color palette
- ⌨️ Keyboard controls for clearing and exiting

---

## 🛠️ Tech Stack

- Python
- OpenCV
- MediaPipe
- NumPy

---

## 📂 Project Structure

Air-Canvas/
│── air_canvas.py
│── README.md

yaml
Copy code

---

## ⚙️ Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2️⃣ Install dependencies
bash
Copy code
pip install opencv-python mediapipe numpy
▶️ How to Run
bash
Copy code
python air_canvas.py
Make sure your webcam is connected and accessible.

🖐️ Gesture Controls
Gesture	Action
☝️ Index Finger	Draw
☝️✌️ Index + Middle Finger	Select color
Black color	Eraser
C key	Clear canvas
Q key	Quit application

🧠 How It Works
MediaPipe detects hand landmarks in real time

Finger positions determine drawing or selection mode

OpenCV renders drawings on a virtual canvas

Canvas is merged with live video feed for smooth visuals

📸 Output
Live video with hand landmarks

Virtual canvas overlay

Dynamic color switching and erasing

📌 Notes
Empty folders are not tracked by Git (README fixes this)

Works best in good lighting conditions

Single-hand detection optimized for performance

👨‍💻 Author
Manoj R
Engineering Student | Computer Vision & AI Enthusiast

📜 License
This project is open-source and free to use for educational purposes.

yaml
Copy code

---

## ✅ Next Step (Git Push Reminder)
```bash
git add README.md
git commit -m "Added README for Air Canvas project"
git push origin main
