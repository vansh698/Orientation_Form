# Orientation Form 

## Project Overview

The **Orientation Form** is a web-based application developed using Python and Flask to simplify and digitize the employee orientation registration process at the Solid State Physics Laboratory (SSPL), DRDO.

The application provides an online platform where employees can enter and submit their personal, professional, contact, and academic details through a structured registration form.

It also includes an administrative dashboard that allows authorized users to view submitted records, download individual submissions as PDF files, and export registration data in CSV format.

The project aims to reduce manual paperwork, improve data organization, and make the orientation registration process more efficient.

## Key Features

- **Online Registration:** Collects employee orientation details through a digital form.
- **Dynamic Form Fields:** Allows users to add multiple service details.
- **Admin Authentication:** Provides a login system for authorized administrators.
- **Admin Dashboard:** Displays submitted orientation records in an organized table.
- **PDF Generation:** Generates downloadable PDF copies of individual submissions.
- **CSV Export:** Allows administrators to export registration records.
- **Database Integration:** Uses SQLite to store and manage submitted information.
- **LAN Compatibility:** Can be configured to allow access from other devices on the same local network.

## Screenshots

The following screenshots demonstrate the main interfaces of the application.

### 1. Homepage

<p align="center">
  <img src="screenshots/1-homepage.png" width="100%" alt="Orientation Form Homepage">
</p>

### 2. Orientation Registration Form

![Orientation Registration Form](screenshots/2-registration-form.png)

### 3. Registration Form – Additional Details

![Registration Form Details](screenshots/3-registeration-form2-details.png)

### 4. Admin Login

![Admin Login](screenshots/4-admin-login.png)

### 5. Admin Dashboard

![Admin Dashboard](screenshots/5-submissions.png)

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database management |
| HTML | Web page structure |
| CSS | Styling and layout |
| JavaScript | Frontend functionality |
| FPDF | PDF generation |
| Git & GitHub | Version control and code hosting |

## Project Structure

```text
Orientation_Form/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── screenshots/
│   ├── homepage.png
│   ├── registration-form.png
│   ├── form-details.png
│   ├── admin-login.png
│   └── admin-dashboard.png
│
├── static/
│   ├── logo-left.png
│   └── logo-right.png
│
└── templates/
    ├── home.html
    ├── form.html
    ├── login.html
    ├── thank_you.html
    └── thankyou.html
```

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/vansh698/Orientation_Form.git
```

### 2. Navigate to the Project Directory

```bash
cd Orientation_Form
```

### 3. Create a Virtual Environment

```bash
py -m venv venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Set the required environment variables in PowerShell:

```powershell
$env:FLASK_SECRET_KEY = "your-secret-key"
$env:ADMIN_USERNAME = "your-admin-username"
$env:ADMIN_PASSWORD = "your-admin-password"
```

Use your own strong secret key and administrator credentials.

### 7. Run the Application

```bash
py app.py
```

### 8. Open in Browser

```text
http://127.0.0.1:4000
```

## LAN Access Configuration

To access the application from other devices connected to the same Wi-Fi network, configure Flask to listen on all network interfaces:

```python
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=4000, debug=True)
```

Find your computer's local IPv4 address using:

```powershell
ipconfig
```

Then open the application on another device using:

```text
http://YOUR-IP-ADDRESS:4000
```

For example:

```text
http://192.168.1.3:4000
```

Both devices must be connected to the same local network. Windows Firewall may also need to allow incoming connections on port 4000.

**Note:** Flask's built-in development server is intended for development and testing, not production deployment.

## Project Objective

The main objective of this project is to transform the traditional orientation registration process into a digital system that makes information collection, storage, and administration easier and more organized.

## Future Improvements

- Improve the application's responsive design for mobile devices.
- Add advanced search and filtering options.
- Introduce additional administrator roles and permissions.
- Improve data validation and security.
- Deploy the application using a production-ready WSGI server.

## Author

**Vansh Gupta**

GitHub: [@vansh698](https://github.com/vansh698)

Project Repository: [Orientation_Form](https://github.com/vansh698/Orientation_Form)

## License

This project is developed for educational and practical application purposes.
