# Virtual Museum with AI Tour Guide

## 📜 Overview
The **Virtual Museum** is an interactive AI-powered experience where users can explore different themed museum rooms, including the **Library, Research Room, and Cultural Floor**. The project features an AI **ChatGPT-based tour guide**, which assists visitors by answering questions, providing artifact details, and even navigating them through different rooms.

## 🚀 Features
- **AI Tour Guide** powered by ChatGPT
- **Voice Interaction** using TTS for realistic speech responses
- **Dynamic Room Navigation** via buttons or AI commands
- **3D Artifact Viewer** with PyQt5 & Sketchfab integration
- **Immersive UI** with smooth transitions and elegant design
- **Background Ambient Music & Sound Effects** for realism
- **Future Scope:** AR/VR integration, interactive quizzes, and user authentication

## 🛠️ Tech Stack
- **Python (Tkinter)** - GUI development
- **OpenAI API** - AI-powered chatbot
- **pyttsx3** - Offline text-to-speech responses
- **PyQt5 & Sketchfab** - 3D model integration
- **Pillow** - Image handling

## 📂 Project Structure
```
/Virtual-Museum
│── museum.py             # Lobby + AI tour guide (start here)
│── library_room.py       # Library
│── research_room.py      # Research Room
│── cultural_floor.py     # Cultural Floor
│── indian_history.py     # Indian history artifacts
│── ancient-artifacts.py  # Ancient artifacts gallery
│── mughal_empire.py      # 3D Mughal model (PyQt5 + Sketchfab)
│── *.jpg                 # Artifact images
│── requirements.txt
```

## 🎮 Getting Started
1. **Clone the Repository**
   ```sh
   git clone https://github.com/Shaurya-Sanil/Virtual-Museum.git
   cd Virtual-Museum
   ```
2. **Install Dependencies**
   ```sh
   pip install -r requirements.txt
   ```
3. **Set your OpenAI API key**
   ```sh
   set OPENAI_API_KEY=your_key_here      # Windows
   export OPENAI_API_KEY=your_key_here   # macOS / Linux
   ```
4. **Run the Virtual Museum**
   ```sh
   python museum.py
   ```


## 🤝 Contributing
Contributions are welcome! Feel free to submit pull requests or open issues.


---
**Created by Shaurya Sanil**
