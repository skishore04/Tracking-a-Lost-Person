# Tracking-a-Lost-Person

![Android Compile SDK](https://img.shields.io/badge/CompileSdk-33-blue)
![Min SDK](https://img.shields.io/badge/MinSdk-21-green)
![Target SDK](https://img.shields.io/badge/TargetSdk-33-orange)
![Java](https://img.shields.io/badge/Java-1.8-red)

## Executive Summary

**Tracking-a-Lost-Person** is an Android mobile application designed to help locate missing persons by gathering and sharing their personal details, identifying characteristics, and photographs. The system bridges individuals and communities by offering reporting features for both lost and found individuals, backed by a MySQL database and PHP backend endpoints.

---

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
|---|---|---|
| **Mobile UI / Framework** | Android SDK (Java), AppCompat, Material Components | Native Android user interface and navigation |
| **Networking & API** | Retrofit 2, Gson Converter, Advanced-HttpURLConnection | RESTful HTTP requests and JSON response parsing |
| **Image Handling & Cropping** | Glide, Android Image Cropper, Dexter | Efficient image loading, caching, cropping, and runtime permission management |
| **File Uploads** | Android Upload Service | Multipart file uploads for reporting person photos |
| **Backend Database** | phpMyAdmin, MySQL, PHP scripts | Storing user accounts, lost person data, found person data, and uploaded media |

---

## System Architecture

The project follows a standard Android application architecture utilizing Activities for screens and Retrofit clients for network communication:

- **`app/src/main/java/com/example/missingperson/`**
  - **Activities (`MainActivity`, `Login`, `SignUp`, `SplashActivity`)**: Core authentication flow and dashboard navigation.
  - **Reporting (`ReportLostPerson`, `ReportFoundPerson`)**: Activities to capture details and images of lost or found individuals with external storage permissions (`Dexter`).
  - **Check & Listing (`CheckLostPerson`, `CheckFoundPerson`)**: Recycler views (`myadpater`, `myadpater1`) rendering fetched records via Retrofit.
  - **API Layer (`apicontroller`, `apicontroller1`, `apiset`, `apiset1`)**: Retrofit service singletons pointing to the backend server endpoints.

---

## API Endpoints Reference Table

| Method | Route / Script | Description | Parameters / Auth |
|---|---|---|---|
| `POST` | `login.php` | Authenticates user login credentials | `username`, `password` |
| `GET` | `lost_fetch.php` | Retrieves the list of reported lost persons | None |
| `GET` | `found_fetch.php` | Retrieves the list of reported found persons | None |
| `POST` | `foundreport.php` | Submits a found person report along with image upload | Multipart form-data (`add=333`, personal details, image file) |

---

## Local Setup & Environment Variables Guide

### Prerequisites
- **Android Studio** (Flamingo or compatible version supporting SDK 33)
- **Java Development Kit (JDK 1.8)**
- **XAMPP / WAMP / Local PHP Server** with MySQL & `phpMyAdmin` hosting the `lostperson` backend API scripts.

### Installation Steps

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/skishore04/Tracking-a-Lost-Person.git
   ```

2. **Open in Android Studio**:
   - Launch Android Studio and select **Open an Existing Project**.
   - Navigate to the cloned `Tracking-a-Lost-Person` directory.

3. **Configure Backend URL**:
   - Ensure your local backend server is running and accessible from your Android emulator or physical device.
   - Update the base URL constants in `apicontroller.java`, `apicontroller1.java`, `Login.java`, and `ReportFoundPerson.java` if your local IP address differs from `http://192.168.10.214/lostperson/`.

4. **Build and Run**:
   - Sync Gradle dependencies.
   - Run the app on an Android Emulator (API 21+) or connect a physical Android device with USB debugging enabled.
