# Tracking-a-Lost-Person

![Android SDK](https://img.shields.io/badge/Android-CompileSDK%2033-green?logo=android)
![Java](https://img.shields.io/badge/Language-Java-orange?logo=openjdk)
![Retrofit](https://img.shields.io/badge/Network-Retrofit2-blue)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## Executive Summary

**Tracking-a-Lost-Person** is an Android mobile application designed to help individuals and authorities report, search, and track lost or found persons. The application allows users to securely register, log in, submit detailed reports with photographs for lost and found individuals, and browse real-time listings fetched from a backend MySQL database via custom PHP REST endpoints.

---

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Mobile Client** | Android SDK 33 (Java) | Core mobile application framework |
| **Networking & API** | Retrofit2, Gson Converter, Advanced-HttpURLConnection | Communicating with backend PHP scripts to fetch and send data |
| **Image Loading & Processing** | Glide, Android Image Cropper | Efficiently loading, caching, and cropping user-submitted images |
| **Permissions & Storage** | Dexter | Handling runtime permissions (e.g., storage access for image uploads) |
| **Upload Service** | android-upload-service | Multi-part file uploads for images and report payloads |
| **Backend / Database** | phpMyAdmin & MySQL (PHP scripts) | Storing user credentials, lost/found person details, and uploaded media |

---

## System Architecture

The project follows a standard Android Activity-based UI architecture combined with Retrofit clients for network operations:

```
app/
├── src/main/
│   ├── AndroidManifest.xml         # App configuration, activities, permissions
│   ├── java/com/example/missingperson/
│   │   ├── MainActivity.java       # Central dashboard navigation
│   │   ├── Login.java / SignUp.java # Authentication flows
│   │   ├── ReportLostPerson.java / ReportFoundPerson.java # Submission forms with image uploads
│   │   ├── CheckLostPerson.java / CheckFoundPerson.java # RecyclerView adapters and fetch activities
│   │   ├── apicontroller.java / apicontroller.java # Retrofit singleton instances
│   │   └── apiset.java / apiset1.java # Retrofit endpoint interfaces
```

---

## API Endpoints Reference Table

| Method | Route | Description | Parameters / Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `lost_fetch.php` | Fetches a list of reported lost persons | None |
| `GET` | `found_fetch.php` | Fetches a list of reported found persons | None |
| `POST` | `login.php` | Authenticates user credentials | `username`, `password` |
| `POST` | `foundreport.php` | Submits a found person report with image attachment | Multipart form-data (`add=333`, name, gender, age, date, time, address, number, marks, image) |

---

## Local Setup & Environment Variables Guide

### Prerequisites
- **Android Studio** (Electric Eel or newer recommended)
- **JDK 8** (compatible with Java 1.8 source/target compatibility)
- **Local Web Server** (XAMPP / WAMP / Apache) running PHP and MySQL with phpMyAdmin

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/skishore04/Tracking-a-Lost-Person.git
   cd Tracking-a-Lost-Person
   ```

2. **Configure Backend**
   - Place the corresponding PHP backend scripts inside your local server directory (e.g., `htdocs/lostperson/`).
   - Set up your MySQL database via `phpMyAdmin` matching the schema expected by the PHP scripts.

3. **Update Base URL**
   - Update the IP address in `apicontroller.java`, `apicontroller1.java`, `Login.java`, and `ReportFoundPerson.java` to match your local development machine's IP address (e.g., `http://192.168.x.x/lostperson/`).

4. **Open in Android Studio**
   - Open Android Studio, select **Open an Existing Project**, and choose the cloned repository folder.
   - Allow Gradle to sync dependencies.

5. **Run the Application**
   - Connect an Android device (API 21+) or start an Emulator.
   - Click **Run 'app'** to build and deploy.