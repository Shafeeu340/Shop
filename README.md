# Nano Flavor Shop PWA

**Live site:** https://nanoflavor.github.io/nano/

You can start with a **completely blank Google Sheet**.  
From the admin panel you can **Add, Edit, and Delete** products. Everything is saved to the sheet.

## Setup

### 1. Create a blank Google Sheet
- Go to [sheets.google.com](https://sheets.google.com)
- Create a new blank spreadsheet
- (Optional) Rename the first sheet to `Products`
- Leave it empty — the script will add the headers automatically

### 2. Add the Apps Script
1. In the sheet: **Extensions → Apps Script**
2. Delete everything and paste this code:

```javascript
const ADMIN_PASSWORD = 'YOUR_PASSWORD_HERE'; // Change this

function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    if (data.password !== ADMIN_PASSWORD) {
      return json({ status: 'error', message: 'Invalid password' });
    }

    const ss = SpreadsheetApp.getActiveSpreadsheet();
    let sheet = ss.getActiveSheet();

    // Ensure headers exist
    if (sheet.getLastRow() === 0) {
      sheet.appendRow(['name', 'price', 'description', 'image']);
    }

    if (data.action === 'auth') {
      return json({ status: 'success' });
    }

    if (data.action === 'list') {
      const values = sheet.getDataRange().getValues();
      const products = [];
      for (let i = 1; i < values.length; i++) {
        products.push({
          row: i + 1,
          name: values[i][0],
          price: values[i][1],
          description: values[i][2],
          image: values[i][3]
        });
      }
      return json({ status: 'success', products });
    }

    if (data.action === 'add') {
      sheet.appendRow([data.name || '', data.price || '', data.description || '', data.image || '']);
      return json({ status: 'success' });
    }

    if (data.action === 'update') {
      const row = parseInt(data.row);
      if (row > 1) {
        sheet.getRange(row, 1, 1, 4).setValues([[data.name, data.price, data.description, data.image]]);
        return json({ status: 'success' });
      }
      return json({ status: 'error', message: 'Invalid row' });
    }

    if (data.action === 'delete') {
      const row = parseInt(data.row);
      if (row > 1) {
        sheet.deleteRow(row);
        return json({ status: 'success' });
      }
      return json({ status: 'error', message: 'Invalid row' });
    }

    return json({ status: 'error', message: 'Unknown action' });

  } catch (err) {
    return json({ status: 'error', message: err.toString() });
  }
}

function json(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(ContentService.MimeType.JSON);
}
```

3. Change the password.
4. Deploy → New deployment → Web app  
   - Execute as: **Me**  
   - Who has access: **Anyone**
5. Copy the Web App URL.

### 3. Connect the Admin Panel
Open `admin.html` and paste the URL:

```js
const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/XXXX/exec';
```

### 4. Publish the Sheet for the Shop (customer view)
- File → Share → Publish to web → CSV
- Copy the CSV link
- Paste it into `index.html` (`SHEET_CSV_URL`)

### 5. Deploy to GitHub Pages
Upload all files and enable Pages as before.

## What you can do now
- Start with a blank sheet
- Login to admin
- Add products → saved to sheet
- Edit products → updated in sheet
- Delete products → removed from sheet
- Shop page automatically shows the latest products

All admin actions are password-protected on the server side.
