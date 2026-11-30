# Dangote IPO (Whitelabel vs CSCS) Reconciliation Software

This dedicated tool enables instant matching and audit filtering between:
1. **Whitelabel Subscription File**: People who applied/subscribed for the Dangote IPO.
2. **CSCS Allotment File**: People who have been officially allotted shares.

---

## 🚀 How to Run the Software

### Option 1 (Double-Click Launcher):
- Double-click the file named **`Launch_IPO_Reconciliation.bat`** in this folder.
- It will automatically launch the software in your web browser.

### Option 2 (Direct Browser Open):
- Double-click or right-click **`index.html`** and choose **Open with (Chrome, Edge, Firefox, Brave, etc.)**.

---

## 📂 How to Use It

1. **Upload File 1 (Whitelabel Subscription)**:
   - Click the left dropzone and select your Whitelabel Excel (`.xlsx`, `.xls`) or CSV file.
   - The app will auto-detect matching columns (`CHN`, `CSCS Account`, `Investor Name`, `Units`). You can adjust the dropdowns if needed.

2. **Upload File 2 (CSCS Allotment File)**:
   - Click the right dropzone and select the CSCS allotment Excel (`.xlsx`, `.xls`) or CSV file.
   - The app will auto-detect the matching ID/Account column.

3. **Reconcile**:
   - Click **"⚡ Run Reconciliation & Filter"**.

4. **View Filtered Results**:
   - **✅ Subscribed & Allotted**: People who applied AND received shares.
   - **❌ Subscribed BUT NOT Allotted**: People who applied via Whitelabel but are missing in the CSCS allotment list.
   - **⚠️ Allotted BUT NOT in Whitelabel**: People present in the CSCS allotment file who did not apply via this Whitelabel portal.

5. **Export to Excel**:
   - **Download Current Filter (Excel)**: Downloads the specific tab you are currently viewing.
   - **Download Master 3-in-1 Report**: Generates a single Excel workbook with 4 tabs (`AUDIT_SUMMARY`, `ALLOTTED_MATCHED`, `NOT_ALLOTTED`, `NOT_IN_WHITELABEL`).

---

## 🔒 Security & Privacy Notice
All file processing is performed **100% locally in your computer's browser memory**. No sensitive financial records, investor names, or CHN details are ever sent over the internet or external servers.
