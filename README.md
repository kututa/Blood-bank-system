# Blood Bank & Donor Management System (BBDMS)

A comprehensive web-based blood bank management system that facilitates blood donation management, donor registration, blood request handling, and administrative operations for blood banks and healthcare organizations.

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Architecture](#project-architecture)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Running the Project](#running-the-project)
- [Usage Guide](#usage-guide)
- [Database Schema](#database-schema)
- [Authentication & Authorization](#authentication--authorization)
- [Security Considerations](#security-considerations)
- [Deployment Guide](#deployment-guide)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

The Blood Bank & Donor Management System (BBDMS) is designed to streamline blood donation operations by connecting blood donors with recipients in need. The system serves three primary user types:

- **Public Users**: Search for blood donors and submit blood requests
- **Registered Donors**: Manage profiles, view blood requests, and respond to urgent needs
- **Administrators**: Oversee all operations, manage donors, blood groups, and respond to queries

## ✨ Key Features

### Public Features
- **Blood Donor Search**: Search for available blood donors by blood group and location
- **Donor Registration**: Sign up as a blood donor with comprehensive profile information
- **Contact Blood Donors**: Submit blood requirement requests to registered donors
- **Contact Us**: Submit queries and feedback to administrators

### Donor Portal Features
- **Donor Login**: Secure authentication for registered donors
- **Profile Management**: Update personal information and contact details
- **View Blood Requests**: See incoming blood requests from people in need
- **Change Password**: Update account security credentials
- **Donation History**: Track blood donation activities

### Admin Panel Features
- **Dashboard**: Overview of system statistics (total donors, blood groups, requests)
- **Blood Group Management**: Add, edit, and manage blood group categories
- **Donor Management**: 
  - View all registered donors
  - Add new donors manually
  - Approve/reject donor registrations
  - Download donor records
- **Blood Request Management**: View and manage all blood requirement requests
- **Contact Query Management**: Respond to public queries
- **Page Management**: Update About Us and Why Become Donor pages
- **Contact Information Management**: Update organization contact details
- **Reports**: Generate and download donor reports

## 🛠 Tech Stack

### Frontend
- **HTML5**: Structure and semantic markup
- **CSS3**: Styling and responsive design
- **Bootstrap 4.x**: Responsive UI framework
- **JavaScript/jQuery**: Client-side interactivity
- **Font Awesome**: Icon library
- **Additional Libraries**:
  - Responsive Slides: Image carousel/slider
  - Chocolat.js: Lightbox functionality
  - jQuery UI: Enhanced UI components

### Backend
- **PHP 7.x/8.x**: Server-side scripting
- **PDO (PHP Data Objects)**: Database abstraction layer
- **Session Management**: User authentication and state management

### Database
- **MySQL/MariaDB**: Relational database management system
- **phpMyAdmin**: Database administration interface

### Development Tools
- **XAMPP/WAMP/LAMP**: Local development server stack
- **Git**: Version control (recommended)

## 📁 Project Architecture

### Folder Structure

```
Blood-bank-system/
├── admin/                          # Admin panel
│   ├── css/                        # Admin-specific stylesheets
│   ├── fonts/                      # Font files for admin panel
│   ├── img/                        # Admin panel images
│   ├── includes/                   # Admin configuration and includes
│   │   ├── config.php              # Database configuration
│   │   ├── header.php              # Admin header component
│   │   └── leftbar.php             # Admin sidebar navigation
│   ├── js/                         # Admin JavaScript files
│   ├── add-bloodgroup.php          # Add blood group functionality
│   ├── add-donor.php               # Add donor manually
│   ├── blood-requests.php          # View blood requests
│   ├── dashboard.php               # Admin dashboard
│   ├── donor-list.php              # List all donors
│   ├── download-records.php        # Export donor records
│   ├── forgot-password.php         # Password recovery
│   ├── index.php                   # Admin login page
│   ├── manage-bloodgroup.php       # Manage blood groups
│   ├── manage-conactusquery.php    # Manage contact queries
│   ├── manage-pages.php            # CMS page management
│   ├── profile.php                 # Admin profile
│   └── update-contactinfo.php      # Update contact information
│
├── css/                            # Public-facing stylesheets
│   ├── bootstrap.css               # Bootstrap framework
│   ├── style.css                   # Main stylesheet
│   ├── fontawesome-all.css         # Font Awesome icons
│   └── ...                         # Additional CSS files
│
├── images/                         # Public images and media
│
├── includes/                       # Public includes
│   ├── config.php                  # Database configuration
│   ├── header.php                  # Public header component
│   ├── footer.php                  # Public footer component
│   └── slider.php                  # Homepage slider
│
├── js/                             # Public JavaScript files
│   ├── jquery-2.2.3.min.js         # jQuery library
│   ├── bootstrap.js                # Bootstrap JS
│   └── ...                         # Additional JS libraries
│
├── SQL File/                       # Database files
│   └── bbdms.sql                   # Database schema and seed data
│
├── webfonts/                       # Web font files
│
├── about.php                       # About Us page
├── contact.php                     # Contact page
├── contact-blood.php               # Blood request submission
├── donor-list.php                  # Public donor list
├── index.php                       # Homepage
├── login.php                       # Donor login
├── logout.php                      # Logout functionality
├── profile.php                     # Donor profile page
├── search-donor.php                # Search donors by criteria
├── sign-up.php                     # Donor registration
├── change-password.php             # Password change
├── request-received.php            # View received requests (donor)
└── Readme.txt                      # Basic installation guide
```

### Application Flow

```
┌─────────────────┐
│   Public Site   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
┌───▼──┐  ┌──▼────┐
│Donor │  │ Admin │
│Panel │  │ Panel │
└──────┘  └───────┘
    │         │
    └────┬────┘
         │
    ┌────▼─────┐
    │ Database │
    └──────────┘
```

## 🚀 Installation & Setup

### Prerequisites

1. **Web Server**: XAMPP, WAMP, LAMP, or any Apache/Nginx server
2. **PHP**: Version 7.4 or higher (8.x recommended)
3. **MySQL/MariaDB**: Version 5.7 or higher
4. **phpMyAdmin**: For database management (usually included with XAMPP/WAMP)
5. **Web Browser**: Modern browser (Chrome, Firefox, Safari, Edge)

### Step-by-Step Installation

#### 1. Download and Extract

```bash
# Clone the repository or download the ZIP file
git clone <repository-url>
# OR extract the downloaded ZIP file
```

#### 2. Setup Web Server Directory

**For XAMPP:**
```bash
# Copy the project folder to XAMPP's htdocs directory
cp -r Blood-bank-system C:/xampp/htdocs/
```

**For WAMP:**
```bash
# Copy to WAMP's www directory
cp -r Blood-bank-system C:/wamp/www/
```

**For LAMP (Linux):**
```bash
# Copy to Apache's html directory
sudo cp -r Blood-bank-system /var/www/html/
# Set proper permissions
sudo chown -R www-data:www-data /var/www/html/Blood-bank-system
sudo chmod -R 755 /var/www/html/Blood-bank-system
```

#### 3. Start Web Server

**XAMPP:**
- Open XAMPP Control Panel
- Start Apache and MySQL services

**WAMP:**
- Start WAMP server
- Ensure Apache and MySQL are running (green indicator)

#### 4. Create Database

1. Open phpMyAdmin in your browser:
   ```
   http://localhost/phpmyadmin
   ```

2. Create a new database:
   - Click "New" in the left sidebar
   - Database name: `bbdms`
   - Collation: `utf8_general_ci`
   - Click "Create"

#### 5. Import Database Schema

1. In phpMyAdmin, select the `bbdms` database
2. Click the "Import" tab
3. Click "Choose File" and select:
   ```
   Blood-bank-system/SQL File/bbdms.sql
   ```
4. Click "Go" to import
5. Wait for the success message

#### 6. Configure Database Connection

The database configuration should already be set in:
- `includes/config.php` (public site)
- `admin/includes/config.php` (admin panel)

Default configuration:
```php
define('DB_HOST','localhost');
define('DB_USER','root');
define('DB_PASS','');
define('DB_NAME','bbdms');
```

**Note**: Modify these values if your database credentials differ.

#### 7. Verify Installation

Open your browser and navigate to:
```
http://localhost/Blood-bank-system
```

You should see the homepage with the blood bank slider.

## ⚙️ Configuration

### Database Configuration

Edit the configuration files if needed:

**Public Site** (`includes/config.php`):
```php
<?php 
define('DB_HOST','localhost');      // Database host
define('DB_USER','root');           // Database username
define('DB_PASS','your_password');  // Database password
define('DB_NAME','bbdms');          // Database name

try {
    $dbh = new PDO(
        "mysql:host=".DB_HOST.";dbname=".DB_NAME,
        DB_USER, 
        DB_PASS,
        array(PDO::MYSQL_ATTR_INIT_COMMAND => "SET NAMES 'utf8'")
    );
} catch (PDOException $e) {
    exit("Error: " . $e->getMessage());
}
?>
```

**Admin Panel** (`admin/includes/config.php`):
- Same configuration as above

### Environment Variables (Optional)

For production environments, consider using environment variables:

Create a `.env` file:
```env
DB_HOST=localhost
DB_USER=root
DB_PASS=your_secure_password
DB_NAME=bbdms
APP_ENV=production
```

### Session Configuration

Sessions are configured in PHP. Default settings are used, but you can customize in `php.ini`:

```ini
session.cookie_httponly = 1
session.use_strict_mode = 1
session.cookie_secure = 1  # Only if using HTTPS
```

## 🏃 Running the Project

### Development Environment

1. **Start the Server**:
   ```bash
   # XAMPP/WAMP: Start Apache and MySQL from control panel
   # LAMP: Services usually run automatically
   sudo systemctl start apache2
   sudo systemctl start mysql
   ```

2. **Access the Application**:
   - **Public Site**: `http://localhost/Blood-bank-system/`
   - **Admin Panel**: `http://localhost/Blood-bank-system/admin/`

3. **Default Credentials**:

   **Admin Login** (`/admin/`):
   - Username: `admin`
   - Password: `Test@123`

   **Donor Login** (`/login.php`):
   - Email: `amitk@gmail.com`
   - Password: `Test@123`
   
   Or register a new donor account via `/sign-up.php`

### Production Environment

1. **Upload Files**:
   - Upload all files to your web server via FTP/SFTP
   - Typical directory: `/public_html/` or `/var/www/html/`

2. **Configure Virtual Host** (Apache):
   ```apache
   <VirtualHost *:80>
       ServerName bloodbank.yourdomain.com
       DocumentRoot /var/www/html/Blood-bank-system
       
       <Directory /var/www/html/Blood-bank-system>
           AllowOverride All
           Require all granted
       </Directory>
       
       ErrorLog ${APACHE_LOG_DIR}/bbdms-error.log
       CustomLog ${APACHE_LOG_DIR}/bbdms-access.log combined
   </VirtualHost>
   ```

3. **Setup SSL Certificate** (Recommended):
   ```bash
   sudo certbot --apache -d bloodbank.yourdomain.com
   ```

4. **Set Permissions**:
   ```bash
   sudo chown -R www-data:www-data /var/www/html/Blood-bank-system
   sudo chmod -R 755 /var/www/html/Blood-bank-system
   ```

## 📖 Usage Guide

### For Public Users

1. **Search for Blood Donors**:
   - Navigate to "Search Blood Donor" from the menu
   - Select blood group and/or enter location
   - Click "Search" to view available donors
   - Contact donors directly using displayed information

2. **Submit Blood Request**:
   - Click on a donor from the search results
   - Fill out the blood request form
   - Submit your requirement

### For Donors

1. **Register as Donor**:
   - Click "Become a Donor" or navigate to `/sign-up.php`
   - Fill in personal details:
     - Full Name
     - Mobile Number
     - Email Address
     - Age and Gender
     - Blood Group
     - Address
     - Message/Availability
     - Password
   - Submit registration
   - Wait for admin approval

2. **Login**:
   - Navigate to `/login.php`
   - Enter email and password
   - Access donor dashboard

3. **View Blood Requests**:
   - Check "Requests Received" from your dashboard
   - Review details of people requesting blood
   - Contact them directly if you can help

4. **Update Profile**:
   - Navigate to "Profile" section
   - Update your contact information
   - Change availability status

### For Administrators

1. **Login**:
   - Navigate to `/admin/`
   - Enter username and password
   - Access admin dashboard

2. **Manage Blood Groups**:
   - Add new blood group types
   - View existing blood groups
   - Delete obsolete entries

3. **Manage Donors**:
   - View all registered donors
   - Approve/reject new registrations
   - Add donors manually
   - Download donor records for reporting

4. **Handle Blood Requests**:
   - View all blood requests in the system
   - Monitor request status
   - Generate reports

5. **Respond to Queries**:
   - Check "Manage Contact Us Queries"
   - Read public inquiries
   - Mark queries as resolved

6. **Update Content**:
   - Edit "About Us" page content
   - Update "Why Become Donor" information
   - Modify contact information

## 🔌 API Endpoints / Core Modules

While this is a traditional PHP application without RESTful APIs, here are the core modules:

### Public Modules

| File | Purpose | Method |
|------|---------|--------|
| `index.php` | Homepage with slider | GET |
| `about.php` | About Us page | GET |
| `contact.php` | Contact form submission | GET, POST |
| `search-donor.php` | Search donors by criteria | GET, POST |
| `donor-list.php` | Display all available donors | GET |
| `contact-blood.php` | Submit blood request to donor | POST |
| `sign-up.php` | Donor registration | POST |
| `login.php` | Donor authentication | POST |
| `logout.php` | Session termination | GET |
| `profile.php` | View/edit donor profile | GET, POST |
| `request-received.php` | View incoming blood requests | GET |
| `change-password.php` | Update password | POST |

### Admin Modules

| File | Purpose | Method |
|------|---------|--------|
| `admin/index.php` | Admin login | POST |
| `admin/dashboard.php` | Admin dashboard with statistics | GET |
| `admin/add-bloodgroup.php` | Add blood group | POST |
| `admin/manage-bloodgroup.php` | List/delete blood groups | GET, POST |
| `admin/add-donor.php` | Manually add donor | POST |
| `admin/donor-list.php` | View all donors | GET |
| `admin/blood-requests.php` | View all requests | GET |
| `admin/download-records.php` | Export donor data | GET |
| `admin/manage-conactusquery.php` | View contact queries | GET |
| `admin/manage-pages.php` | Edit CMS pages | POST |
| `admin/update-contactinfo.php` | Update organization info | POST |
| `admin/profile.php` | Admin profile management | GET, POST |
| `admin/change-password.php` | Admin password update | POST |
| `admin/forgot-password.php` | Password recovery | POST |

## 🔐 Authentication & Authorization

### Authentication Flow

#### Donor Authentication

```php
// login.php
1. User submits email and password
2. Password is hashed using MD5
3. Query checks tblblooddonars table
4. If valid:
   - Session 'bbdmsdid' stores donor ID
   - Session 'login' stores email
   - Redirect to index.php
5. If invalid:
   - Display error message
```

**Session Variables (Donor)**:
- `$_SESSION['bbdmsdid']`: Donor's unique ID
- `$_SESSION['login']`: Donor's email address

#### Admin Authentication

```php
// admin/index.php
1. User submits username and password
2. Password is hashed using MD5
3. Query checks tbladmin table
4. If valid:
   - Session 'alogin' stores username
   - Redirect to dashboard.php
5. If invalid:
   - Display error message
```

**Session Variables (Admin)**:
- `$_SESSION['alogin']`: Admin's username

### Authorization/Access Control

**Donor Pages**:
```php
// Check if donor is logged in
session_start();
if(strlen($_SESSION['login'])==0) {
    header('location:login.php');
}
```

**Admin Pages**:
```php
// Check if admin is logged in
session_start();
if(strlen($_SESSION['alogin'])==0) {
    header('location:index.php');
}
```

### Password Security

**Current Implementation**:
- Uses MD5 hashing for password storage
- Simple hash without salt

**⚠️ Security Warning**: MD5 is considered cryptographically broken. See [Security Considerations](#security-considerations) for improvements.

## 🗄️ Database Schema

### Tables Overview

#### 1. `tbladmin`
Stores administrator accounts.

| Column | Type | Description |
|--------|------|-------------|
| ID | INT(10) PK | Primary key |
| AdminName | VARCHAR(120) | Full name |
| UserName | VARCHAR(120) | Login username |
| MobileNumber | BIGINT(10) | Contact number |
| Email | VARCHAR(200) | Email address |
| Password | VARCHAR(200) | MD5 hashed password |
| AdminRegdate | TIMESTAMP | Registration timestamp |

#### 2. `tblblooddonars`
Stores registered blood donors.

| Column | Type | Description |
|--------|------|-------------|
| id | INT(11) PK | Primary key |
| FullName | VARCHAR(100) | Donor's full name |
| MobileNumber | CHAR(11) | Contact number |
| EmailId | VARCHAR(100) | Email address (unique) |
| Gender | VARCHAR(20) | Male/Female |
| Age | INT(11) | Donor's age |
| BloodGroup | VARCHAR(20) | Blood type (A+, B+, etc.) |
| Address | VARCHAR(255) | Physical address |
| Message | MEDIUMTEXT | Availability notes |
| PostingDate | TIMESTAMP | Registration date |
| status | INT(1) | 1=Active, 0=Inactive |
| Password | VARCHAR(250) | MD5 hashed password |

#### 3. `tblbloodgroup`
Master table for blood group types.

| Column | Type | Description |
|--------|------|-------------|
| id | INT(11) PK | Primary key |
| BloodGroup | VARCHAR(20) | Blood type name |
| PostingDate | TIMESTAMP | Created date |

**Sample Values**: A+, A-, B+, B-, AB+, AB-, O+, O-

#### 4. `tblbloodrequirer`
Stores blood requirement requests.

| Column | Type | Description |
|--------|------|-------------|
| ID | INT(10) PK | Primary key |
| BloodDonarID | INT(10) FK | Reference to donor |
| name | VARCHAR(250) | Requester's name |
| EmailId | VARCHAR(250) | Contact email |
| ContactNumber | BIGINT(10) | Phone number |
| BloodRequirefor | VARCHAR(250) | Relation (Father, Mother, etc.) |
| Message | MEDIUMTEXT | Additional details |
| ApplyDate | TIMESTAMP | Request date |

#### 5. `tblcontactusinfo`
Organization contact information.

| Column | Type | Description |
|--------|------|-------------|
| id | INT(11) PK | Primary key |
| Address | TINYTEXT | Organization address |
| EmailId | VARCHAR(255) | Contact email |
| ContactNo | CHAR(11) | Phone number |

#### 6. `tblcontactusquery`
Public contact form submissions.

| Column | Type | Description |
|--------|------|-------------|
| id | INT(11) PK | Primary key |
| name | VARCHAR(100) | Sender's name |
| EmailId | VARCHAR(120) | Sender's email |
| ContactNumber | CHAR(11) | Phone number |
| Message | LONGTEXT | Query message |
| PostingDate | TIMESTAMP | Submission date |
| status | INT(11) | Resolved status |

#### 7. `tblpages`
CMS pages content.

| Column | Type | Description |
|--------|------|-------------|
| id | INT(11) PK | Primary key |
| PageName | VARCHAR(255) | Page title |
| type | VARCHAR(255) | Page type identifier |
| detail | LONGTEXT | HTML content |

### Database Relationships

```
tblblooddonars
    ├── BloodGroup (references tblbloodgroup.BloodGroup)
    └── id (referenced by tblbloodrequirer.BloodDonarID)

tblbloodrequirer
    └── BloodDonarID (references tblblooddonars.id)
```

### Entity-Relationship Diagram

```
┌─────────────┐         ┌──────────────┐
│  tbladmin   │         │tblbloodgroup │
└─────────────┘         └──────────────┘
                               │
                               │ (lookup)
                               ▼
┌──────────────────────────────────────┐
│        tblblooddonars                │
│  ├── BloodGroup (FK)                 │
└──────────────┬───────────────────────┘
               │
               │ (1:N)
               ▼
┌──────────────────────────────┐
│    tblbloodrequirer          │
│  └── BloodDonarID (FK)       │
└──────────────────────────────┘

┌──────────────────┐    ┌──────────────────┐
│tblcontactusquery │    │tblcontactusinfo  │
└──────────────────┘    └──────────────────┘

┌──────────────────┐
│    tblpages      │
└──────────────────┘
```

## 🛡️ Security Considerations

### Current Security Issues

#### 1. **Weak Password Hashing** ⚠️ HIGH PRIORITY
**Issue**: Uses MD5 hashing without salt
```php
$password=md5($_POST['password']);
```

**Recommendation**: Upgrade to bcrypt or Argon2
```php
// Registration
$password = password_hash($_POST['password'], PASSWORD_BCRYPT);

// Login verification
if(password_verify($_POST['password'], $hashedPasswordFromDB)) {
    // Login successful
}
```

#### 2. **SQL Injection Protection** ✅ GOOD
The application uses PDO prepared statements, which is excellent:
```php
$query->bindParam(':email',$email,PDO::PARAM_STR);
```

**Status**: Protected against SQL injection

#### 3. **XSS Protection** ⚠️ MEDIUM PRIORITY
**Issue**: Some outputs use `htmlentities()`, but not consistently

**Recommendation**: Always escape output
```php
echo htmlspecialchars($data, ENT_QUOTES, 'UTF-8');
```

#### 4. **Session Security** ⚠️ MEDIUM PRIORITY
**Issue**: Basic session configuration

**Recommendation**: Enhance session security
```php
// At the start of config.php
ini_set('session.cookie_httponly', 1);
ini_set('session.use_strict_mode', 1);
if(isset($_SERVER['HTTPS'])) {
    ini_set('session.cookie_secure', 1);
}
session_start();
```

#### 5. **CSRF Protection** ⚠️ MEDIUM PRIORITY
**Issue**: No CSRF tokens in forms

**Recommendation**: Implement CSRF protection
```php
// Generate token
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));

// In forms
<input type="hidden" name="csrf_token" value="<?php echo $_SESSION['csrf_token']; ?>">

// Validate on submission
if($_POST['csrf_token'] !== $_SESSION['csrf_token']) {
    die('CSRF token validation failed');
}
```

#### 6. **File Upload Security** ⚠️ LOW PRIORITY
**Issue**: No file upload functionality detected, but if added, ensure validation

**Recommendation**: If implementing file uploads:
```php
$allowed = ['jpg', 'jpeg', 'png', 'pdf'];
$fileExt = strtolower(pathinfo($_FILES['file']['name'], PATHINFO_EXTENSION));
if(!in_array($fileExt, $allowed)) {
    die('Invalid file type');
}
```

#### 7. **HTTPS/SSL** ⚠️ HIGH PRIORITY (Production)
**Issue**: No HTTPS enforcement

**Recommendation**: 
- Force HTTPS in production
- Add to `.htaccess`:
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

### Security Checklist

- [ ] Upgrade password hashing to bcrypt
- [ ] Implement CSRF protection
- [ ] Add rate limiting for login attempts
- [ ] Enable HTTPS in production
- [ ] Configure secure session settings
- [ ] Add input sanitization for all user inputs
- [ ] Implement proper error logging (don't expose errors to users)
- [ ] Regular security audits and penetration testing
- [ ] Keep PHP and dependencies updated
- [ ] Implement account lockout after failed login attempts
- [ ] Add email verification for new registrations
- [ ] Implement password strength requirements

## 🧪 Testing Strategy

Currently, the application does not have automated tests. Here's a recommended testing approach:

### Manual Testing Checklist

#### Public User Flows
- [ ] Homepage loads correctly
- [ ] Search donor by blood group
- [ ] Search donor by location
- [ ] View donor list
- [ ] Submit blood request
- [ ] Submit contact form
- [ ] View About Us page

#### Donor Flows
- [ ] Register new donor account
- [ ] Login with valid credentials
- [ ] Login fails with invalid credentials
- [ ] View profile
- [ ] Update profile information
- [ ] Change password
- [ ] View received blood requests
- [ ] Logout successfully

#### Admin Flows
- [ ] Admin login
- [ ] View dashboard statistics
- [ ] Add blood group
- [ ] Manage blood groups
- [ ] Add donor manually
- [ ] View donor list
- [ ] Approve/reject donor
- [ ] View blood requests
- [ ] Download donor records
- [ ] Manage contact queries
- [ ] Update CMS pages
- [ ] Update contact information
- [ ] Change admin password
- [ ] Logout successfully

### Recommended Automated Testing

#### Unit Testing (PHPUnit)
```bash
composer require --dev phpunit/phpunit
```

**Example Test**:
```php
use PHPUnit\Framework\TestCase;

class DatabaseTest extends TestCase {
    public function testDatabaseConnection() {
        require 'includes/config.php';
        $this->assertNotNull($dbh);
    }
}
```

#### Integration Testing
- Test database queries
- Test authentication flows
- Test form submissions

#### Security Testing
- **OWASP ZAP**: Automated security scanning
- **SQLMap**: SQL injection testing
- **Burp Suite**: Web application security testing

### Browser Testing
Test on multiple browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📦 Deployment Guide

### Pre-Deployment Checklist

- [ ] Backup current database
- [ ] Test all features in staging environment
- [ ] Update database credentials for production
- [ ] Configure error reporting (off for production)
- [ ] Setup SSL certificate
- [ ] Configure server firewall
- [ ] Setup automated backups
- [ ] Implement monitoring

### Deployment Steps

#### 1. Prepare Production Server

**Server Requirements**:
- Linux server (Ubuntu 20.04+ recommended)
- Apache 2.4+ or Nginx 1.18+
- PHP 8.0+ with extensions: PDO, pdo_mysql, mbstring, json
- MySQL 8.0+ or MariaDB 10.5+
- SSL certificate

#### 2. Install Dependencies

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Apache, MySQL, PHP
sudo apt install apache2 mysql-server php php-mysql php-mbstring php-json -y

# Enable Apache modules
sudo a2enmod rewrite
sudo a2enmod ssl
sudo systemctl restart apache2
```

#### 3. Setup Database

```bash
# Secure MySQL installation
sudo mysql_secure_installation

# Create database and user
sudo mysql -u root -p
```

```sql
CREATE DATABASE bbdms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'bbdms_user'@'localhost' IDENTIFIED BY 'strong_password_here';
GRANT ALL PRIVILEGES ON bbdms.* TO 'bbdms_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 4. Upload Files

```bash
# Using SCP
scp -r Blood-bank-system/ user@server:/var/www/html/

# Or using Git
cd /var/www/html/
git clone <repository-url> Blood-bank-system
```

#### 5. Set Permissions

```bash
sudo chown -R www-data:www-data /var/www/html/Blood-bank-system
sudo chmod -R 755 /var/www/html/Blood-bank-system
```

#### 6. Configure Database

Edit configuration files:
```bash
sudo nano /var/www/html/Blood-bank-system/includes/config.php
sudo nano /var/www/html/Blood-bank-system/admin/includes/config.php
```

Update credentials:
```php
define('DB_HOST','localhost');
define('DB_USER','bbdms_user');
define('DB_PASS','strong_password_here');
define('DB_NAME','bbdms');
```

#### 7. Import Database

```bash
mysql -u bbdms_user -p bbdms < /var/www/html/Blood-bank-system/SQL\ File/bbdms.sql
```

#### 8. Configure Apache Virtual Host

```bash
sudo nano /etc/apache2/sites-available/bloodbank.conf
```

```apache
<VirtualHost *:80>
    ServerName bloodbank.yourdomain.com
    ServerAdmin admin@yourdomain.com
    DocumentRoot /var/www/html/Blood-bank-system
    
    <Directory /var/www/html/Blood-bank-system>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/bloodbank-error.log
    CustomLog ${APACHE_LOG_DIR}/bloodbank-access.log combined
</VirtualHost>
```

Enable site:
```bash
sudo a2ensite bloodbank.conf
sudo systemctl reload apache2
```

#### 9. Setup SSL with Let's Encrypt

```bash
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache -d bloodbank.yourdomain.com
```

#### 10. Configure PHP for Production

Edit `php.ini`:
```bash
sudo nano /etc/php/8.0/apache2/php.ini
```

Update settings:
```ini
display_errors = Off
log_errors = On
error_log = /var/log/php/error.log
upload_max_filesize = 10M
post_max_size = 10M
max_execution_time = 30
```

Create log directory:
```bash
sudo mkdir /var/log/php
sudo chown www-data:www-data /var/log/php
```

Restart Apache:
```bash
sudo systemctl restart apache2
```

#### 11. Setup Automated Backups

Create backup script:
```bash
sudo nano /usr/local/bin/backup-bbdms.sh
```

```bash
#!/bin/bash
BACKUP_DIR="/var/backups/bbdms"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup database
mysqldump -u bbdms_user -p'password' bbdms > $BACKUP_DIR/bbdms_$DATE.sql

# Backup files
tar -czf $BACKUP_DIR/files_$DATE.tar.gz /var/www/html/Blood-bank-system

# Keep only last 7 days of backups
find $BACKUP_DIR -name "*.sql" -mtime +7 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete
```

Make executable:
```bash
sudo chmod +x /usr/local/bin/backup-bbdms.sh
```

Add to crontab:
```bash
sudo crontab -e
# Add this line for daily backup at 2 AM
0 2 * * * /usr/local/bin/backup-bbdms.sh
```

#### 12. Setup Monitoring

Install monitoring tools:
```bash
# Install basic monitoring
sudo apt install htop iotop nethogs -y
```

Consider using:
- **Uptime Robot**: External uptime monitoring
- **New Relic**: Application performance monitoring
- **Prometheus + Grafana**: Advanced monitoring stack

### Post-Deployment

1. **Verify Installation**:
   - Access the site via browser
   - Test all major features
   - Check error logs

2. **Security Scan**:
   ```bash
   # Run security scanner
   nikto -h https://bloodbank.yourdomain.com
   ```

3. **Performance Test**:
   ```bash
   # Use Apache Bench
   ab -n 1000 -c 10 https://bloodbank.yourdomain.com/
   ```

4. **Monitor Logs**:
   ```bash
   # Watch access logs
   tail -f /var/log/apache2/bloodbank-access.log
   
   # Watch error logs
   tail -f /var/log/apache2/bloodbank-error.log
   ```

### Rollback Plan

If deployment fails:

1. **Restore Database**:
   ```bash
   mysql -u bbdms_user -p bbdms < /var/backups/bbdms/bbdms_YYYYMMDD_HHMMSS.sql
   ```

2. **Restore Files**:
   ```bash
   tar -xzf /var/backups/bbdms/files_YYYYMMDD_HHMMSS.tar.gz -C /
   ```

## 🤝 Contributing

We welcome contributions to improve the Blood Bank & Donor Management System!

### How to Contribute

1. **Fork the Repository**
   ```bash
   # Click "Fork" on GitHub or clone directly
   git clone <repository-url>
   cd Blood-bank-system
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b bugfix/issue-description
   ```

3. **Make Your Changes**
   - Write clean, readable code
   - Follow existing code style
   - Add comments where necessary
   - Test thoroughly

4. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "feat: Add feature description"
   # or
   git commit -m "fix: Fix issue description"
   ```

   **Commit Message Convention**:
   - `feat:` New feature
   - `fix:` Bug fix
   - `docs:` Documentation changes
   - `style:` Code formatting
   - `refactor:` Code refactoring
   - `test:` Adding tests
   - `chore:` Maintenance tasks

5. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create Pull Request**
   - Go to GitHub and create a pull request
   - Describe your changes clearly
   - Reference any related issues

### Development Guidelines

#### Code Style
- Use consistent indentation (4 spaces)
- Follow PHP PSR-12 coding standards
- Use meaningful variable and function names
- Add PHPDoc comments for functions

#### Database Changes
- Always provide migration scripts
- Include rollback procedures
- Document schema changes

#### Security
- Never commit sensitive data (passwords, API keys)
- Validate and sanitize all user inputs
- Use prepared statements for database queries

#### Testing
- Test all changes locally before submitting
- Include test cases if possible
- Verify browser compatibility

### Reporting Issues

When reporting bugs:
1. Search existing issues first
2. Provide clear title and description
3. Include steps to reproduce
4. Specify environment details (OS, PHP version, browser)
5. Add screenshots if applicable

### Feature Requests

When suggesting features:
1. Check if it's already requested
2. Explain the use case clearly
3. Describe expected behavior
4. Consider implementation complexity

## 📄 License

This project is licensed under the MIT License.

```
MIT License

Copyright (c) 2024 Blood Bank & Donor Management System

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📞 Support & Contact

For questions, issues, or suggestions:

- **GitHub Issues**: [Create an issue](https://github.com/your-repo/issues)
- **Email**: support@bloodbank.example.com
- **Documentation**: [Wiki](https://github.com/your-repo/wiki)

---

## 🙏 Acknowledgments

- Bootstrap framework for responsive UI
- Font Awesome for icons
- jQuery and related libraries
- All contributors and testers

---

## 📊 Project Status

- **Version**: 2.4
- **Status**: Active Development
- **Last Updated**: January 2024
- **PHP Version**: 7.4+ / 8.x
- **Database**: MySQL 5.7+ / MariaDB 10.4+

---

## 🗺️ Roadmap

### Planned Features
- [ ] Email notifications for blood requests
- [ ] SMS integration for urgent requests
- [ ] Advanced search filters
- [ ] Donor badge system
- [ ] Blood donation history tracking
- [ ] Mobile app development
- [ ] API development for third-party integration
- [ ] Multi-language support
- [ ] Blood availability dashboard
- [ ] Appointment scheduling system

### Improvements
- [ ] Migrate to bcrypt password hashing
- [ ] Implement CSRF protection
- [ ] Add automated testing suite
- [ ] Improve accessibility (WCAG compliance)
- [ ] Optimize database queries
- [ ] Implement caching mechanism
- [ ] Add real-time notifications
- [ ] Enhance admin analytics

---

**Note**: This project is designed to save lives by connecting blood donors with those in need. Every contribution helps make healthcare more accessible. Thank you for your interest and support! 🩸❤️
# Blood-bank-system
