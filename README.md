# CipherHide
Secure chat application using AES-256-GCM encryption and LSB image steganography to protect and hide confidential messages.

CipherHide – Cryptography and Steganography Chat App

A secure messaging application that combines Cryptography and Steganography to protect confidential communication. It encrypts messages and hides the encrypted data inside images, providing an additional layer of privacy and security.

Overview

CipherHide is a cybersecurity project designed to demonstrate secure communication using encryption and data hiding techniques.

The application allows users to encrypt text messages, embed encrypted messages inside images, share them securely, and extract and decrypt the hidden information using the correct key.

Features

- Secure User Registration and Login
- AES-256-GCM Message Encryption
- Image-Based Message Hiding using LSB Steganography
- Hidden Message Extraction
- Secure Message Decryption
- Image Upload and Sharing
- Message Integrity Verification
- Chat History Management
- User-Friendly Interface
- Responsive Web Application

Technologies Used

Technology| Purpose
Python| Backend development
Flask| Web application framework
HTML5| Application structure
CSS3| User interface design
JavaScript| Frontend functionality
AES-256-GCM| Secure message encryption
LSB Steganography| Hiding messages inside images
SQLite| Database management
SHA-256| Integrity verification

How It Works

1. The sender enters a confidential message.
2. The application encrypts the message using AES-256-GCM.
3. The encrypted message is embedded inside an image using LSB steganography.
4. The sender shares the image with the recipient.
5. The recipient extracts the hidden encrypted data.
6. The recipient decrypts the message using the correct key.
7. The original message is displayed securely.

Project Architecture

CipherHide
    |
    |-- User Authentication
    |
    |-- Secure Messaging
    |
    |-- Cryptography Module
    |      |
    |      |-- AES Encryption
    |      |-- AES Decryption
    |
    |-- Steganography Module
    |      |
    |      |-- Image Encoding
    |      |-- Hidden Data Extraction
    |
    |-- Integrity Verification
    |
    |-- Database Management
    |
    |-- Web Interface

Installation

1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/CipherHide.git

2. Navigate to the Project Directory

cd CipherHide

3. Install Dependencies

pip install -r requirements.txt

4. Run the Application

python app.py

5. Open in Browser

http://127.0.0.1:5000

Security Features

- AES-GCM authenticated encryption for confidentiality and integrity.
- Secure password hashing for user authentication.
- Image-based steganography for concealed communication.
- Cryptographic integrity verification.
- Separation of encryption and data hiding mechanisms.

Note: Steganography hides the existence of a message, while cryptography protects its contents. Both techniques work together to improve communication privacy.

Applications

- Secure private communication
- Cybersecurity education
- Confidential data sharing
- Information security research
- Digital privacy demonstrations

Project Objectives

- Understand cryptographic encryption and decryption.
- Implement image-based steganography.
- Develop a secure communication system.
- Demonstrate multiple layers of data protection.
- Explore practical cybersecurity techniques.

Future Enhancements

- End-to-end encrypted real-time messaging
- Multi-user private chat rooms
- Advanced image steganography algorithms
- Secure file sharing
- Two-factor authentication
- Improved key management
- Mobile application support

Disclaimer

This project is developed for educational and cybersecurity research purposes. It demonstrates cryptography and steganography concepts and should not be considered a fully audited production-grade secure messaging platform.

Author

Sai

License

This project is licensed under the MIT License.
