# HealthCare Patient Portal

A comprehensive healthcare management system built with Flask that allows patients to manage appointments, medical records, prescriptions, and bills. The system includes both patient and admin interfaces with features like appointment scheduling, reminder profiles, prescription management, and billing.

## Features

### Patient Features
- **User Registration & Authentication**: Secure sign-up and login system
- **Dashboard**: Centralized view of all patient information
- **File Management**: Upload and manage medical documents
- **Appointment Scheduling**: 
  - Book appointments with doctors
  - Choose specific rooms
  - Set appointment duration and reason
  - Create recurring appointments (weekly/daily)
  - Follow-up appointment tracking
- **Reminder System**:
  - Create custom reminder profiles
  - Set multiple reminders per appointment
  - Email/SMS/Notification options
  - Default reminder profile selection
- **Prescription Management**:
  - View prescribed medications
  - Online payment for prescriptions
  - Download/view prescription details
- **Billing**:
  - View all bills
  - Online payment
  - Bill history tracking

### Admin Features
- **Admin Authentication**: Secure admin login
- **Dashboard**: Overview of all users and system data
- **User Management**: View all registered users and their files
- **Appointment Management**: View all scheduled appointments
- **Resource Management**:
  - Add/remove doctors
  - Add/remove rooms
- **Billing Management**:
  - Create manual bills
  - View all bills
  - Delete bills
- **Prescription Management**: Create prescriptions for patients
- **File Access**: View/download any user's uploaded files

## Technologies Used

- **Backend**: Python 3.x, Flask
- **Data Processing**: Pandas (for data manipulation)
- **Machine Learning**: Scikit-learn (for predictive analytics features)
- **Data Storage**: JSON files (file-based storage)
- **Authentication**: SHA-256 password hashing
- **Frontend**: HTML Templates, Jinja2 templating

## Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

## Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/HealthCare-Patient-Portal.git
cd HealthCare-Patient-Portal
