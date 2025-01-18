**Summary of key entities** for the landscaping platform:

---

### **1. User-Related Entities**
1. **Customer**
   - Stores customer-specific details (e.g., name, contact info, address).
   - Tracks their subscription status and history.

2. **Landscaper**
   - Represents landscapers, including their business info, certifications, and service areas.
   - Tracks approval status and portfolio details.

---

### **2. Services & Pricing Entities**
1. **Service**
   - Defines landscaping services offered (e.g., lawn care, irrigation).
   - Includes general descriptions, base pricing, and categories.

2. **LandscaperService**
   - Links landscapers to the services they offer, including custom pricing and availability.

3. **ServiceCategory**
   - Groups similar services into categories (e.g., “Lawn Care” or “Hardscaping”).

---

### **3. Inquiry & Project Entities**
1. **Inquiry**
   - Captures customer-submitted requests for services or projects.
   - Tracks status (new, in-review, assigned, completed).

2. **Project** (Optional for large-scale tasks)
   - Represents detailed plans for larger landscaping jobs.
   - Tracks assigned landscapers, schedules, budgets, and progress.

---

### **4. Scheduling & Appointment Entities**
1. **Appointment**
   - Manages scheduled services or consultations.
   - Tracks landscaper, customer, time slots, and status.

2. **LandscaperAvailability**
   - Defines landscaper availability for bookings (specific time slots or recurring blocks).

---

### **5. Reviews & Ratings Entities** (Optional)
1. **Review**
   - Captures customer reviews and ratings for landscapers.
   - Includes moderation features (e.g., visibility, flagged comments).

---

### **6. Subscription & Payment Entities**
1. **SubscriptionPlan**
   - Defines subscription options (monthly, yearly) for customers and landscapers.

2. **UserSubscription**
   - Tracks active subscriptions for customers and landscapers.

3. **PaymentTransaction**
   - Logs payment details for subscriptions and services.

---

### **7. Supporting Entities**
1. **Media**
   - Manages uploaded portfolio images, project photos, or customer property images.

2. **AuditLog**
   - Tracks changes to critical data for compliance and troubleshooting.

3. **NotificationPreferences** (Optional)
   - Stores user preferences for receiving notifications (email, SMS, push).

---

### Key Entity Relationships
- **Customer** ↔ **Inquiry** ↔ **Project** ↔ **Appointment**  
- **Landscaper** ↔ **LandscaperService** ↔ **Service**  
- **Customer** ↔ **Review** ↔ **Landscaper**  
- **UserSubscription** ↔ **SubscriptionPlan** ↔ **PaymentTransaction**

---

This structure ensures you can efficiently manage core functionality like browsing, scheduling, and billing, while leaving room to add optional features (e.g., reviews, portfolio management) as your platform grows.