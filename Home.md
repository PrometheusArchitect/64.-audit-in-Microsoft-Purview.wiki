**Microsoft Purview Auditing Solutions**
Microsoft Purview offers auditing tools to help organizations track user/admin activity for **security, compliance, and investigations**. These tools capture activity logs across Microsoft 365 services and Security Copilot (if enabled), storing them in a **unified audit log** accessible to authorized personnel.

### **Two Types of Auditing Solutions**

1. **Audit (Standard)**

   * **Enabled by default** for eligible subscriptions.
   * Retains audit records for **180 days**.
   * Access via:

     * Microsoft Purview portal (audit log search).
     * Office 365 Management Activity API.
     * Exchange PowerShell cmdlet.
   * Exportable to CSV for deeper analysis.

2. **Audit (Premium)**

   * Extends Standard features with:

     * **Custom retention policies** (up to 1–10 years).
     * **Default 1-year retention** for Entra ID, Exchange, OneDrive, SharePoint.
     * **Intelligent insights** (e.g., email access, searches, replies).
     * **Higher API bandwidth** for large-scale log access.

### **Licensing**

* Requires proper **organizational subscription and user licenses** for both Standard and Premium levels.

### **Security Copilot Integration**

* Logs **user/admin actions and AI responses**.
* Uses Purview for storage and processing.
* **Enabled by default** if Purview is already in use.
* If not, **manual provisioning** of auditing is required.

### **Data Location**

* All audit data is stored in the same **geographic region** as your Microsoft 365 data.

