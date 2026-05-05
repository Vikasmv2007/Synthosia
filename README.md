<<<<<<< HEAD
# Synthiosa


A complete two-tier web application for generating privacy-preserved synthetic healthcare datasets using Differential Privacy and publishing them to Kaggle.

**Built for**: First-year B.Tech CSE students  
**Tech Stack**: React + FastAPI + Differential Privacy  
**Version**: 1.0.0

---


## 📋 Project Overview

This project demonstrates:

1. **Full-Stack Web Development**: React frontend + FastAPI backend
2. **Cybersecurity Best Practices**: Secure file handling, sandboxing, input validation
3. **Privacy-Preserving ML**: Differential Privacy concepts with noise injection
4. **Cloud Integration**: Publishing to Kaggle using official API
5. **Professional Code**: Extensive comments explaining every concept

### How It Works

```
┌──────────────────────────┐
│   React Frontend         │
│  (User Interface)        │
└────────────┬─────────────┘
             │ HTTP Requests
             ↓
┌──────────────────────────┐
│  FastAPI Backend         │
│  (Logic & Processing)    │
└────────────┬─────────────┘
             │
    ┌────────┴───────────┬────────────┐
    ↓                    ↓            ↓
[File Upload]    [Synthetic Data]  [Kaggle API]
                   Generation
```

---

## 🗂️ File Structure

```
Dataset/
├── main.py                 # FastAPI backend application
├── requirements.txt        # Python dependencies
├── App.jsx                 # React main component
├── App.css                 # Styling (pure CSS)
├── api.js                  # API utility functions
├── package.json            # Node.js dependencies
├── .env                    # Environment configuration (create this)
└── README.md               # This file
```

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.9+** (Download from python.org)
- **Node.js 16+** (Download from nodejs.org)
- **Git** (for version control)
- **Kaggle API credentials** (optional, for publishing)

### Step 1: Backend Setup

```bash
# Navigate to project directory
cd "C:\Users\vivek\Downloads\Dataset"

# Create Python virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows:
.venv\Scripts\activate
# On Mac/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run FastAPI server
python main.py
```

**Expected output:**
```
INFO:     Uvicorn running on http://0.0.0.0:8000
INFO:     Application startup complete
```

### Step 2: Frontend Setup

In a **new terminal**:

```bash
# Navigate to project directory
cd "C:\Users\vivek\Downloads\Dataset"

# Install Node dependencies
npm install

# Start development server
npm run dev
```

**Expected output:**
```
  VITE v5.0.8  ready in 123 ms

  ➜  Local:   http://localhost:5173/
```

### Step 3: Open in Browser

Visit: **http://localhost:5173/**

You should see the Privacy-Preserving Synthetic Healthcare Data Generator dashboard!

---

## 📚 Educational Explanations

### For First-Year CSE Students

#### **What is an API?**

API = Application Programming Interface. It's how different applications talk to each other.

In this project:
- **Frontend** (React) → makes requests to **Backend** (FastAPI)
- **Backend** → returns data
- Think of it like a waiter (API) between customer (frontend) and kitchen (backend)

#### **What is Differential Privacy?**

Differential Privacy adds intentional noise to data to prevent identifying individuals while keeping the overall patterns useful.

**Example:**
```
Real data:     Patient A has blood pressure 120
With DP:       Patient A has blood pressure 120 ± random_noise
Result:        Cannot identify if Patient A actually has 120 or 125, 
               but aggregate statistics remain similar
```

The `noise_multiplier` parameter controls how much noise is added:
- **Low (0.1)**: Maximum privacy, less accurate
- **High (10.0)**: Less privacy, more accurate

#### **What is HTTP?**

HTTP = HyperText Transfer Protocol. The language web apps use to communicate.

**Common Methods:**
- `GET` - Retrieve data
- `POST` - Send data
- `PUT` - Update data
- `DELETE` - Remove data

#### **What is React?**

React is a JavaScript library for building user interfaces using **components** and **state management**.

**Key Concepts:**
1. **Components**: Reusable building blocks (like LEGO pieces)
2. **State**: Data that can change and trigger re-renders
3. **Hooks**: Functions to manage state (`useState`, `useEffect`)
4. **JSX**: HTML-like syntax inside JavaScript

#### **What is FastAPI?**

FastAPI is a modern Python framework for building web APIs (backends).

**Key Features:**
- Fast execution
- Automatic API documentation (visit `http://localhost:8000/docs`)
- Type validation using Pydantic
- Async/await support

---

## 🔐 Security Features Explained

### 1. **Sandboxing**
When publishing to Kaggle, the backend creates a temporary isolated directory. This ensures:
- ✓ No accidental writes to system files
- ✓ Automatic cleanup after operation
- ✓ Contained security perimeter

```python
# Creates isolated temporary directory
sandbox_dir = tempfile.mkdtemp(prefix="kaggle_upload_")
# All files stay here → automatically cleaned after upload
```

### 2. **Input Validation**
All user inputs are checked before processing:
```python
# Check file type
if not file.filename.endswith('.xlsx'):
    raise HTTPException(400, "Invalid file type")

# Check file size (prevent DoS)
if file_size_mb > 10:
    raise HTTPException(413, "File too large")

# Validate noise multiplier range
if noise_multiplier < 0.1 or noise_multiplier > 10.0:
    raise HTTPException(400, "Invalid noise multiplier")
```

### 3. **Session Isolation**
Each upload gets a unique session ID. Users can only access their own data:
```python
session_id = str(uuid.uuid4())  # Generate unique ID
data_store.store(session_id, df)  # Store with ID
retrieved_df = data_store.retrieve(session_id)  # Only this ID can retrieve
```

### 4. **CORS Configuration**
Backend only accepts requests from authorized frontends:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "http://localhost:5173"],
)
# Production: Replace "*" with specific domains
```

---

## 🧠 React State Management Flow

```javascript
// 1. Define state variable
const [uploadedFile, setUploadedFile] = useState(null);

// 2. Update state on event
const handleFileSelect = async (file) => {
  const response = await uploadFile(file);
  setUploadedFile(file);  // Triggers re-render
};

// 3. Use state in render
{uploadedFile ? (
  <p>File: {uploadedFile.name}</p>
) : (
  <p>No file selected</p>
)}
```

**Why this matters:**
- React tracks state changes
- When state updates, component re-renders automatically
- UI always stays in sync with data

---

## 🔄 Complete Data Flow

### Upload Process

```
1. User selects .xlsx file
   ↓
2. React: handleFileSelect() called
   ↓
3. Call api.uploadFile(file)
   ↓
4. Browser: Create FormData with file
   ↓
5. HTTP POST to /upload endpoint
   ↓
6. FastAPI: Validate file type & size
   ↓
7. FastAPI: Read with pandas
   ↓
8. FastAPI: Store in memory with unique session_id
   ↓
9. Return session_id + metadata
   ↓
10. React: Store session_id in state
    ↓
11. UI: Display columns and row count
```

### Training Process

```
1. User adjusts noise_multiplier slider
   ↓
2. User clicks "Generate Synthetic Data"
   ↓
3. React: trainModel(sessionId, noiseMultiplier)
   ↓
4. HTTP POST to /train endpoint
   ↓
5. FastAPI: Retrieve real data using session_id
   ↓
6. FastAPI: Call generate_synthetic_data_dp_gan()
   ↓
7. FastAPI: For each row, generate values with DP noise
   ↓
8. FastAPI: Calculate statistics (mean, std, min, max)
   ↓
9. Return synthetic data + statistics
   ↓
10. React: Store stats in state
    ↓
11. React: recharts component renders comparison chart
```

### Publishing Process

```
1. User enters dataset name
   ↓
2. User clicks "Publish to Kaggle"
   ↓
3. React: publishToKaggle(sessionId, name, desc)
   ↓
4. HTTP POST to /publish endpoint
   ↓
5. FastAPI: Create temporary sandbox directory
   ↓
6. FastAPI: Save synthetic_data.csv in sandbox
   ↓
7. FastAPI: Create dataset-metadata.json in sandbox
   ↓
8. FastAPI: Call kaggle API from sandbox
   ↓
9. FastAPI: Upload to Kaggle (if credentials configured)
   ↓
10. FastAPI: Cleanup sandbox directory
    ↓
11. Return upload status
    ↓
12. React: Display success message with dataset ID
```

---

## 📊 API Endpoints Reference

### Upload Endpoint

**Request:**
```bash
POST /upload
Content-Type: multipart/form-data

file: [binary xlsx file]
```

**Response (200):**
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "message": "File uploaded successfully",
  "columns": ["Age", "BloodPressure", "Glucose"],
  "row_count": 1000,
  "file_size_mb": 2.5
}
```

### Train Endpoint

**Request:**
```bash
POST /train
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "noise_multiplier": 1.5
}
```

**Response (200):**
```json
{
  "status": "success",
  "synthetic_rows": 500,
  "noise_multiplier": 1.5,
  "stats": {
    "real_stats": {...},
    "synthetic_stats": {...}
  }
}
```

### Publish Endpoint

**Request:**
```bash
POST /publish
Content-Type: application/json

{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "dataset_name": "synthetic-healthcare-2024",
  "dataset_description": "Privacy-preserved patient data"
}
```

**Response (200):**
```json
{
  "status": "success",
  "message": "Dataset published to Kaggle",
  "kaggle_dataset_id": "synthetic-healthcare-abc123"
}
```

---

## 🐛 Debugging & Troubleshooting

### Problem: "Cannot connect to backend"

**Solution:**
1. Check if FastAPI server is running: `python main.py`
2. Verify it's running on `http://localhost:8000`
3. Check `/health` endpoint: `http://localhost:8000/health`

### Problem: "File upload failed"

**Solutions:**
- Ensure file is `.xlsx` format (not `.xls` or `.csv`)
- Check file size (max 10MB)
- Look at backend console for error messages

### Problem: Charts not showing

**Solutions:**
- Complete the training process first
- Check browser console for errors (F12 → Console tab)
- Ensure recharts is installed: `npm install recharts`

### Problem: Kaggle upload fails

**Solutions:**
1. Install Kaggle API: `pip install kaggle`
2. Get credentials from kaggle.com/settings/account
3. Create `~/.kaggle/kaggle.json` with credentials:
   ```json
   {"username": "your_username", "key": "your_api_key"}
   ```

### Viewing Logs

**Backend logs:**
- Terminal where you ran `python main.py`
- Shows all API requests and errors

**Frontend logs:**
- Browser Console (F12 → Console tab)
- Network tab shows all API requests

---

## 🎓 Learning Path for Beginners

### Week 1-2: Understand the Basics
- [ ] Read FastAPI documentation
- [ ] Understand HTTP requests (GET, POST)
- [ ] Learn React hooks (useState, useEffect)

### Week 3-4: Run the Application
- [ ] Follow "Quick Start" guide
- [ ] Generate synthetic data
- [ ] Modify CSS colors (practice styling)

### Week 5-6: Modify Code
- [ ] Add new columns to synthetic data
- [ ] Change privacy parameter ranges
- [ ] Add new statistics to display

### Week 7-8: Extend Features
- [ ] Add data validation
- [ ] Implement new chart types
- [ ] Add user authentication

### Week 9-10: Deploy
- [ ] Deploy backend to cloud (Heroku, AWS)
- [ ] Deploy frontend (Vercel, Netlify)
- [ ] Configure production security

---

## 📝 Code Comments Guide

Every code file includes extensive comments explaining:

1. **What**: What does this code do?
2. **Why**: Why is it designed this way?
3. **How**: How does it work technically?
4. **When**: When should you modify it?

Example:
```javascript
// WHAT: Generate synthetic data on backend
// WHY: Complex computation better on server
// HOW: Send request, wait for response, update state
// WHEN: After user clicks button AND file is uploaded
const handleTrain = async () => {
  // ... code ...
};
```

---

## 🚢 Production Checklist

Before deploying to production:

- [ ] Remove debug logging
- [ ] Set proper CORS origins
- [ ] Configure API key management
- [ ] Add rate limiting
- [ ] Implement user authentication
- [ ] Use HTTPS only
- [ ] Add request validation
- [ ] Setup monitoring/alerts
- [ ] Create backup strategy
- [ ] Test with real data

---

## 📚 Additional Resources

### React Learning
- [React Official Docs](https://react.dev)
- [React Hooks Explained](https://react.dev/reference/react)
- [Learn React by Building](https://scrimba.com/learn/learnreact)

### FastAPI Learning
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Pydantic Documentation](https://docs.pydantic.dev)
- [Async in Python](https://realpython.com/async-io-python/)

### Differential Privacy
- [DP Explained](https://en.wikipedia.org/wiki/Differential_privacy)
- [Opacus Tutorial](https://opacus.ai/tutorials)
- [Privacy Budget Concept](https://desfontain.es/privacy/differential-privacy.html)

### Security Best Practices
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Secure File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)
- [API Security](https://owasp.org/www-project-api-security/)

---

## 📧 Support & Questions

If you have questions about:
- **Code concepts**: Check comments in the code files
- **React/FastAPI**: See "Additional Resources" above
- **Differential Privacy**: Read privacy explanation section
- **Running the app**: Check "Troubleshooting" section

---

## 📄 License

This project is provided for educational purposes.

---

## 🎯 Next Steps

1. ✅ Set up backend and frontend
2. ✅ Generate synthetic data
3. ✅ Publish to Kaggle
4. 📝 Modify code and experiment
5. 🚀 Deploy to production
6. 📚 Learn advanced concepts

**Happy coding! 🎉**

---

**Last Updated**: May 4, 2026  
**Version**: 1.0.0  
**Created for**: B.Tech CSE First Year
=======
# Health-Data-Gen
>>>>>>> 795b723a3ec57563231d428c5fc12efd03501bb2
