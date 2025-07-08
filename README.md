# DialysisInsight

DialysisInsight is a Windows Forms application designed to help dialysis patients and healthcare providers manage and monitor health data, appointments, and personal information efficiently. The system integrates with a MySQL database for secure data storage and retrieval.

## Features

- **User Authentication**: Secure login and account creation with email and password.
- **Health Data Management**: Track and visualize key health metrics such as weight, heart rate, blood sugar, and blood pressure.
- **Dialysis Session Tracking**: Monitor completed and scheduled dialysis sessions.
- **Personal Profile Management**: Store and update personal details, medical conditions, and notification preferences.
- **Appointment & Medication Reminders**: Set reminders for appointments and medications.
- **Calendar & Notes**: Add, edit, and delete notes for specific dates.
- **OTP Verification**: Email-based OTP for account creation and password recovery.
- **Notifications**: Health notifications and alerts based on entered data.

## Technology Stack

- **Language**: C#
- **Framework**: .NET 8.0 (Windows Forms)
- **Database**: MySQL
- **UI Libraries**: Guna.UI2.WinForms, FontAwesome.Sharp

## Database Configuration

The application uses a MySQL database to store user and health data. By default, the connection string is set to:

```
Server=localhost;Database=dialysis_db;User Id=root;Password=AllTooWell;SslMode=none;
```

> **Note:** Update the connection string in `DialysisInsight/DialysisInsight.cs` to match your MySQL server credentials and database name.

### Example MySQL Table Structure

You should create a database named `dialysis_db` and a table named `user` with at least the following columns:

```sql
CREATE DATABASE dialysis_db;
USE dialysis_db;

CREATE TABLE user (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
    -- Add other fields as needed
);
```

Add additional tables for health data, sessions, etc., as required by your application.

## Setup Instructions

1. **Clone the Repository**
   ```
   git clone <your-repo-url>
   cd DialysisInsight
   ```
2. **Install MySQL**
   - Download and install MySQL Community Server from [mysql.com](https://dev.mysql.com/downloads/mysql/).
   - Create the required database and tables as shown above.
3. **Configure the Connection String**
   - Edit `DialysisInsight/DialysisInsight.cs` if your MySQL credentials differ from the default.
4. **Open the Solution**
   - Open `DialysisInsight.sln` in Visual Studio 2022 or later.
5. **Restore NuGet Packages**
   - Visual Studio should automatically restore required packages (`MySql.Data`, `Guna.UI2.WinForms`, `FontAwesome.Sharp`).
6. **Build and Run**
   - Build the solution and run the application.

## Dependencies

- [MySql.Data](https://www.nuget.org/packages/MySql.Data/)
- [Guna.UI2.WinForms](https://www.nuget.org/packages/Guna.UI2.WinForms/)
- [FontAwesome.Sharp](https://www.nuget.org/packages/FontAwesome.Sharp/)

## Security Notice
- **Change the default MySQL password** and use environment variables or a secure method to store credentials in production.
- Passwords are currently stored in plaintext in the database. For production, implement password hashing and salting.

## License

This project is for educational and research purposes. Please check the repository for license details.
