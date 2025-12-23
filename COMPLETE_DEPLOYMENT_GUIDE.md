# Complete Deployment Guide for TexLab

This guide provides detailed instructions for deploying the TexLab application to a production environment.

## Overview

Due to security restrictions on the current repository (GitHub secret scanning), we cannot directly push the code. Instead, we'll create a clean repository with the secured code.

## Step 1: Create a New Repository

1. Create a new repository on GitHub (or your preferred Git hosting service)
2. Do NOT initialize it with a README, .gitignore, or license

## Step 2: Prepare Your Local Repository

1. Navigate to your project directory:
   ```
   cd "d:\NSU\7th Semester\CSE299\NewProject syk 2 dec 12am"
   ```

2. Remove the existing Git history:
   ```
   rm -rf .git
   ```

3. Initialize a new Git repository:
   ```
   git init
   ```

4. Add all files:
   ```
   git add .
   ```

5. Commit the files:
   ```
   git commit -m "Initial commit with secure configuration"
   ```

6. Add the new remote repository:
   ```
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_NEW_REPO_NAME.git
   ```

7. Push to the new repository:
   ```
   git push -u origin main
   ```

## Step 3: Set Up Environment Variables

Create a `.env` file in your project root based on `.env.example`:

```
# Application Configuration
SECRET_KEY=your_secure_secret_key_here

# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_database_password
DB_NAME=email_verification

# SSLCommerce Configuration
SSLCOMMERCE_STORE_ID=your_sslcommerce_store_id
SSLCOMMERCE_STORE_PASS=your_sslcommerce_store_password
SSLCOMMERCE_API_URL=https://sandbox.sslcommerz.com/gwprocess/v4/api.php
SSLCOMMERCE_VALIDATION_URL=https://sandbox.sslcommerz.com/validator/api/validationserverAPI.php

# Google OAuth Configuration
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=https://yourdomain.com/auth/google/callback

# Email Configuration (SendGrid)
SENDGRID_API_KEY=your_sendgrid_api_key
MAIL_DEFAULT_SENDER=your@email.com
```

## Step 4: Deploy to Heroku (Recommended)

1. Install the Heroku CLI from https://devcenter.heroku.com/articles/heroku-cli

2. Login to Heroku:
   ```
   heroku login
   ```

3. Create a new Heroku app:
   ```
   heroku create your-app-name
   ```

4. Set environment variables:
   ```
   heroku config:set SECRET_KEY=your_secure_secret_key_here
   heroku config:set DB_HOST=your_database_host
   heroku config:set DB_USER=your_database_user
   heroku config:set DB_PASSWORD=your_database_password
   heroku config:set DB_NAME=your_database_name
   heroku config:set SSLCOMMERCE_STORE_ID=your_sslcommerce_store_id
   heroku config:set SSLCOMMERCE_STORE_PASS=your_sslcommerce_store_password
   heroku config:set GOOGLE_CLIENT_ID=your_google_client_id
   heroku config:set GOOGLE_CLIENT_SECRET=your_google_client_secret
   heroku config:set SENDGRID_API_KEY=your_sendgrid_api_key
   ```

5. Deploy the app:
   ```
   git push heroku main
   ```

6. Provision a database (optional, if you want to use Heroku's PostgreSQL):
   ```
   heroku addons:create heroku-postgresql:hobby-dev
   ```

## Step 5: Alternative Deployment Options

### Render (https://render.com)

1. Connect your GitHub repository to Render
2. Select "Web Service" when setting up
3. Set the build command to:
   ```
   pip install -r requirements.txt
   ```
4. Set the start command to:
   ```
   gunicorn app:app
   ```
5. Add environment variables in the Render dashboard

### PythonAnywhere (https://pythonanywhere.com)

1. Upload your code or clone your repository
2. Create a virtual environment and install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Set up the web app in the PythonAnywhere dashboard
4. Configure environment variables in the WSGI configuration file

## Step 6: Database Setup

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

## Step 7: Domain and SSL Configuration

Most hosting platforms provide automatic SSL certificates for custom domains:

1. Purchase a domain name from a registrar
2. Point your domain's DNS records to your hosting platform
3. Configure your hosting platform to respond to requests for your domain
4. Enable automatic SSL certificate provisioning

For Heroku:
```
heroku domains:add yourdomain.com
```

Then configure your DNS provider with the CNAME record provided by Heroku.

## Troubleshooting

Common issues and solutions:

1. **Module not found errors**: Ensure all dependencies are listed in requirements.txt
2. **Environment variables not loading**: Verify python-dotenv is installed and .env file is correctly formatted
3. **Database connection issues**: Check database credentials and connectivity
4. **OAuth errors**: Verify Google OAuth credentials and redirect URIs
5. **Email sending failures**: Check SendGrid API key and sender verification

## Getting Your Live Link

After successful deployment, your application will be accessible at:

- Heroku: https://your-app-name.herokuapp.com
- Render: https://your-app-name.onrender.com
- Custom domain: https://yourdomain.com

## Security Recommendations

1. Always use strong, randomly generated secret keys
2. Never commit sensitive credentials to version control
3. Use environment variables for all configuration
4. Regularly rotate API keys and credentials
5. Enable two-factor authentication on all accounts
6. Use HTTPS for all production traffic
7. Regularly update dependencies to patch security vulnerabilities

## Maintenance

1. Monitor application logs for errors
2. Set up alerts for critical issues
3. Regularly backup your database
4. Keep dependencies updated
5. Monitor resource usage (CPU, memory, disk space)