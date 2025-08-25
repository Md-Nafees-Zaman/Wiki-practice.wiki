

<h2 align="center"> JU Transport Requisition System </h2>

<p align="center">
  <img src="https://github.com/user-attachments/assets/35e476ba-285b-46b9-a6da-182c83b9e12b" alt="JUH" width="400">
</p>


## **1. TEAM AND TITLE DETAILS**

**PROJECT TITLE:** JU TRANSPORT REQUISITION SYSTEM  

**TEAM MEMBERS:**  
1. **AL-AMIN** (ID: **382**, EXAM ROLL: **210902**)  
2. **ANJUMAN EKRA** (ID: **2116**, EXAM ROLL: **202164**)  
3. **ANIK TALUKDER BIJOY** (ID: **2175**, EXAM ROLL: **202208**)  
4. **MD NAFEES ZAMAN** (ID: **2273**, EXAM ROLL: **202218**)

## **2. OVERVIEW OF THE PROJECT**

The **JU TRANSPORT REQUISITION SYSTEM** is a web-based platform designed to simplify and digitalize the transport requisition process for students, faculty, and staff of Jahangirnagar University.  

- **PURPOSE / STORY:**  
  Replaces the traditional manual requisition process with an automated digital solution, reducing paperwork, saving time, and ensuring transparency.  

- **TARGET PLATFORM:**  
  Web Application (accessible via desktop, laptop, and mobile browsers).  

- **VISUAL STYLE:**  
  A **clean and modern interface** with university branding colors (green and white), simple icons, and user-friendly navigation.  

- **AUDIO STYLE:**  
  Minimal sound effects such as:  
  - **Click sound** for button interactions  
  - **Notification alert** for approval/rejection updates  
  - **Error beep** for invalid inputs or login failures  

---

## **3. PROJECT FLOW SCREENS AND FLOW**

The **JU TRANSPORT REQUISITION SYSTEM** consists of a set of connected screens through which users and administrators interact. Below is the project flow:  

---

### **MAIN SCREENS**
1. **HOMEPAGE** – Welcome message, login/register options.  
2. **LOGIN / REGISTER SCREEN** – User authentication (students, faculty, admin).  
3. **DASHBOARD**  
   - **USER DASHBOARD:** Create new requisition, view request status, check notifications.  
   - **ADMIN DASHBOARD:** View pending requests, approve/reject requisitions, manage reports.  
4. **REQUISITION FORM SCREEN** – Submit details (date, time, pickup, drop-off, vehicle type).  
5. **STATUS TRACKING SCREEN** – Displays approved, pending, and rejected requests.  
6. **NOTIFICATION SCREEN** – Alerts for approvals, rejections, or updates.  
7. **REPORTS / CLOSING SCREEN** – Download requisition summary, generate reports, logout.  

---

### **FLOW DIAGRAM (TEXT-BASED)**

HOMEPAGE  
   ↓  
LOGIN / REGISTER  
   ↓  
DASHBOARD  
   ├── USER: Create Requisition → Submit → STATUS TRACKING  
   │         ↳ Notifications (Approval / Rejection)  
   │  
   └── ADMIN: View Requests → Approve / Reject  
             ↳ Notifications sent to User  
   ↓  
REPORTS / LOGOUT  


<!-- Use Case Diagram -->
<p align="center" style="margin-top: 20px; margin-bottom: 20px;">
  <img src="https://github.com/user-attachments/assets/c58358de-d44a-48cf-a86d-9bafac8b7ad9" alt="Use Case Diagram" width="800" style="border: 1px solid #ccc; padding: 5px; background-color: #f9f9f9;" />
  <br />
  <strong>Figure 1: Use Case Diagram</strong>
</p>

<!-- Class Diagram -->
<p align="center" style="margin-top: 20px; margin-bottom: 20px;">
  <img src="https://github.com/user-attachments/assets/5f2bb41c-093e-4bea-915e-315fe272de7a" alt="Class Diagram" width="800" style="border: 1px solid #ccc; padding: 5px; background-color: #f9f9f9;" />
  <br />
  <strong>Figure 2: Class Diagram</strong>
</p>

<!-- State Diagram -->
<p align="center" style="margin-top: 20px; margin-bottom: 20px;">
  <img src="https://github.com/user-attachments/assets/eca7f879-1383-4971-a913-a01f1d8b341c" alt="State Diagram" width="800" style="border: 1px solid #ccc; padding: 5px; background-color: #f9f9f9;" />
  <br />
  <strong>Figure: State Diagram of JU Transport Requisition System</strong>
</p>



<!-- Database Schema -->
<p align="center" style="margin-top: 20px; margin-bottom: 20px;">
  <img src="https://github.com/user-attachments/assets/b38fc6ec-95ee-4d4b-b766-dcadabe9dd02" alt="Database Schema" width="800" style="border: 1px solid #ccc; padding: 5px; background-color: #f9f9f9;" />
  <br />
  <strong>Figure 3: Database Schema</strong>
</p>




    


  ## **4. USER INTERFACE**

The **JU TRANSPORT REQUISITION SYSTEM** user interface (UI) is designed to be **simple, clean, and user-friendly** while following university branding. Below are the main screens and their details:  

---

### **HOMEPAGE**  
- **VISUALS:** JU logo, project title, welcome message, login/register buttons.  
- **AUDIO:** Soft click sound when selecting options.  

---

### **LOGIN / REGISTER SCREEN**  
- **FIELDS:** User ID / Email, Password.  
- **BUTTONS:** Login, Register, Forgot Password.  
- **VISUALS:** Error messages highlighted in red for invalid input.  
- **AUDIO:** Warning beep for incorrect login.  

---

### **USER DASHBOARD**  
- **OPTIONS:** Create New Requisition, View My Requests, Notifications.  
- **VISUALS:** Clean layout with request list (colored status indicators: Green = Approved, Yellow = Pending, Red = Rejected).  
- **AUDIO:** Confirmation sound on successful requisition submission.  

---

### **ADMIN DASHBOARD**  
- **OPTIONS:** View Pending Requests, Approve/Reject, Generate Reports.  
- **VISUALS:** Tabular format of requisitions with action buttons.  
- **AUDIO:** Notification sound when new requests arrive.  

---

### **REQUISITION FORM SCREEN**  
- **FIELDS:** Name, Department, Date, Time, Pickup Point, Drop-off Point, Vehicle Type.  
- **VISUALS:** Form validation with highlighted errors.  
- **AUDIO:** Success sound on submission.  

---

### **STATUS TRACKING SCREEN**  
- **VISUALS:** Request history with status (Approved, Pending, Rejected) shown in colored tags.  
- **AUDIO:** Notification alert when status changes.  

---

### **NOTIFICATIONS SCREEN**  
- **VISUALS:** Popup or alert banner for new updates.  
- **AUDIO:** Short notification sound.  

---

### **REPORTS / CLOSING SCREEN**  
- **VISUALS:** Download or print requisition summary, logout option.  
- **AUDIO:** Logout sound or simple click.  

---
  ## **5. USAGE**

The **JU TRANSPORT REQUISITION SYSTEM** is designed to handle the complete transport requisition workflow for both users and administrators. Below are the key mechanics and flows:  

---

### **USER USAGE FLOW**  

1. **LOGIN**  
   - Users enter their ID/Email and Password.  
   - On successful login, redirected to the **User Dashboard**.  
   - Invalid credentials trigger an **error alert**.  

2. **CREATE NEW REQUISITION**  
   - Fill in the **Requisition Form**: Name, Department, Date, Time, Pickup/Drop-off Points, Vehicle Type.  
   - Submit the form → A **confirmation message** is displayed.  
   - Requisition is stored in the database and sent to the **Admin Dashboard** for approval.  

3. **STATUS TRACKING**  
   - Users can view all submitted requests.  
   - Each request shows a **status tag**:  
     - **Green:** Approved  
     - **Yellow:** Pending  
     - **Red:** Rejected  
   - Users receive **notifications** on approval/rejection.  

4. **LOGOUT**  
   - Ends the session and returns the user to the **Homepage**.  

---

### **ADMIN USAGE FLOW**  

1. **LOGIN**  
   - Admin logs in with secure credentials.  
   - Redirected to **Admin Dashboard** to view pending requests.  

2. **MANAGE REQUISITIONS**  
   - Admin reviews each request and can **Approve** or **Reject**.  
   - Decisions automatically trigger **notifications** to the respective user.  

3. **GENERATE REPORTS**  
   - Admin can download or print **requisition summaries** for record-keeping.  

4. **LOGOUT**  
   - Ends the admin session and returns to **Homepage**.  

---

### **EVENTS AND RULES**  
- Only logged-in users can submit requisitions.  
- Requests must include **valid date and route**.  
- Admin actions update request status and send notifications.  
- All interactions are logged for transparency and tracking.  

---
## **6. ASSETS**

The **JU TRANSPORT REQUISITION SYSTEM** requires a set of visual and audio assets to enhance usability and user experience.  

---

### **IMAGES / ICONS**  
1. **JU Logo** – For Homepage and Dashboard headers.  
2. **Homepage Banner / Background** – Optional, university-themed visual.  
3. **Buttons / Icons:**  
   - Login / Logout  
   - Register  
   - Submit  
   - Approve / Reject  
   - Notifications / Alerts  
   - Requisition Form fields  
4. **Status Indicators:**  
   - Green tag → Approved  
   - Yellow tag → Pending  
   - Red tag → Rejected  
5. **Dashboard Layouts / Tables** – Optional screenshots or UI wireframes.  

---

### **SOUNDS / AUDIO**  
1. **Click sound** – For buttons and interactions.  
2. **Notification alert** – For approval, rejection, or updates.  
3. **Error beep** – For invalid input or failed login.  
4. **Submission confirmation sound** – When a requisition is successfully submitted.  
5. **Logout sound** – Optional, when user/admin logs out.  

---


