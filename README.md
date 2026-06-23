# Secure Coding Review of a Python Login Application

## Overview

This project focuses on reviewing a simple Python login application to identify potential security vulnerabilities and recommend secure coding practices. The review helps in understanding common security risks and the importance of writing secure code.

## Objective

To perform a security assessment of a Python application, identify vulnerabilities, and provide recommendations for improving application security.

## Technologies Used

* Python
* Visual Studio Code (VS Code)

## Application Description

The application is a basic login system that accepts a username and password from the user and verifies them against predefined credentials.

## Vulnerabilities Identified

### Hardcoded Credentials

The username and password are stored directly in the source code, which can expose sensitive information.

### Plain Text Password Storage

Passwords are stored in plain text rather than using secure hashing methods.

### No Login Attempt Restriction

The application allows unlimited login attempts, increasing the risk of brute-force attacks.

### Lack of Multi-Factor Authentication

The application depends only on a username and password for authentication.

## Recommendations

* Use password hashing techniques such as bcrypt.
* Store credentials securely in a database.
* Implement account lockout after multiple failed login attempts.
* Enable multi-factor authentication.
* Follow secure coding standards and conduct regular code reviews.

## Project Structure

* vulnerable_app.py
* README.md
* Secure_Coding_Review_Report.pdf
* Screenshot.png

## Learning Outcomes

* Understanding secure coding principles
* Identifying common software vulnerabilities
* Performing manual code reviews
* Applying cybersecurity best practices

## Author

Pravallika
