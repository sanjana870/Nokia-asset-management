# Quick Start Commands - Nokia Asset Tracker

## 🎯 One-Command Setup (Run These in Order)

### 1️⃣ Install Backend Dependencies
```powershell
cd nokia-asset-tracker\backend; npm install; cd ..\..
```

### 2️⃣ Install Frontend Dependencies  
```powershell
cd nokia-asset-tracker\client; npm install; cd ..\..
```

### 3️⃣ Start Backend Server (Terminal 1)
```powershell
cd nokia-asset-tracker\backend; npm start
```
**Expected Output:** `Server running on port 5000` ✅

### 4️⃣ Start Frontend Server (Terminal 2 - NEW POWERShell WINDOW)
```powershell
cd nokia-asset-tracker\client; npm start
```
**Expected Output:** Opens browser at `http://localhost:3000` ✅

---

## 📝 Complete Workflow Commands (Copy-Paste Ready)

### Windows PowerShell - Full Setup

**Step 1: Backend**
```powershell
cd nokia-asset-tracker\backend
npm install
npm start
```

**Step 2: Frontend (Open NEW PowerShell Window)**
```powershell
cd nokia-asset-tracker\client  
npm install
npm start
```

---

## 🆕 New Features Added

### ✅ What's Changed:

1. **"Move to Inventory" Button** - Now appears on ALL assets in Admin Dashboard
   - Location: Actions column next to Assign button
   - Color: Orange button
   - Works on Available, Assigned, and Pending Transfer assets

2. **Inventory Section Enhanced**
   - Displays: Serial, Manufacturer, Model, CC ID, Status, Date, Reason
   - **NEW: Search bar** to filter inventory
   - **NEW: Delete button** on each asset

3. **Search Functionality**
   - Real-time filtering
   - Search by: Serial, CC ID, Manufacturer, Model, or Reason

4. **Delete from Inventory**
   - Red "Delete" button on each asset
   - Confirmation popup with asset details
   - Permanent deletion (cannot be undone)

---

## 🎮 How to Use New Features

### Moving Assets to Inventory:
1. Login to Admin Dashboard
2. Find asset in "Asset Management" table
3. Click orange **"Move to Inventory"** button
4. Enter reason (max 25 words)
5. Confirm

### Viewing Inventory:
1. Scroll to **"Archived / Stored Inventory"** section
2. Click to expand
3. See all moved assets

### Searching Inventory:
1. In inventory section, find search box
2. Type keyword (any field)
3. Results filter instantly

### Deleting from Inventory:
1. Find asset in inventory
2. Click red **"Delete"** button
3. Review popup details
4. Click **"Delete Permanently"**
5. Asset permanently removed

---

## 🔍 Troubleshooting

### Error: "Cannot find module"
```powershell
# Reinstall dependencies
cd nokia-asset-tracker\backend
npm install
cd ..\client
npm install
```

### Error: "Port 5000 in use"
```powershell
# Find process using port 5000
netstat -ano | findstr :5000

# Kill process (replace <PID> with actual process ID)
taskkill /PID <PID> /F

# Restart
npm start
```

### Error: "Port 3000 in use"
```powershell
netstat -ano | findstr :3000
taskkill /PID <PID> /F
npm start
```

### MongoDB Not Running
```powershell
# Start MongoDB (if installed locally)
mongod

# OR use MongoDB Atlas (cloud) - update connection in:
# backend/config/db.js
```

---

## 📊 Application URLs

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **MongoDB**: mongodb://localhost:27017 (local) or Atlas URI

---

## ✅ Verification Checklist

After starting both servers:

- [ ] Backend shows "Server running on port 5000"
- [ ] Frontend opens in browser at http://localhost:3000
- [ ] Can login as admin
- [ ] Can see "Move to Inventory" button on all assets
- [ ] Can move assets to inventory
- [ ] Can see assets in "Archived / Stored Inventory" section
- [ ] Can search in inventory
- [ ] Can delete assets from inventory with confirmation

---

## 🎉 You're All Set!

Once both servers are running:
1. Open browser: http://localhost:3000
2. Login as admin
3. Start managing assets!

**Enjoy! 🚀**

