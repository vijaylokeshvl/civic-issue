# CivicIssueWeb - Community Issue Reporting System

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)
![SQLite](https://img.shields.io/badge/SQLite-3.0+-yellow.svg)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3+-orange.svg)

## 📋 Project Overview

**CivicIssueWeb** is a web-based platform designed to empower citizens to report and track civic issues in their communities. This system bridges the gap between citizens and local authorities by providing an intuitive interface for reporting problems like potholes, broken streetlights, overflowing garbage, and other infrastructure issues.

## 🎯 Key Features

### For Citizens
- **📝 Easy Issue Reporting**: Simple form to report civic problems with title, description, and location
- **📸 Photo Upload**: Upload images to provide visual evidence of the issue
- **🗺️ Interactive Map**: Click on a map to pinpoint exact issue locations
- **✅ Status Tracking**: View confirmed and resolved issues on an interactive map
- **🏠 User-Friendly Interface**: Clean, responsive design accessible on all devices

### For Administrators
- **🛠️ Admin Dashboard**: Comprehensive interface for managing reported issues
- **✅ Issue Confirmation**: Review and confirm citizen reports before processing
- **🔧 Status Management**: Update issue status from "Not Confirmed" → "Confirmed" → "Resolved"
- **📊 Complete Overview**: View all issues in a detailed table with filtering capabilities
- **📍 Map Visualization**: See all reported issues on an interactive map

## 🏗️ System Architecture

### Technology Stack
- **Backend**: Python Flask (Web Framework)
- **Database**: SQLite (Lightweight, file-based database)
- **Frontend**: HTML5, CSS3, Bootstrap 5.3
- **Maps**: Leaflet.js (Interactive mapping)
- **File Upload**: Werkzeug (Secure file handling)

### Database Schema
```sql
CREATE TABLE issues (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    location TEXT NOT NULL,
    photo TEXT,
    status TEXT DEFAULT "Not Confirmed"
);
```

### Status Flow
1. **Not Confirmed** → Initial state when citizen reports an issue
2. **Confirmed** → Admin reviews and confirms the issue
3. **Resolved** → Admin marks the issue as resolved after action taken

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CivicIssueWeb
   ```

2. **Install dependencies**
   ```bash
   pip install flask werkzeug
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Access the application**
   - Open your browser and navigate to `http://localhost:5000`

### Default Admin Credentials
- **Username**: `admin`
- **Password**: `admin123`

## 📁 Project Structure

```
CivicIssueWeb/
├── app.py              # Main Flask application
├── pani.py             # Utility script
├── civic_issues.db     # SQLite database (auto-created)
├── static/
│   ├── CSS/
│   │   └── style.css   # Custom styling
│   └── uploads/        # User-uploaded photos
└── templates/          # HTML templates
    ├── welcome.html    # Landing page
    ├── report.html     # Issue reporting form
    ├── issues_map.html # Public issues map
    ├── admin.html      # Admin dashboard
    └── login.html      # Admin login page
```

## 🎨 User Interface

### Welcome Page
- Engaging introduction with project overview
- Three main action buttons: Report Issue, View Map, Admin Login
- Responsive design with gradient background

### Issue Reporting Form
- Clean, intuitive form layout
- Interactive map for location selection
- File upload for photo evidence
- Real-time location display

### Issues Map (Public)
- Interactive Leaflet.js map
- Shows only confirmed and resolved issues
- Click markers for detailed information
- Responsive design for mobile devices

### Admin Dashboard
- Complete overview of all reported issues
- Status management buttons (Confirm/Resolve)
- Photo preview in table
- Interactive map showing all issues
- Status indicators with color coding

## 🔧 Configuration

### File Upload Settings
- **Upload Folder**: `static/uploads/`
- **Allowed Extensions**: PNG, JPG, JPEG, GIF
- **Security**: Uses `secure_filename()` for safe file handling

### Database Configuration
- **Database Name**: `civic_issues.db`
- **Auto-creation**: Database and tables are created automatically on first run
- **Location**: Same directory as `app.py`

### Map Configuration
- **Default View**: India (Latitude: 23.6102, Longitude: 85.2799)
- **Tile Provider**: OpenStreetMap
- **Zoom Level**: 7 (country-level view)

## 🛡️ Security Features

- **Session Management**: Secure admin authentication
- **File Upload Security**: Validates file extensions and uses secure naming
- **SQL Injection Protection**: Uses parameterized queries
- **Input Validation**: Form validation on both client and server sides

## 📊 Use Cases

### Citizen Reporting Workflow
1. Visit the welcome page
2. Click "Report an Issue"
3. Fill out the form with issue details
4. Click on the map to select location
5. Upload photo (optional)
6. Submit the report
7. View confirmation message

### Admin Management Workflow
1. Login with admin credentials
2. Review pending issues in the dashboard
3. Confirm valid reports
4. Monitor progress on the map
5. Mark issues as resolved when completed
6. Logout when finished

## 🎯 Benefits

### For Citizens
- **Easy Access**: Simple web interface accessible from any device
- **Visual Evidence**: Photo upload capability for better issue documentation
- **Transparency**: Track issue status from report to resolution
- **Community Impact**: Contribute to improving local infrastructure

### For Local Authorities
- **Efficient Management**: Centralized dashboard for all reports
- **Prioritization**: Visual map for identifying problem areas
- **Accountability**: Clear status tracking and resolution workflow
- **Data Collection**: Structured database for analysis and planning

## 🔮 Future Enhancements

- **User Registration**: Allow citizens to create accounts and track their reports
- **Mobile App**: Native mobile application for easier reporting
- **Notifications**: Email/SMS notifications for status updates
- **Analytics Dashboard**: Data visualization for trend analysis
- **Multi-language Support**: Support for regional languages
- **Integration**: API endpoints for integration with municipal systems

## 🤝 Contributing

We welcome contributions to improve CivicIssueWeb! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

For questions, suggestions, or feedback:
- **Project Maintainer**: [vijay lokesh doni]
- **Email**: [vijaylokeshvl@gmail.com]
- **Repository**: [GitHub Repository Link]

---

**Let's work together to create better, well-maintained, and safe communities!** 💪

Every small report counts! 🏘️🗺️📸
