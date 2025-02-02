# Arad SMS Hub API Documentation

Welcome to the **Arad SMS Hub API** documentation. This guide will help you integrate with our powerful SMS platform, which handles over **250 million messages daily**, covering **65% of Iran's SMS traffic**. Trusted by major organizations like **Asiatech**, **ArianTel**, **Jiring**, and leading banks such as **Bank Mellat**, **Bank Sepah**, **Bank Melli**, **Bank Saderat** and etc.

---

## Table of Contents
1. [Introduction](#introduction)
2. [Authentication](#authentication)
3. [API Endpoints](#api-endpoints)
4. [Error Codes](#error-codes)
5. [Sample Requests](#sample-requests)
6. [Contact & Support](#contact--support)

---

## Introduction
The **Arad SMS Hub API** offers a wide range of messaging services, allowing developers to send, manage, and track SMS communications efficiently. With robust infrastructure and advanced reporting capabilities, businesses can streamline their messaging workflows and ensure reliable delivery.

Developers can access these services by registering with the Arad SMS Hub platform. Once registered, users can authenticate and start integrating the API into their applications.

For detailed API documentation and live testing, visit our [Swagger Documentation](https://api.aradvas.ir/swagger/index.html).

---

## Authentication
The Arad SMS Hub API supports three methods of authentication:

1. **Basic Authentication:**
   - This method encodes the username and password in Base64 and includes it in the `Authorization` header.
   - **Note:** Due to security vulnerabilities, this method is not recommended.
   
   **Example:**
   ```
   Username: AradUser
   Password: AradPassword
   
   Base64("AradUser:AradPassword") => QXJhZFVzZXI6QXJhZFBhc3N3b3Jk
   
   Authorization: Basic QXJhZFVzZXI6QXJhZFBhc3N3b3Jk
   ```

2. **Bearer Token:**
   - Obtain a token by calling the `/connect/token` endpoint with your credentials. The token is valid for 5 minutes.

   **Request:**
   ```http
   POST https://baseAddress/connect/token
   Content-Type: application/x-www-form-urlencoded

   Body:
   grant_type=password&username=YOUR_USERNAME&password=YOUR_PASSWORD&scope=ApiAccess
   ```

   **Response:**
   ```json
   {
       "access_token": "Your token",
       "expires_at": "2022-08-01T05:02:37Z",
       "scope": "ApiAccess"
   }
   ```

3. **API Key:**
   - Generate an API Key from your dashboard and include it in the `X-API-Key` header.

   **Example:**
   ```http
   X-API-Key: YOUR_API_KEY
   ```

To enable API access, ensure your IP address is registered with Arad. Contact support for IP whitelisting.

---

Ready to proceed with the next section on **API Endpoints** after you've uploaded this to GitHub!
