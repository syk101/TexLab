# Deployment Guide

This document explains how to deploy the TexLab application to various hosting platforms.

## Prerequisites

1. A GitHub account
2. A hosting platform account (Heroku, Render, etc.)
3. Environment variables set up (see .env.example)

## Environment Variables

Before deploying, you need to set the following environment variables:

- `SECRET_KEY`: A secure secret key for Flask sessions
- `DB_HOST`: Database host (default: localhost)
- `DB_USER`: Database user (default: root)
- `DB_PASSWORD`: Database password (default: empty)
- `DB_NAME`: Database name (default: email_verification)
- `SSLCOMMERCE_STORE_ID`: Your SSLCommerce store ID
- `SSLCOMMERCE_STORE_PASS`: Your SSLCommerce store password
- `GOOGLE_CLIENT_ID`: Your Google OAuth client ID
- `GOOGLE_CLIENT_SECRET`: Your Google OAuth client secret
- `SENDGRID_API_KEY`: Your SendGrid API key
- `MAIL_DEFAULT_SENDER`: Your default email sender address

## Deployment Options

### Option 1: Heroku (Recommended)

1. Create a Heroku account at https://heroku.com
2. Install the Heroku CLI
3. Clone your repository:
   ```
   git clone <your-repo-url>
   cd <repo-name>
   ```
4. Login to Heroku:
   ```
   heroku login
   ```
5. Create a new Heroku app:
   ```
   heroku create your-app-name
   ```
6. Set environment variables:
   ```
   heroku config:set SECRET_KEY=your_secret_key_here
   heroku config:set GOOGLE_CLIENT_ID=your_google_client_id
   heroku config:set GOOGLE_CLIENT_SECRET=your_google_client_secret
   # ... set other environment variables
   ```
7. Deploy the app:
   ```
   git push heroku main
   ```
8. Provision a database addon if needed:
   ```
   heroku addons:create heroku-postgresql:hobby-dev
   ```

### Option 2: Render

1. Create a Render account at https://render.com
2. Connect your GitHub repository to Render
3. Select "Web Service" when setting up
4. Set the build command to:
   ```
   pip install -r requirements.txt
   ```
5. Set the start command to:
   ```
   gunicorn app:app
   ```
6. Add environment variables in the Render dashboard
7. Click "Create Web Service"

### Option 3: PythonAnywhere

1. Create a PythonAnywhere account at https://pythonanywhere.com
2. Upload your code or clone your repository
3. Create a virtual environment and install dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Set up the web app in the PythonAnywhere dashboard
5. Configure environment variables in the WSGI configuration file

## Database Setup

After deployment, you'll need to set up your database:

1. Create the database:
   ```sql
   CREATE DATABASE email_verification;
   ```

2. Create the users table:
   ```sql
   CREATE TABLE IF NOT EXISTS users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       email VARCHAR(255) NOT NULL UNIQUE,
       password VARCHAR(255) NOT NULL,
       otp VARCHAR(6),
       is_verified TINYINT(1) DEFAULT 0,
       reset_token VARCHAR(255),
       reset_token_expires DATETIME,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

## Troubleshooting

- If you encounter module not found errors, make sure all dependencies are listed in requirements.txt
- If environment variables are not loading, ensure python-dotenv is installed
- For database connection issues, verify your database credentials and connectivity