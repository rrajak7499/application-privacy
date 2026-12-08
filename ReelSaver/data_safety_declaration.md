# Google Play Data Safety Form Questionnaire Answers - ReelSaver

This guide provides the exact answers required when completing the **Data Safety Form** in the Google Play Console for **ReelSaver**.

---

## Section 1: Data Collection & Sharing

1. **Does your app collect or share any of the required user data types?**
   * **Answer:** `Yes` *(Post URLs entered by users)*

2. **Is all of the user data collected by your app encrypted in transit?**
   * **Answer:** `Yes` *(All API communications use secure HTTPS)*

3. **Do you provide a way for users to request that their data be deleted?**
   * **Answer:** `Yes` *(Users can delete downloaded files and history directly inside the app)*

---

## Section 2: Data Types & Usage Declaration

### **Data Type: Web Browsing / App Functionality (URLs)**

* **Which data type is collected?**
  * Select: `Other user-generated content` or `Web browsing history` $\rightarrow$ `URLs`
* **Is this data collected, shared, or both?**
  * Select: `Collected` *(Not shared with third parties for marketing/advertising)*
* **Is this data processed ephemerally?**
  * Select: `Yes` *(URLs are processed solely during active request handling and are not linked to user accounts or tracking profiles)*
* **Is this data required for your app, or can users choose whether it's collected?**
  * Select: `Data collection is required` *(Required to resolve media download links requested by the user)*
* **Why is this user data collected?**
  * Select: `App Functionality`

---

## Section 3: Summary for Play Console Preview

* **Data Collected:** Web URLs (Processed ephemerally for App Functionality)
* **Data Shared:** None
* **Security Practices:** Data is encrypted in transit over HTTPS; Users can request data/file deletion directly in the app.
