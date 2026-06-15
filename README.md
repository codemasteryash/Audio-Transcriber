# 🎙️ Audio Transcriber

<div align="center">

![Java](https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge\&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring-Boot-6DB33F?style=for-the-badge\&logo=springboot\&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=for-the-badge\&logo=openai)
![Whisper](https://img.shields.io/badge/Whisper-Speech--to--Text-success?style=for-the-badge)

# 🎧 Audio Transcriber

### AI Powered Audio → Text Conversion Using OpenAI Whisper

Convert uploaded audio files into accurate text transcripts using a **Java Spring Boot backend** integrated with **OpenAI Whisper API**.

</div>

---

# 📖 Overview

**Audio Transcriber** is a backend application developed using **Java + Spring Boot** that accepts audio uploads and generates text transcriptions through **OpenAI Whisper**.

The application focuses on building a clean backend architecture for integrating AI-powered speech recognition.

---

# ✨ Features

## 🎙 Audio Transcription

* Upload audio files
* Convert speech into text
* Fast response generation
* Clean API responses

---

## ⚡ Backend Processing

* RESTful APIs
* File upload support
* Structured architecture
* Error handling

---

## 🧠 AI Integration

* OpenAI API integration
* Whisper speech recognition
* Automated text extraction

---

## 🔒 Secure Configuration

* Environment-based API keys
* CORS configuration
* Externalized properties

---

# 🔄 Application Flow

```text id="9gm8ua"
Upload Audio
      ↓
Spring Boot Backend
      ↓
TranscriptionController
      ↓
OpenAI Whisper API
      ↓
Generate Transcript
      ↓
Return Response
```

---

# 🛠 Tech Stack

| Layer           | Technology  |
| --------------- | ----------- |
| Backend         | Java        |
| Framework       | Spring Boot |
| API Integration | OpenAI API  |
| AI Model        | Whisper     |
| Configuration   | WebConfig   |
| Build Tool      | Maven       |

---

# 📂 Project Structure

```bash id="jlwm6g"
audio-transcriber/
│
├── src/
│   └── main/
│       ├── java/
│       │
│       │   └── com/
│       │       └── yourpackage/
│       │
│       │           ├── Application.java
│       │           │
│       │           ├── controller/
│       │           │   └── TranscriptionController.java
│       │           │
│       │           └── config/
│       │               └── WebConfig.java
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
└── README.md
```

---

# 🧩 Project Components

| Component                      | Description                      |
| ------------------------------ | -------------------------------- |
| `Application.java`             | Starts Spring Boot application   |
| `TranscriptionController.java` | Handles transcription endpoints  |
| `WebConfig.java`               | Configures CORS and web settings |
| `application.properties`       | Stores application configuration |
| `pom.xml`                      | Manages project dependencies     |

---

# ⚙️ Installation

### Clone Repository

```bash id="e7hb11"
git clone https://github.com/codemasteryash/audio-transcriber.git
```

### Move Into Project

```bash id="75u5bc"
cd audio-transcriber
```

### Install Dependencies

```bash id="h56cvm"
mvn clean install
```

---

# 🔑 Configure OpenAI API Key

Create environment variable:

```env id="lsg9c9"
OPENAI_API_KEY=your_openai_key
```

Or inside:

```properties id="gq1wlm"
src/main/resources/application.properties
```

Example:

```properties id="w0r8ik"
openai.api.key=YOUR_KEY
```

---

# ▶ Run Application

```bash id="2a0l67"
mvn spring-boot:run
```

Server:

```text id="tm4d0m"
http://localhost:8080
```

---

# 📡 API Endpoint

## Transcribe Audio

```http id="4mjlwm"
POST /transcribe
```

### Request

```text id="8vexn6"
multipart/form-data
audio=file.mp3
```

### Response

```json id="wl2p4e"
{
  "transcription":
  "Hello, welcome to Audio Transcriber."
}
```

---

# 🧪 Testing

Use:

* Postman
* Thunder Client
* Curl

Example:

```bash id="ltm6cx"
curl -X POST \
-F "audio=@sample.mp3" \
http://localhost:8080/transcribe
```

---

# 🎯 Learning Outcomes

Through this project:

✅ Spring Boot Backend Development
✅ REST API Design
✅ Multipart File Upload
✅ OpenAI Integration
✅ AI Application Development
✅ Backend Architecture

---

# 🌟 Future Improvements

* 🌍 Multi-language Support
* ⏱ Timestamp Generation
* 📄 Export Transcript
* 🔊 Speaker Detection
* ☁ Cloud Storage
* 📊 Dashboard
* 🖥 Frontend UI

---

# 🏗 Architecture

```text id="mzqv7d"
Client
 ↓
REST API
 ↓
Spring Boot
 ↓
OpenAI API
 ↓
Whisper
 ↓
Transcription Result
```

---

# 👨‍💻 Developer

## Yash Gupta

💻 Full Stack Java Developer

GitHub
https://github.com/codemasteryash

---

# ⭐ Support

If you found this useful:

⭐ Star the repository
🍴 Fork the project
📢 Share with others

---

<div align="center">

# 🎙️ Audio Transcriber

### Transforming voice into text using AI.

Made with ❤️ by Yash Gupta

</div>
