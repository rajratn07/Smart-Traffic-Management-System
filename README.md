🚦 AI-Based Smart Traffic Management System (YOLO + Pygame)
📌 Overview

This project is an AI-powered Smart Traffic Management System that uses computer vision and deep learning (YOLOv5) to detect vehicles and dynamically control traffic signals.

Unlike traditional fixed-timer systems, this solution:

Detects vehicles from images or webcam

Calculates traffic density using AI

Adjusts signal timing dynamically

Visualizes the entire traffic junction using Pygame simulation

🧠 Core Idea

Traffic signals should not run on fixed timers.

This system:

"Measures traffic → Decides timing → Controls signals → Visualizes live"

⚙️ Tech Stack

Python

OpenCV – Image processing

YOLOv5 (PyTorch) – Vehicle detection

Pygame – Traffic signal simulation UI

Tkinter – File selection GUI

🚀 Features
🤖 AI Vehicle Detection

Uses YOLOv5 pretrained model

Detects:

Cars 🚗

Bikes 🏍️

Buses 🚌

Trucks 🚛

📸 Multiple Input Modes

📷 Webcam capture (real-time)

🖼️ Upload 4 road images (North, East, South, West)

⏱️ Dynamic Signal Timing

Time calculated based on vehicle count:

More vehicles → More green time

Less traffic → Faster switching

Constraints:

Minimum time: 5 sec

Maximum time: 20 sec

🖥️ Advanced Visualization (Pygame)

Realistic 4-way intersection

Traffic lights (Red, Yellow, Green)

Lane markings & crosswalks

Direction arrows

Live timer display

Vehicle count per lane

📊 Traffic Analytics Panel

Total vehicles detected

Number of signal cycles completed

Real-time updates

🔄 How It Works

User selects input mode:

Webcam OR image upload

System captures 4 directions:

North, East, South, West

Each image is processed using YOLO:

Detects vehicles

Counts them

Timer is calculated:

time = vehicles × 1.5 sec (bounded between 5–20 sec)

Traffic signals run dynamically:

One lane green at a time

Others remain red

Everything is visualized using Pygame

📂 Project Structure
Smart-Traffic-Management/
│── main.py                # Full system (AI + Simulation)
│── yolov5 model (auto-loaded)
│── assets/ (optional)
│── README.md
▶️ Installation & Setup
1️⃣ Clone Repo
git clone[ https://github.com/ganeshingale96/Smart-traffic-managment-TY-project-
cd Smart-traffic-managment-TY-project-](https://github.com/rajratn07/Smart-Traffic-Management-System.git)

2️⃣ Install Dependencies
pip install pygame opencv-python torch torchvision numpy
3️⃣ Run the Project
python main.py
🧪 Usage Instructions

After running:

Step 1: Choose input
1 → Webcam capture
2 → Upload 4 images
Step 2:

If webcam:

Press S to capture each direction

If images:

Select exactly 4 images

📊 Example Output

North: 12 vehicles → 18 sec

East: 5 vehicles → 7.5 sec

South: 20 vehicles → 20 sec (max cap)

West: 3 vehicles → 5 sec (min cap)

🔥 Unique Selling Points (Important for Recruiters)

Combines AI + Simulation + Real-world problem

Uses YOLO (industry-level model)

Includes UI visualization (Pygame) → rare in student projects

Practical Smart City application

🔮 Future Improvements

🚑 Emergency vehicle priority system

📡 Live CCTV integration

☁️ Cloud dashboard for monitoring

📱 Mobile app integration

🧠 Reinforcement learning for smarter signals

👨‍💻 Author

Ganesh Ingale

Data Analyst | Python Developer

Focused on real-world AI solutions

⭐ Final Note

This project demonstrates how AI can replace traditional traffic systems with intelligent, adaptive decision-making — a key component of future smart cities.
