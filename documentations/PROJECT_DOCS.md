# Tracking-a-Lost-Person

![Android Min SDK](https://img.shields.io/badge/minSdk-21-blue)
![Android Target SDK](https://img.shields.io/badge/targetSdk-33-green)
![Language](https://img.shields.io/badge/language-Java-orange)

## Executive Summary

**Tracking-a-Lost-Person** is an Android mobile application designed to assist in locating missing individuals. Users can register and log into the application, report lost or found persons with detailed descriptions and photographs, and browse lists of reported missing or found individuals using a backend connected via PHP and a MySQL database (phpMyAdmin).

---

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Mobile Client** | Android (Java), XML Layouts | Native mobile user interface and activities |
| **Network & API** | Retrofit 2, Gson Converter | HTTP client for communicating with backend PHP scripts |
| **Image Loading** | Glide 4.12.0 | Efficient image fetching and caching into ImageViews |
| **Permissions & Cropping** | Dexter, Android Image Cropper | Handling runtime storage permissions and cropping person photos |
| **File Upload** | Android Upload Service | Multipart file transfer for reporting person photos |
| **Database** | MySQL (phpMyAdmin) | Relational storage for user accounts and person records |

---

## System Architecture

The repository is structured around an Android application module (`app/`) communicating with a remote/local PHP/MySQL backend server:

```text
Tracking-a-Lost-Person/
├── README.md
└── app/
    ├── build.gradle
    ├── proguard-rules.pro
    └── src/
        ├── androidTest/java/com/example/missingperson/
        └── main/
            ├── AndroidManifest.xml
            └── java/com/example/missingperson/
                ├── MainActivity.java
                ├── Login.java / SignUp.java
                ├── ReportLostPerson.java / ReportFoundPerson.java
                ├── CheckLostPerson.java / CheckFoundPerson.java
                ├── apicontroller.java / apiset.java
                └── myadpater.java
```

- **Activities (`MainActivity`, `Login`, `SignUp`)**: Handle user navigation and authentication flows.
- **Reporting (`ReportLostPerson`, `ReportFoundPerson`)**: Collect personal details and images to upload via multipart requests.
- **Fetching & Listing (`CheckLostPerson`, `CheckFoundPerson`)**: Utilize Retrofit clients (`apicontroller`, `apicontroller1`) to query PHP endpoints and bind responses to RecyclerView adapters (`myadpater`, `myadpater1`).

---

## API Endpoints Reference Table

| Method | Route | Description | Parameters / Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `login.php` | Authenticates existing user credentials | `username`, `password` |
| `GET` | `lost_fetch.php` | Retrieves a list of all reported lost persons | None |
| `GET` | `found_fetch.php` | Retrieves a list of all reported found persons | None |
| `POST` | `foundreport.php?add=333` | Submits a new found person report with image | Multipart form data (Name, Gender, Age, Date, Time, Address, Number, Marks, image file) |

---

## Local Setup & Environment Variables Guide

### Prerequisites
- Android Studio (Flamingo or newer recommended)
- Android SDK (Compile SDK 33, Min SDK 21)
- Local PHP/MySQL Server (e.g., XAMPP/WAMP hosting `lostperson` backend files)

### Installation Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/skishore04/Tracking-a-Lost-Person.git
   ```
2. Open the project folder in Android Studio.
3. Ensure your backend PHP scripts are hosted on your local server environment matching the base URL configured in `apicontroller.java` (`http://192.168.10.214/lostperson/`).
4. Sync project with Gradle files.
5. Run the app on an emulator or physical Android device supporting minimum SDK 21.