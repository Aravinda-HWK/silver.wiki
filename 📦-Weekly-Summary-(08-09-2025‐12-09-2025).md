## 🔧 Configuration & Infrastructure
- Replaced **`.env` file** with centralized **`silver.yaml`** configuration.  
- Configured **maildir quota**: **1GB per user**.  
- Limited **maximum users** to **100**.  
- Set **maximum email size**: **10MB**.  
- Added **Postfix rate limiting**:  
  - ⏱️ Max **10 new connections** per client per 60s.  
  - 📩 Max **100 messages** per client per 60s.  
- Configured **TLS communication** between **Thunder** and **Silver**.
- Enable POP3 Access While Keeping a Copy of Emails on the Server
- Enable Adding Virtual Users Without Rebuilding Postfix Container

---

## 👤 User Management
- Introduced **Thunder’s new user-schema** to define user blueprints and unique attributes.  
- Replaced inefficient **full-user fetch** with new **user existence check** endpoint.  
- Added **`users.yaml`** support to bulk-create multiple users at once.  
- Removed **admin user concept**.  
- Improved **password management**:  
  - 🔑 Passwords are **auto-generated** at creation.  
  - 🔒 Encrypted using **symmetric encryption**.  
  - 👀 Only visible to **admin** (requires decryption key).  
- Restrict External Access to Thunder IDP

---

## 📊 Load Testing
- Added [**Locust-based**](https://locust.io/#install) load testing framework.  
- Includes test coverage for:  
  - 📦 **Maildir quota enforcement**.  
  - ✉️ **Email size limits**.  
  - 👥 **User concurrency & rate limits**.

<img width="3020" height="700" alt="image" src="https://github.com/user-attachments/assets/b5643f22-0b4e-4bee-b3e8-c3be0dccfe7b" />

<img width="2390" height="1240" alt="image" src="https://github.com/user-attachments/assets/9fcfe262-49aa-4f2d-b1ab-7d0e6202647b" />

<img width="3024" height="1002" alt="image" src="https://github.com/user-attachments/assets/db68b417-83b9-4df8-916c-27f1e48d959f" />

