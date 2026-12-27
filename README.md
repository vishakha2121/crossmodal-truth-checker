# Multimodal Contradiction Detection System
### AI-Powered Cross-Modal Evidence Analysis and Contradiction Reasoning

<p align="center">

**An intelligent multimodal AI system that analyzes text, images, audio, and video evidence to identify factual inconsistencies, detect contradictions, and generate explainable evidence-based reports.**

</p>

---

## 1. Project Overview

The **Multimodal Contradiction Detection System** is an AI-powered application designed to identify inconsistencies and contradictions across multiple types of evidence.

In real-world scenarios, information is often available in different formats. A written statement may describe an event differently from what appears in an image, an audio recording, or video footage.

Traditional information-processing systems generally analyze individual data formats independently. However, understanding whether multiple sources agree or disagree requires cross-modal reasoning.

This project addresses that challenge by combining multimodal AI capabilities with an intelligent contradiction detection engine.

The system accepts four primary input modalities:

- **Text:** Written statements, claims, descriptions, and factual information.
- **Images:** Photographs, screenshots, and visual evidence.
- **Audio:** Audio recordings that can be transcribed and analyzed.
- **Video:** Video evidence analyzed through extracted frames and audio.

Using Google's Gemini API, the application extracts meaningful information from each modality, identifies factual claims, compares the extracted information, and generates a structured contradiction analysis report.

The final output includes:

- Overall contradiction verdict.
- Pair-wise modality comparison.
- Extracted factual claims.
- Contradiction confidence scores.
- AI-generated explanations.
- Evidence summaries.
- Analysis history.
- Structured analysis reports.

The project is designed as a CPU-friendly application. Computationally intensive AI processing is handled through the Gemini API rather than requiring locally hosted GPU-based models.

---

## 2. Problem Statement

Information inconsistencies are common when evidence is collected from different sources.

Consider the following example:

A person reports that a vehicle involved in an incident was red. However, the photograph shows a blue vehicle, while the audio recording repeats the original statement.

A human investigator would need to manually inspect each source and compare the information.

This process can become time-consuming when dealing with multiple files and different evidence formats.

### Challenges Addressed

1. Information is distributed across multiple modalities.
2. Individual evidence sources may contain conflicting claims.
3. Manual cross-modal comparison requires considerable effort.
4. Identifying the exact source of a contradiction can be difficult.
5. Evidence analysis requires understandable explanations rather than simple binary predictions.
6. Multiple evidence sources need to be organized into a unified report.

### Proposed Solution

The proposed system provides a unified AI-powered interface that:

1. Accepts multimodal evidence.
2. Analyzes each input independently.
3. Extracts relevant factual claims.
4. Normalizes extracted information.
5. Compares claims across available modalities.
6. Identifies potential contradictions.
7. Generates confidence estimates and explanations.
8. Stores analysis results in an SQL database.

---

## 3. Project Objectives

The primary objectives are:

- Develop a multimodal evidence analysis platform.
- Integrate text, image, audio, and video processing.
- Use Gemini API for AI-powered understanding.
- Extract factual claims from different input sources.
- Implement pair-wise contradiction detection.
- Generate explainable AI analysis reports.
- Calculate confidence scores for identified inconsistencies.
- Build a responsive React-based interface.
- Develop a structured Python FastAPI backend.
- Store analysis history using SQLite.
- Provide REST API endpoints for application functionality.
- Maintain a lightweight architecture suitable for CPU-only systems.

---

## 4. Supported Input Modalities

### 4.1 Text Analysis

Text analysis processes written statements and extracts factual claims.

Examples:

- Incident descriptions.
- Witness statements.
- News statements.
- Written reports.
- Descriptions of objects or events.

Example input:

"The car involved in the incident was red."

Expected extracted information:

- Subject: Car.
- Attribute: Color.
- Value: Red.
- Claim: The vehicle was red.

The extracted claims are subsequently compared against information obtained from other modalities.

### 4.2 Image Analysis

Image analysis uses Gemini's vision capabilities to understand visual evidence.

Supported inputs include:

- JPG.
- JPEG.
- PNG.
- Other supported image formats, depending on backend validation.

Example:

An uploaded photograph contains a blue vehicle.

The AI system identifies:

- Main objects.
- Visible attributes.
- Object colors.
- Relevant scene information.
- Potential factual claims.

Extracted claim:

"The visible vehicle appears to be blue."

The claim can then be compared against written statements or audio transcripts.

### 4.3 Audio Analysis

Audio analysis processes recordings to extract spoken information.

Example:

Audio statement:

"I saw a red car near the building."

The audio processing service uses Gemini API capabilities to analyze the recording and extract relevant spoken claims.

Possible outputs:

- Audio summary.
- Transcribed speech.
- Identified entities.
- Extracted factual statements.
- Relevant contextual information.

The extracted claims are compared against text, image, and video evidence.

### 4.4 Video Analysis

Video analysis combines visual and audio information.

The backend uses FFmpeg to process supported video files.

Processing workflow:

1. Receive the uploaded video.
2. Validate the video format and file size.
3. Extract representative video frames.
4. Extract the audio track when available.
5. Analyze visual frames using Gemini.
6. Analyze extracted audio.
7. Generate video-related factual claims.
8. Compare these claims against other modalities.

The system can identify inconsistencies between video evidence and written or spoken statements.

---

## 5. Example: Multimodal Contradiction Detection

Consider the following evidence:

| Modality | Evidence |
|---|---|
| Text | The car was red. |
| Image | The car appears blue. |
| Audio | The speaker says the car was red. |
| Video | The vehicle appears blue. |

### Expected Analysis

The system extracts claims from each available modality and performs pair-wise comparisons.

| Comparison | Result |
|---|---|
| Text vs Image | Potential contradiction |
| Text vs Audio | Consistent |
| Text vs Video | Potential contradiction |
| Image vs Audio | Potential contradiction |
| Image vs Video | Consistent |
| Audio vs Video | Potential contradiction |

### Expected Final Report

**Overall Verdict:** Potential contradiction detected.

**Consistent Evidence Group:**
- Text
- Audio

**Conflicting Evidence Group:**
- Image
- Video

**Explanation:**

The written statement and audio recording indicate that the vehicle was red. However, the visual evidence appears to show a blue vehicle. This creates a potential inconsistency between the textual/audio evidence and visual evidence.

The final result should also indicate uncertainty where image quality, lighting, object identification, timing, or other contextual factors could affect interpretation.

*Note: This is an illustrative example. Actual results depend on the uploaded evidence and AI analysis.*

---

## 6. System Architecture

The application follows a modular client-server architecture.

### High-Level Architecture

```text
                 MULTIMODAL CONTRADICTION DETECTION
                              |
                              |
                    REACT FRONTEND
                              |
                  User Upload Interface
                              |
                  REST API Communication
                              |
                              v
                    FASTAPI BACKEND
                              |
              +---------------+---------------+
              |               |               |
          TEXT SERVICE   IMAGE SERVICE   AUDIO SERVICE
              |               |               |
              +---------------+---------------+
                              |
                       VIDEO SERVICE
                              |
                              v
                    GEMINI API CLIENT
                              |
                 Multimodal AI Understanding
                              |
                              v
                   CLAIM EXTRACTION
                              |
                    CLAIM NORMALIZATION
                              |
                              v
                  CONTRADICTION ENGINE
                              |
                 Pair-Wise Comparisons
                              |
                  Confidence Estimation
                              |
                  Explanation Generation
                              |
                              v
                      REPORT BUILDER
                              |
                              v
                       SQLITE DATABASE
                              |
                              v
                    ANALYSIS DASHBOARD
```

### Architecture Components

**Frontend Layer**

Responsible for user interaction, file uploads, analysis progress, results visualization, and history management.

**API Layer**

Handles communication between the React frontend and Python backend.

**Processing Layer**

Contains individual services for text, image, audio, and video processing.

**AI Integration Layer**

Communicates with the Gemini API for multimodal understanding and reasoning.

**Contradiction Engine**

Compares extracted claims and identifies potential inconsistencies.

**Database Layer**

Stores analysis records, modality information, contradiction results, and uploaded file metadata.

---

## 7. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Programming Language | Python 3.10+ | Backend development |
| Frontend | React 18 | User interface |
| Frontend Tooling | Vite | Development and build tooling |
| Styling | Tailwind CSS | Responsive styling |
| Backend Framework | FastAPI | REST API development |
| API Server | Uvicorn | ASGI server |
| AI Integration | Google Gemini API | Multimodal AI analysis |
| AI SDK | google-genai | Gemini API communication |
| ORM | SQLAlchemy 2.0 | Database operations |
| Database | SQLite | Persistent storage |
| Validation | Pydantic v2 | Request and response validation |
| Video Processing | FFmpeg | Frame and audio extraction |
| HTTP Client | Axios | Frontend API communication |
| Routing | React Router | Frontend navigation |
| Animations | Framer Motion | UI animations |
| Icons | Lucide React | Interface icons |
| Testing | Pytest | Backend testing |
| Version Control | Git | Source code management |
| Repository Hosting | GitHub | Project hosting |

---

## 8. Backend Architecture

The backend is developed using Python and FastAPI.

It follows a modular architecture that separates API routing, business logic, AI processing, database operations, and utility functions.

### Core Backend Modules

**1. Gemini Client**

Responsible for communicating with Google's Gemini API.

Responsibilities:

- API configuration.
- Model initialization.
- Request management.
- Response handling.
- Error handling.
- Multimodal input processing.

**2. Text Service**

Extracts factual claims and relevant information from written content.

**3. Image Service**

Analyzes uploaded images and identifies visual attributes and claims.

**4. Audio Service**

Processes audio recordings and extracts spoken information.

**5. Video Service**

Coordinates video frame extraction, audio extraction, and multimodal analysis.

**6. Claim Extractor**

Converts modality-specific outputs into a consistent claim representation.

**7. Contradiction Engine**

Compares extracted claims and identifies inconsistencies.

**8. Report Builder**

Combines the analysis outputs into a structured final report.

---

## 9. Contradiction Detection Methodology

The contradiction detection engine is the central component of the application.

It follows a structured analysis pipeline.

### Step 1: Evidence Collection

The backend receives the available input modalities.

### Step 2: Independent Modality Analysis

Each modality is analyzed independently using its corresponding service.

### Step 3: Claim Extraction

The AI extracts factual claims from each evidence source.

Example:

```json
{
  "modality": "text",
  "claims": [
    {
      "subject": "car",
      "attribute": "color",
      "value": "red"
    }
  ]
}
```

### Step 4: Claim Normalization

Claims are converted into a common representation.

Normalization considers:

- Subject identification.
- Attribute identification.
- Value extraction.
- Semantic similarity.
- Contextual information.
- Uncertainty.

### Step 5: Pair-Wise Comparison

The contradiction engine compares all available modality pairs.

For four available modalities, the maximum number of unique pair-wise comparisons is:

C(4,2) = 6

These comparisons include:

- Text vs Image.
- Text vs Audio.
- Text vs Video.
- Image vs Audio.
- Image vs Video.
- Audio vs Video.

The engine should also support cases where only two or three modalities are provided.

### Step 6: Contradiction Classification

Each comparison can produce one of three outcomes:

- **Contradiction:** Evidence contains conflicting claims.
- **Consistent:** Evidence supports compatible claims.
- **Inconclusive:** Evidence is insufficient or cannot be reliably compared.

### Step 7: Confidence Estimation

The system generates confidence estimates for individual comparisons and the overall analysis.

Confidence should be interpreted as an AI-generated estimate, not a statistically calibrated probability unless separately validated.

### Step 8: Explanation Generation

The system generates human-readable explanations describing:

- Which claims were compared.
- Which sources disagree.
- What the inconsistency is.
- Why the system identified the inconsistency.
- What limitations or uncertainties remain.

### Step 9: Report Generation

All results are combined into a structured analysis report and saved in the database.

---

## 10. Database Design

The application uses SQLite for persistent storage.

SQLite is suitable for this project because it is lightweight, requires no separate database server, and works efficiently for local development and experimentation.

### Table 1: analyses

Stores the main analysis record.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| title | TEXT | Analysis title |
| verdict | TEXT | Overall analysis verdict |
| overall_confidence | REAL | Overall confidence estimate |
| summary | TEXT | AI-generated summary |
| created_at | DATETIME | Creation timestamp |

### Table 2: modalities

Stores individual modality information.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| analysis_id | INTEGER | Foreign key |
| modality_type | TEXT | Text, image, audio, or video |
| file_path | TEXT | Stored file path |
| raw_content | TEXT | Original content or transcript |
| extracted_claims | TEXT | Extracted claims in JSON format |
| description | TEXT | AI-generated description |
| confidence | REAL | Modality confidence estimate |

### Table 3: contradictions

Stores pair-wise comparison results.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| analysis_id | INTEGER | Foreign key |
| modality_a | TEXT | First modality |
| modality_b | TEXT | Second modality |
| is_contradiction | BOOLEAN | Contradiction status |
| confidence | REAL | Comparison confidence |
| explanation | TEXT | Reasoning explanation |
| claim_a | TEXT | First extracted claim |
| claim_b | TEXT | Second extracted claim |

### Table 4: file_assets

Stores uploaded file metadata.

| Column | Type | Description |
|---|---|---|
| id | INTEGER | Primary key |
| analysis_id | INTEGER | Related analysis |
| original_name | TEXT | Original filename |
| stored_name | TEXT | Internal stored filename |
| mime_type | TEXT | File MIME type |
| size_bytes | INTEGER | File size |
| uploaded_at | DATETIME | Upload timestamp |

---

## 11. REST API Documentation

The FastAPI backend exposes REST endpoints for application operations.

### Health Check

**GET** `/api/health`

Checks backend availability.

Example response:

```json
{
  "status": "ok"
}
```

### Analyze Evidence

**POST** `/api/analyze`

Accepts multimodal evidence through multipart form data.

Supported fields:

- title
- text
- image
- audio
- video

The endpoint processes available modalities and returns an analysis report.

### Retrieve Analysis History

**GET** `/api/analyses`

Returns previously completed analyses.

Optional query parameters:

- limit
- offset

### Retrieve Single Analysis

**GET** `/api/analyses/{id}`

Returns detailed information about a specific analysis.

### Delete Analysis

**DELETE** `/api/analyses/{id}`

Deletes a selected analysis and its associated records according to the application's deletion policy.

### Download Analysis Report

**GET** `/api/analyses/{id}/report`

Returns a downloadable JSON analysis report.

### Access Uploaded Files

**GET** `/uploads/{path}`

Provides access to stored files when permitted by the backend's file-serving configuration.

---

## 12. Frontend Application

The frontend is developed using React, Vite, and Tailwind CSS.

The interface is designed to make multimodal evidence analysis easy to understand and operate.

### Main Application Pages

**1. Home Page**

Includes:

- Project introduction.
- Main features.
- Supported modalities.
- Analysis overview.
- Start analysis button.

**2. Analyze Page**

Provides four input sections:

- Text input.
- Image upload.
- Audio upload.
- Video upload.

Users can provide any supported combination of evidence.

**3. Results Page**

Displays:

- Overall verdict.
- Confidence score.
- Extracted claims.
- Modality-specific summaries.
- Contradiction matrix.
- AI-generated explanations.
- Evidence timeline.

**4. History Page**

Displays previous analyses with:

- Analysis title.
- Creation date.
- Overall verdict.
- Confidence estimate.
- Quick access to detailed results.

### Reusable UI Components

The frontend contains reusable components for:

- Upload zones.
- File previews.
- Modality cards.
- Result dashboards.
- Confidence indicators.
- Contradiction matrices.
- Timeline visualizations.
- History cards.
- Notifications.
- Loading indicators.

### UI Design Philosophy

The application uses a modern dark glassmorphism design.

Design characteristics:

- Deep navy background.
- Cyan and purple gradient accents.
- Glass-effect cards.
- Responsive layouts.
- Clear visual distinction between contradiction and consistency.
- Smooth transitions.
- Interactive analysis dashboards.

---

## 13. Project Folder Structure

The proposed application structure is:

```text
multimodal-contradiction-detector/
│
├── README.md
├── .gitignore
├── .env.example
│
├── backend/
│   ├── requirements.txt
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   │
│   ├── app/
│   │   ├── models/
│   │   │   ├── analysis.py
│   │   │   ├── modality.py
│   │   │   ├── contradiction.py
│   │   │   └── file_asset.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── analysis.py
│   │   │   ├── modality.py
│   │   │   ├── contradiction.py
│   │   │   └── common.py
│   │   │
│   │   ├── routers/
│   │   │   ├── analyze.py
│   │   │   ├── analyses.py
│   │   │   ├── health.py
│   │   │   └── uploads.py
│   │   │
│   │   ├── services/
│   │   │   ├── gemini_client.py
│   │   │   ├── text_service.py
│   │   │   ├── image_service.py
│   │   │   ├── audio_service.py
│   │   │   ├── video_service.py
│   │   │   ├── claim_extractor.py
│   │   │   ├── contradiction_engine.py
│   │   │   └── report_builder.py
│   │   │
│   │   ├── utils/
│   │   │   ├── file_handler.py
│   │   │   ├── media_processor.py
│   │   │   ├── validators.py
│   │   │   └── logger.py
│   │   │
│   │   └── prompts/
│   │       ├── text_prompt.py
│   │       ├── image_prompt.py
│   │       ├── audio_prompt.py
│   │       ├── video_prompt.py
│   │       └── contradiction_prompt.py
│   │
│   ├── db/
│   │   ├── schema.sql
│   │   └── seed.py
│   │
│   ├── uploads/
│   │   ├── texts/
│   │   ├── images/
│   │   ├── audios/
│   │   ├── videos/
│   │   └── frames/
│   │
│   ├── sample_data/
│   │
│   └── tests/
│       ├── test_api.py
│       ├── test_contradiction.py
│       └── test_gemini.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   ├── public/
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       ├── components/
│       │   ├── layout/
│       │   ├── upload/
│       │   ├── results/
│       │   ├── history/
│       │   └── ui/
│       │
│       ├── pages/
│       ├── hooks/
│       ├── context/
│       ├── utils/
│       └── assets/
│
└── docs/
    ├── API.md
    ├── ARCHITECTURE.md
    ├── SETUP.md
    ├── DEMO_SCRIPT.md
    └── screenshots/
```

---

## 14. Installation and Setup

### Prerequisites

Install the following software:

| Software | Recommended Version |
|---|---|
| Python | 3.10 or above |
| Node.js | 18 or above |
| npm | Compatible with Node.js |
| Git | Latest stable version |
| FFmpeg | Supported stable release |

A Google Gemini API key is also required.

Get an API key from:

https://aistudio.google.com/app/apikey

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/crossmodal-truth-checker.git

cd crossmodal-truth-checker
```

### Step 2: Backend Setup

Navigate to the backend directory.

```bash
cd backend
```

Create a Python virtual environment.

```bash
python -m venv venv
```

Activate the environment on Windows:

```powershell
venv\Scripts\activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key_here

DATABASE_URL=sqlite:///./db/contradiction.db

MAX_UPLOAD_SIZE_MB=50

DEBUG=True
```

Replace the placeholder with your actual Gemini API key.

Never commit your real API key to GitHub.

### Step 4: Start the Backend

```bash
uvicorn main:app --reload
```

Backend URL:

http://127.0.0.1:8000

Swagger API documentation:

http://127.0.0.1:8000/docs

### Step 5: Frontend Setup

Open another terminal.

Navigate to the frontend directory.

```bash
cd frontend
```

Install dependencies.

```bash
npm install
```

Configure the frontend environment.

Create a `.env` file:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start the frontend development server.

```bash
npm run dev
```

Frontend URL:

http://localhost:5173

---

## 15. Application Workflow

The complete application workflow follows these stages:

**Stage 1: User Input**

The user provides written statements, images, audio recordings, or video evidence.

**Stage 2: File Validation**

The backend validates file types, file sizes, and supported formats.

**Stage 3: Evidence Processing**

The appropriate modality-specific service processes each input.

**Stage 4: Gemini Analysis**

Gemini API analyzes the content and extracts relevant factual claims.

**Stage 5: Claim Normalization**

Extracted claims are transformed into a common structure.

**Stage 6: Contradiction Detection**

The contradiction engine performs pair-wise comparisons.

**Stage 7: Confidence Estimation**

The system estimates confidence for identified inconsistencies.

**Stage 8: Explanation Generation**

The AI generates understandable explanations for each comparison.

**Stage 9: Database Storage**

The analysis, modality results, and comparison results are saved in SQLite.

**Stage 10: Results Visualization**

The React frontend displays the final analysis dashboard.

---

## 16. Testing Strategy

Testing ensures that the individual services and complete application work correctly.

### Backend Testing

Use Pytest to test:

- API availability.
- File validation.
- Text claim extraction.
- Image processing.
- Audio processing.
- Video processing.
- Contradiction classification.
- Database operations.
- Error handling.

### Contradiction Engine Testing

Example scenarios:

| Test Case | Expected Outcome |
|---|---|
| Red car vs red car | Consistent |
| Red car vs blue car | Potential contradiction |
| Audio says red, text says red | Consistent |
| Image unclear | Inconclusive |
| No matching claims | Inconclusive |
| Compatible descriptions | Consistent |

### API Testing

Test all available endpoints using:

- Swagger UI.
- Postman.
- Pytest TestClient.

### Integration Testing

Verify that:

1. Files upload successfully.
2. Gemini API requests execute correctly.
3. Extracted claims are returned.
4. Contradiction comparisons are generated.
5. Results are stored in SQLite.
6. The frontend displays the correct report.

External API tests should use mocks where possible to avoid unnecessary API usage.

---

## 17. Error Handling and Reliability

The application should handle failures gracefully.

Important scenarios include:

- Invalid file formats.
- Files exceeding upload limits.
- Empty input.
- Gemini API errors.
- Network interruptions.
- Unsupported media formats.
- FFmpeg processing errors.
- Database failures.
- Missing environment variables.
- Malformed AI responses.

Recommended implementation practices:

- Validate inputs before processing.
- Use structured error responses.
- Apply appropriate request timeouts.
- Handle API rate limits.
- Log processing failures.
- Avoid exposing API keys.
- Preserve useful analysis status information.
- Prevent incomplete results from being presented as successful analyses.

---

## 18. Security Considerations

Security is important because the application handles user-provided evidence.

Recommended safeguards:

1. Keep Gemini API credentials in environment variables.
2. Never upload `.env` files to GitHub.
3. Validate file extensions and MIME types.
4. Generate unique internal filenames.
5. Restrict file sizes.
6. Sanitize user-provided filenames.
7. Prevent path traversal attacks.
8. Restrict access to uploaded files.
9. Avoid exposing sensitive information in logs.
10. Implement appropriate deletion policies.
11. Apply API request validation.
12. Configure CORS for trusted frontend origins.

Uploaded evidence may contain private or sensitive information. Users should only submit material they are authorized to process.

---

## 19. CPU-Friendly Design

This project is designed to work on systems without dedicated GPUs.

The application avoids requiring large locally hosted deep-learning models.

Instead:

- Gemini API performs multimodal AI analysis.
- FastAPI handles backend processing.
- SQLite provides lightweight persistent storage.
- FFmpeg performs media preprocessing.
- React handles frontend rendering.

This architecture reduces local computational requirements.

However, video extraction, large file uploads, and concurrent processing can still consume CPU, memory, and disk space.

---

## 20. Limitations

The system is an experimental AI-assisted contradiction detection platform.

Important limitations include:

- Gemini API availability and rate limits.
- Dependence on internet connectivity.
- Possible errors in AI-generated claims.
- Audio transcription inaccuracies.
- Image quality limitations.
- Video frame sampling limitations.
- Contextual ambiguity.
- Difficulty distinguishing genuine contradictions from differences in perspective or timing.
- Confidence estimates may not be statistically calibrated.
- Visual appearance alone cannot establish every real-world fact.

A difference between two statements does not automatically mean that one source is false.

For example, a vehicle may appear red under one lighting condition and a different shade in another image.

The system should therefore distinguish between contradiction, consistency, and inconclusive evidence.

Its outputs should be treated as decision-support information rather than definitive proof.

---

## 21. Future Enhancements

Potential future improvements include:

### Advanced AI Reasoning

- Better semantic claim matching.
- Context-aware contradiction classification.
- Temporal reasoning.
- Entity relationship analysis.
- Improved uncertainty estimation.

### Advanced Video Intelligence

- Scene segmentation.
- Event-level analysis.
- Object tracking.
- Timestamp-based evidence comparison.
- More comprehensive audio-video alignment.

### Advanced Reporting

- PDF report generation.
- Evidence source references.
- Visual comparison reports.
- Downloadable analysis summaries.
- Detailed audit history.

### Application Improvements

- User authentication.
- Role-based access control.
- Cloud deployment.
- PostgreSQL support.
- Background processing with Celery or a similar task queue.
- Redis-based caching.
- Analysis status tracking.
- Batch evidence processing.

### AI Evaluation

- Benchmark datasets.
- Precision and recall evaluation.
- Contradiction detection accuracy.
- Human evaluation.
- Confidence calibration.
- Comparison against manually annotated evidence.

---

## 22. Expected Project Outcomes

The intended outcome is a working multimodal application capable of:

- Accepting four different evidence modalities.
- Analyzing available evidence using Gemini API.
- Extracting factual claims.
- Comparing claims across modalities.
- Identifying potential contradictions.
- Producing structured explanations.
- Estimating confidence.
- Maintaining analysis history.
- Providing an interactive dashboard.

The project demonstrates how multimodal AI, API-based intelligence, backend engineering, database management, and modern frontend development can be combined into a practical software application.

---

## 23. Project Development Roadmap

| Phase | Development Activity |
|---|---|
| Phase 1 | Project initialization and environment setup |
| Phase 2 | FastAPI backend development |
| Phase 3 | SQLite database integration |
| Phase 4 | Gemini API integration |
| Phase 5 | Text and image analysis |
| Phase 6 | Audio and video processing |
| Phase 7 | Claim extraction and normalization |
| Phase 8 | Contradiction detection engine |
| Phase 9 | REST API development |
| Phase 10 | React frontend development |
| Phase 11 | Results dashboard and history |
| Phase 12 | Integration testing |
| Phase 13 | Documentation and final polishing |

---

## 24. Running the Application

Once the backend and frontend dependencies are installed, run both services separately.

**Terminal 1 – Backend**

```powershell
cd backend
venv\Scripts\activate
uvicorn main:app --reload
```

**Terminal 2 – Frontend**

```powershell
cd frontend
npm run dev
```

Open the frontend:

http://localhost:5173

Open the API documentation:

http://127.0.0.1:8000/docs

---

## 25. Screenshots

Screenshots can be added to the repository under:

```text
docs/screenshots/
```

Suggested screenshots:

| Screenshot | Description |
|---|---|
| home.png | Application landing page |
| upload.png | Multimodal evidence upload interface |
| result.png | Contradiction analysis dashboard |
| history.png | Previous analysis records |

Add screenshots to this README using:

```markdown
![Application Home](docs/screenshots/home.png)

![Evidence Upload](docs/screenshots/upload.png)

![Analysis Results](docs/screenshots/result.png)

![Analysis History](docs/screenshots/history.png)
```

---

## 26. Repository Structure

**GitHub Repository:**  
https://github.com/vishakha2121/crossmodal-truth-checker

**Project Name:** Multimodal Contradiction Detection System

**Repository Name:** crossmodal-truth-checker

**Project Category:** Artificial Intelligence / Generative AI / Multimodal AI / Full-Stack Development

---

## 27. Learning Outcomes

This project provides practical experience in:

- Multimodal AI application development.
- Generative AI integration.
- Prompt engineering.
- Vision-language model applications.
- Audio and video processing.
- Semantic claim extraction.
- Cross-modal reasoning.
- Contradiction classification.
- Python backend development.
- REST API architecture.
- SQL database design.
- React application development.
- File upload management.
- API integration.
- Software testing.
- Modular application architecture.
- AI explainability and uncertainty handling.

---

## 28. Conclusion

The **Multimodal Contradiction Detection System** explores an important application of multimodal artificial intelligence: understanding whether information from different sources is consistent.

By combining text, images, audio, and video analysis with claim extraction and pair-wise reasoning, the application provides a unified approach to identifying potential evidence inconsistencies.

The integration of Google Gemini API, Python FastAPI, SQLite, React, and FFmpeg creates a modular, CPU-friendly development architecture.

Beyond contradiction detection, this project demonstrates the practical integration of modern AI capabilities into a complete full-stack application.

It represents an exploration of how AI systems can move beyond processing individual inputs toward understanding relationships between different forms of information.

---

## 29. License

This project is intended for educational, research, and demonstration purposes.

A formal open-source license can be added to the repository separately. Until then, no additional reuse permissions should be assumed.

---

## 30. Author

**Vishakha Katmore**

AI/ML Engineer | Generative AI | Multimodal AI | LLM Applications | Full-Stack Development

GitHub: https://github.com/vishakha2121

LinkedIn: https://www.linkedin.com/in/vishakha-katmore-402780278/

---

<p align="center">

**Multimodal Contradiction Detection System**

*Connecting Evidence. Comparing Claims. Identifying Contradictions.*

</p>