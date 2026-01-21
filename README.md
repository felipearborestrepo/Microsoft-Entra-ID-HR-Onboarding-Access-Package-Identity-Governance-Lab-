# 🆔 Microsoft Entra ID — HR Onboarding Access Package (Identity Governance Lab)

<img width="1536" height="1024" alt="516ddd86-0c75-4497-a40e-6345c59a27b5" src="https://github.com/user-attachments/assets/d347efe7-16ee-4ddf-b02c-8058988a730f" />

This project demonstrates how to build a **real enterprise HR onboarding workflow** using Microsoft Entra ID Entitlement Management.

It simulates how new employees can **request access**, go through an **approval workflow**, and automatically receive access to required resources — with full audit visibility.

---

# 🧱 PHASE 1 — Foundation Setup

## ✅ STEP 1 — Create security groups

Path:  
Microsoft Entra ID → Groups → New group

Create:

• ENT-HR-Users  
• ENT-Apps-Basic  

Type: Security  
Membership: Assigned  

Add:

• One normal user  
• One HR user  

📸 Screenshot: group list + members

<img width="1094" height="583" alt="1" src="https://github.com/user-attachments/assets/a210972a-b61b-4dd5-9230-79c5a1e91b68" />

---

## ✅ STEP 2 — Verify test users

Path:  
Microsoft Entra ID → Users

Confirm you have:

✔ Admin  
✔ Normal user  
✔ HR user  

📸 Screenshot: users list

<img width="1097" height="565" alt="2" src="https://github.com/user-attachments/assets/6a1ffdad-d032-4757-943f-0db787cc3c95" />

---

# 🧱 PHASE 2 — Entitlement Management Core

## ✅ STEP 3 — Create a catalog

Path:  
Microsoft Entra ID → Identity Governance → Entitlement management → Catalogs

Click:  
👉 New catalog

Name:  
ENT-Onboarding-Catalog  

Description:  
Enterprise onboarding and access governance catalog  

Enable for external users: ✔  

Create.

📸 Screenshot: catalog created

<img width="1366" height="603" alt="3" src="https://github.com/user-attachments/assets/a2192f47-abe1-4a9d-a2ea-4af5b1c6c2b2" />

---

## ✅ STEP 4 — Create access package

Open your catalog → Access packages → New

Name:  
HR-Onboarding-Package  

Description:  
Automated onboarding for HR users  

Create.

📸 Screenshot: access package created

<img width="828" height="503" alt="4" src="https://github.com/user-attachments/assets/22e7ade0-31ec-4607-b390-d0f7448f4d8b" />

<img width="794" height="565" alt="5" src="https://github.com/user-attachments/assets/13780b3c-2b22-467f-a7b9-18c451c55273" />

---

## ✅ STEP 5 — Add resources (what access is granted)

Inside access package → Resource roles → Add

Add:

✔ ENT-HR-Users → Member  
✔ Any enterprise app you created → User  

Next → Add.

📸 Screenshot: resources assigned

<img width="1096" height="559" alt="6" src="https://github.com/user-attachments/assets/891efb4e-267f-43d5-83b6-57ee12bcd13d" />

<img width="1091" height="564" alt="7" src="https://github.com/user-attachments/assets/9e6af09d-99bd-4604-b9c0-6eb16d671ec8" />

---

# 🧱 PHASE 3 — Automation Policy (Joiner + Leaver)

## ✅ STEP 6 — Create assignment policy

Access package → Policies → New

Configure:

Who can request  
✔ Users in your tenant  

Approval  
✔ Required  
Approver: your admin account  

Request settings  
✔ Allow users to request access  

Lifecycle  
✔ Expire access after: 7 days  
✔ Remove access when assignment expires  

Create.

📸 Screenshot: policy configuration

<img width="1071" height="462" alt="8" src="https://github.com/user-attachments/assets/7fd137fb-3c07-4198-a454-d66456b243ee" />

<img width="1098" height="548" alt="9" src="https://github.com/user-attachments/assets/ff8646d4-ffeb-4a69-9d30-c37b961b5e94" />

<img width="948" height="155" alt="10" src="https://github.com/user-attachments/assets/929a4cfb-6679-43b1-9775-c71180c642c7" />

<img width="1096" height="559" alt="12" src="https://github.com/user-attachments/assets/a9de11b1-19a6-43c9-8297-acbf60e9c63c" />

---

# 🧱 PHASE 4 — Test Joiner Automation

## ✅ STEP 7 — Request access (Joiner)

Open incognito window.

Login as your normal user.

Go to:  
https://myaccess.microsoft.com  

Find:  
HR-Onboarding-Package  

Request access.

📸 Screenshot: access request

<img width="520" height="394" alt="13" src="https://github.com/user-attachments/assets/153cd181-7566-49bc-a9e0-628de3d5032a" />

<img width="1371" height="589" alt="14" src="https://github.com/user-attachments/assets/1fd2e836-2bd2-4a01-a014-1f91d8651d14" />

---

## ✅ STEP 8 — Approve request

Login as admin.

Go to:  
Identity Governance → Entitlement management → Requests  

Approve the request.

📸 Screenshot: approval

<img width="522" height="221" alt="15(1)" src="https://github.com/user-attachments/assets/53bcc013-1865-4ff2-a34b-446837b2cfe9" />

<img width="1112" height="565" alt="15" src="https://github.com/user-attachments/assets/b2beecd1-9cf2-4f3f-8d20-d49b2dc80d0c" />

<img width="743" height="218" alt="16" src="https://github.com/user-attachments/assets/728260a2-99cd-44ad-b21f-a032e8dfcf98" />

---

## ✅ STEP 9 — Verify automatic access

Check:

• User added to ENT-HR-Users  
• App assigned automatically  

📸 Screenshot:  
• Group membership  
• App access

<img width="1364" height="603" alt="17" src="https://github.com/user-attachments/assets/30b18fa2-cd3b-4794-a20c-82ca015740ce" />

---

# 🧱 PHASE 5 — Test Leaver Automation

## ✅ STEP 10 — Remove access (Leaver)

Option A (manual):  
Access package → Assignments → Remove user  

Option B (preferred):  
Edit policy → Expire assignment  

Confirm:

✔ Group membership removed  
✔ App access removed  

📸 Screenshot: removed access

<img width="1090" height="560" alt="18" src="https://github.com/user-attachments/assets/2ca52c3c-6f4a-4ba1-bb45-376e4688fcca" />

---

# 🧱 PHASE 6 — Audit & Evidence

## ✅ STEP 11 — Review audit logs

Path:  
Microsoft Entra ID → Monitoring → Audit logs  

Filter:

Category = Identity Governance  

Open events showing:

• Access requested  
• Access approved  
• Access removed  

📸 Screenshot: audit logs

<img width="1091" height="559" alt="19" src="https://github.com/user-attachments/assets/1614162b-1bae-49fa-9ca2-4ba4295852ce" />

---

# 🏁 Outcome

This lab demonstrates a **full enterprise joiner–leaver workflow** using Microsoft Entra Identity Governance:

✔ Self-service access requests  
✔ Approval enforcement  
✔ Automated provisioning  
✔ Time-bound access  
✔ Automatic deprovisioning  
✔ Full audit visibility  
