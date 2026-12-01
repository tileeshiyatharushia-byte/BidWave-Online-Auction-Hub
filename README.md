# BidWave - Online Auction Hub

## Project Overview
**BidWave** is a robust online auction platform developed as part of the **Software Engineering (SE2030)** module (Year 2, Semester 1). The application provides a seamless marketplace for users to list items, participate in real-time bidding, and manage auction transactions efficiently.

## Technical Stack
- **Backend:** Java Spring Boot
- **Database:** MySQL (Hosted via Aiven Open Source)
- **ORM:** Spring Data JPA / Hibernate
- **Image Hosting:** Cloudinary API
- **Email Service:** Gmail SMTP
- **Build Tool:** Maven

## Key Features
- **User Management:** Secure registration and login.
- **Auction Listings:** Create and manage auction items with high-resolution image uploads via Cloudinary.
- **Bidding System:** Real-time tracking of bids and auction status.
- **Notifications:** Automatic email alerts for bid updates and auction wins using Spring Mail.
- **File Handling:** Optimized multipart file uploads for item documentation and images.

## Prerequisites
Before running the application, ensure you have the following installed:
- Java JDK 17 or higher
- Maven 3.x or Gradle
- A MySQL Database instance
- A Cloudinary account for media storage
- A Gmail account (with App Password enabled) for email services

## Configuration & Environment Variables
The application uses environment variables to keep sensitive credentials secure. Ensure you have the following variables set in your environment or your IDE's run configuration:

### Database Settings
- `DB_URL`: The JDBC connection string for your MySQL database.
- `DB_USERNAME`: database username.
- `DB_PASSWORD`: database password.

### Email Settings
- `MAIL_USERNAME`: Gmail address.
- `MAIL_PASSWORD`: Gmail App Password

### Cloudinary Settings
- `CLOUD_NAME`: Cloudinary Cloud Name.
- `CLOUD_API_KEY`: Cloudinary API Key.
- `CLOUD_API_SECRET`: Cloudinary API Secret.

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/tileeshiyatharushia-byte/BidWave-Online-Auction-Hub.git
   cd BidWave/BidWave
   ```

2. **Configure the application:**
   - Refer to `src/main/resources/application-example.properties`.
   - Create your local `application.properties` file.
   - Configure the required database, email, and Cloudinary settings.

3. **Build the project:**

   **Windows (PowerShell):**
   ```powershell
   .\mvnw.cmd clean install
   ```

   **Linux / macOS:**
   ```bash
   ./mvnw clean install
   ```

4. **Run the application:**

   **Windows (PowerShell):**
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   **Linux / macOS:**
   ```bash
   ./mvnw spring-boot:run
   ```

The application will be available at:

`http://localhost:8080`

## Database Schema
The project uses Hibernate's `ddl-auto=update` feature, which automatically generates and updates database tables based on the JPA entity mappings provided in the source code.

## File Upload Limits
The system is configured to handle file uploads (e.g., product images) up to a maximum of **20MB** per file/request.

## Academic Project

This project was developed as a group project for the Software Engineering (SE2030) module at the Sri Lanka Institute of Information Technology (SLIIT).

**My Contribution:** Auction Monitoring, Notifications & Announcements.

This project was developed collaboratively as part of our academic coursework.

---
*This project is for educational purposes as part of the SE2030 curriculum.*