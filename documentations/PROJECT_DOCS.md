# Tracking-a-Lost-Person

![Android Compile SDK](https://img.shields.io/badge/CompileSDK-33-blue)
![Min SDK](https://img.shields.io/badge/MinSDK-21-orange)
![Version](https://img.shields.io/badge/Version-1.0-green)

## Executive Summary

**Tracking-a-Lost-Person** is an Android mobile application designed to help locate missing persons by collecting and sharing their details, physical descriptions, and images. The application integrates with a remote PHP/MySQL backend to report missing persons, report found persons, check active lost/found records, and authenticate users securely.

---

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
|---|---|---|
| **Client (UI / Logic)** | Android SDK, Java, XML | Native Android mobile application components and user interfaces. |
| **Networking** | Retrofit 2, Gson Converter, HttpURLConnection | REST API communication with the PHP backend server. |
| **Image Handling** | Glide 4, Android Image Cropper | Loading, caching, and cropping images of missing/found persons. |
| **Permissions & Storage** | Dexter, Android UploadService | Managing runtime permissions and multipart image/data uploads. |
| **Backend & Database** | PHP, phpMyAdmin, MySQL | Server-side scripts and relational database storage for user records and reports. |

---

## System Architecture

The project is structured as a standard Android application module (`app/`) following Activity-based navigation and RESTful data retrieval:

```
Tracking-a-Lost-Person/
├── app/
│   ├── build.gradle
│   └── src/
│       ├── androidTest/          # Instrumented UI tests
│       └── main/
│           ├── AndroidManifest.xml
│           └── java/com/example/missingperson/
│               ├── MainActivity.java           # Central dashboard navigation
│               ├── Login.java / SignUp.java    # User authentication
│               ├── ReportLostPerson.java       # Report missing individuals with images
│               ├── ReportFoundPerson.java      # Report found individuals with images
│               ├── CheckLostPerson.java        # Browse active lost person records
│               ├── CheckFoundPerson.java       # Browse active found person records
│               ├── ContactUs.java              # Support/Contact information
│               ├── apicontroller.java          # Retrofit singleton for lost records
│               ├── apicontroller1.java         # Retrofit singleton for found records
│               ├── myadpater.java / myadpater1.java # RecyclerView adapters
│               └── ResponseModel.java / responsemodel1.java
└── README.md
```

---

## API Endpoints Reference Table

The Android client communicates with a PHP backend server configured via Retrofit and HTTP URL connections (default base URL: `http://192.168.10.214/lostperson/`).

| Method | Route | Description | Parameters / Auth |
|---|---|---|---|
| `GET` | `lost_fetch.php` | Fetches a list of all reported lost persons. | None |
| `GET` | `found_fetch.php` | Fetches a list of all reported found persons. | None |
| `POST` | `login.php` | Authenticates user credentials. | `username`, `password` |
| `POST` | `lostreport.php` | Submits a new missing person report with image upload. | Multipart form data (`name`, `gender`, `age`, `date`, `time`, `address`, `number`, `marks`, image file) |
| `POST` | `foundreport.php?add=333` | Submits a new found person report with image upload. | Multipart form data (`name`, `gender`, `age`, `date`, `time`, `address`, `number`, `marks`, image file) |

---

## Local Setup & Environment Variables Guide

### Prerequisites
- **Android Studio** (Electric Eel or compatible version supporting compileSdk 33)
- **Java Development Kit (JDK) 8**
- **Local PHP/MySQL Server** (e.g., XAMPP / WAMP configured with phpMyAdmin running at `http://192.168.10.214/lostperson/` or adjusted network IP)

### Step-by-Step Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/skishore04/Tracking-a-Lost-Person.git
   ```

2. **Open in Android Studio:**
   - Launch Android Studio and select **Open an Existing Project**.
   - Navigate to the cloned repository root folder.

3. **Configure Backend Endpoint:**
   - Ensure your backend server is accessible on your local network.
   - Update the base URL strings in `apicontroller.java`, `apicontroller1.java`, `Login.java`, and `ReportFoundPerson.java` if your server IP differs from `192.168.10.214`.

4. **Build and Run:**
   - Sync Gradle dependencies.
   - Connect an Android device (API Level 21+) or start an Emulator.
   - Click **Run 'app'** to deploy the application.