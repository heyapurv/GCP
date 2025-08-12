## **GCP Resource Hierarchy**

Google Cloud uses a **hierarchical structure** to organize resources.
This hierarchy is important for **managing access control (IAM), policies, and billing**.

**Structure:**

```
Organization → Folders → Projects → Resources (VMs, Storage Buckets, Databases, etc.)
```

### **1. GCP Organizations**

* **Definition:**
  The **root node** of the GCP resource hierarchy.
  Represents a company, institution, or entity.
* **Created automatically** when:

  * You sign up with a **Google Workspace (formerly G Suite)** or **Cloud Identity** domain.
  * Your domain admin enables Google Cloud.
* **Benefits:**

  * Centralized control of **IAM policies** across all resources.
  * Allows creation of **folders** and **projects** under it.
  * Enables **Organization Policy Service** to enforce compliance rules.
* **Common Interview Qs:**

  * *Q:* Can a user create resources without an organization?
    *A:* Yes, using a standalone project linked to their personal account (no organization policies apply).

---

### **2. GCP Folders**

* **Definition:**
  Optional grouping mechanism between **Organization** and **Projects**.
* **Purpose:**

  * Group projects by **department**, **team**, **region**, or **environment** (e.g., dev, test, prod).
  * Apply **IAM policies** and **organization policies** to multiple projects at once.
* **Example:**

  ```
  Organization: mycompany.com
      ├── Folder: Marketing
      │       ├── Project: Marketing-Website
      │       └── Project: Campaign-Analytics
      └── Folder: Engineering
              ├── Project: App-Backend
              └── Project: Mobile-App
  ```
* **Key Notes:**

  * Folders **can contain folders** (nested structure allowed).
  * IAM permissions cascade down — permissions at folder level apply to all projects inside.

---

### **3. GCP Projects**

* **Definition:**
  The **base-level container** for all GCP resources (VMs, storage, APIs, etc.).
* **Key Properties:**

  * **Project ID** – globally unique, immutable once set.
  * **Project Name** – user-friendly display name (can be changed).
  * **Project Number** – unique numeric identifier.
* **Purpose:**

  * Organize and isolate resources.
  * Enable APIs and services for that project.
  * Set up IAM permissions per project.
* **Important:**
  Every GCP resource **must** belong to exactly **one** project.

---

### **4. GCP Billing Accounts**

* **Definition:**
  The payment entity in Google Cloud.
* **Types:**

  1. **Self-serve (online):**

     * Linked to a credit card or bank account.
  2. **Invoiced (offline):**

     * Large organizations with invoicing terms.
* **Linking:**

  * One billing account can be linked to **multiple projects**.
  * A project can be linked to **only one billing account** at a time.
* **Roles for Billing:**

  * **Billing Account Administrator** – manage payment instruments, account settings.
  * **Billing Account User** – link projects to billing accounts.
  * **Billing Account Viewer** – view transactions, no modifications.

---

### **5. GCP Billing Alerts (Budgets & Alerts)**

* **Purpose:**
  Prevent **unexpected cloud costs** by tracking spending and setting alerts.
* **Steps to Create:**

  1. Go to **Billing** in Cloud Console.
  2. Select your billing account.
  3. Go to **Budgets & Alerts**.
  4. Create a budget for:

     * **Specific project**
     * **Specific service** (e.g., Compute Engine, BigQuery)
     * **Entire billing account**
  5. Set **thresholds** (e.g., 50%, 75%, 90%, 100% of budget).
  6. Choose **notification recipients** (via email, Pub/Sub for automation).
* **Important Notes:**

  * Alerts **do not stop resources automatically** — they only notify.
  * To stop resources when a limit is hit, integrate alerts with **Cloud Functions** or **Automation scripts** via Pub/Sub.

---

## **GCP Resource Hierarchy Diagram**

```
Organization (root node)
│
├── Folder (optional, can be nested)
│       ├── Project
│       │       ├── Compute Engine VM
│       │       ├── Cloud Storage Bucket
│       │       └── BigQuery Dataset
│       └── Project
└── Folder
        └── Project
```

---

## **Best Practices (Certification + Placement)**

1. **Use Organizations**

   * Always link projects to an organization for **centralized policy control**.
2. **Use Folders for logical grouping**

   * E.g., "Dept → Environment → Project".
3. **Separate Projects for environments**

   * Dev, Test, and Prod should be different projects for better isolation.
4. **Centralized Billing Account**

   * Link all projects to one billing account for easy cost tracking.
5. **Set Billing Alerts Early**

   * Create budgets before deploying major workloads.
6. **Use IAM at higher levels (Org/Folder)** for consistency and less redundancy.

---

## **Sample Interview Questions**

1. **Q:** Can we have a project without a billing account?
   **A:** Yes, but you can only use **free-tier resources** until you attach a billing account.
2. **Q:** How do IAM policies apply in GCP hierarchy?
   **A:** Policies are **inherited downward** from Org → Folder → Project → Resource.
3. **Q:** What’s the difference between project ID, name, and number?
   **A:** ID – unique and immutable; Name – changeable label; Number – numeric unique ID.
4. **Q:** How do you prevent cost overruns in GCP?
   **A:** Use **Budgets & Alerts**, and integrate with automation to shut down resources if needed.


