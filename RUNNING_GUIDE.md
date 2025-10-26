# Nokia Asset Tracker - Complete Running Guide

## 🚀 Complete Setup and Running Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (running on default port 27017)
- Git

### Step 1: Install Dependencies

#### Backend Setup
```powershell
# Navigate to backend directory
cd nokia-asset-tracker\backend

# Install dependencies
npm install

# Install missing dependencies (if needed)
npm install csv-parser multer
```

#### Frontend Setup
```powershell
# Navigate to frontend directory
cd nokia-asset-tracker\client

# Install dependencies
npm install

# Install additional dependencies
npm install lucide-react xlsx
```

### Step 2: Configure Database

Ensure MongoDB is running:

```powershell
# Check if MongoDB is running (if installed locally)
mongod
```

Or use MongoDB Atlas (cloud) - update the connection string in `backend/config/db.js`

### Step 3: Start the Application

#### Terminal 1 - Start Backend Server
```powershell
cd nokia-asset-tracker\backend

# Start the backend server
npm start

# Expected output:
# Server running on port 5000
# MongoDB connected
```

#### Terminal 2 - Start Frontend Server
```powershell
cd nokia-asset-tracker\client

# Start the React development server
npm start

# Expected output:
# Compiled successfully!
# You can now view nokia-asset-tracker in the browser.
# Local: http://localhost:3000
```

### Step 4: Access the Application

1. Open your browser and navigate to: **http://localhost:3000**
2. Login with admin credentials
3. Default login (if not configured):
   - Email: admin@nokia.com
   - Password: (check backend seeds for default password)

## 📋 New Features Added (Summary)

### 1. **Move to Inventory Button on ALL Assets**
- ✅ Every asset in the admin dashboard now has a "Move to Inventory" button
- ✅ This button is available regardless of asset status (Available, Assigned, or Pending)
- ✅ Button location: Actions column in the Asset Management table

### 2. **Enhanced Inventory Section**
- ✅ Complete inventory of all moved assets
- ✅ Shows: Serial, Manufacturer, Model, Cost Center ID, Status, Date Stored, Reason
- ✅ Search functionality to filter inventory by:
  - Serial Number
  - Cost Center ID
  - Reason
  - Manufacturer
  - Model

### 3. **Delete Option in Inventory**
- ✅ Each asset in inventory has a "Delete" button
- ✅ Permanent deletion with confirmation popup
- ✅ Shows asset details before deletion
- ✅ Warning message: "This action cannot be undone!"

### 4. **Search Functionality**
- ✅ Real-time search in the inventory section
- ✅ Filters as you type
- ✅ Search across multiple fields simultaneously

## 🎯 How to Use

### Moving Assets to Inventory

1. Navigate to **Admin Dashboard**
2. In the **Asset Management** table, find the asset you want to move
3. Click the **"Move to Inventory"** button (orange button)
4. Enter the reason for moving (max 25 words)
5. Confirm the action
6. Asset will be moved to the inventory section

### Viewing Inventory

1. Scroll down to **"Archived / Stored Inventory"** section
2. Click to expand the section
3. View all assets in inventory

### Searching in Inventory

1. In the inventory section, find the search box
2. Type any keyword (Serial, CC ID, Manufacturer, Model, or Reason)
3. Results filter in real-time

### Deleting from Inventory

1. In the inventory section, find the asset
2. Click the **"Delete"** button (red button in Actions column)
3. Review the confirmation popup with asset details
4. Click **"Delete Permanently"** to confirm
5. Asset will be permanently removed from inventory

## 🔧 Troubleshooting

### Backend won't start
```powershell
# Check if port 5000 is in use
netstat -ano | findstr :5000

# Kill the process if needed
taskkill /PID <PID> /F

# Try again
npm start
```

### Frontend won't start
```powershell
# Check if port 3000 is in use
netstat -ano | findstr :3000

# Kill the process if needed
taskkill /PID <PID> /F

# Try again
npm start
```

### MongoDB connection error
```javascript
// Update connection string in backend/config/db.js
mongoose.connect('mongodb://localhost:27017/nokia-asset-tracker', {
  useNewUrlParser: true,
  useUnifiedTopology: true
});
```

### Dependencies error
```powershell
# Clean install
cd nokia-asset-tracker\backend
rm -rf node_modules package-lock.json
npm install

cd ..\client
rm -rf node_modules package-lock.json
npm install
```

## 📦 Dependencies

### Backend Dependencies
- express
- mongoose
- dotenv
- cors
- jsonwebtoken
- csv-parser
- multer
- bcryptjs

### Frontend Dependencies
- react
- react-dom
- react-router-dom
- axios
- lucide-react
- xlsx
- tailwindcss

## 🌐 API Endpoints

### Assets
- `GET /api/assets` - Get all assets
- `POST /api/assets` - Create new asset
- `PUT /api/assets/:serial/assign` - Assign asset
- `PUT /api/assets/:serial/reissue` - Reissue asset
- `DELETE /api/assets/:serial` - Move to inventory
- `GET /api/assets/history` - Get inventory
- `DELETE /api/assets/inventory/:serial` - Permanently delete from inventory

### Authentication
- `POST /api/auth/login` - Login
- `POST /api/auth/register` - Register

### Users
- `GET /api/users` - Get all users
- `POST /api/users` - Create user

## 🎨 Features Overview

### Admin Dashboard Features
1. ✅ **Asset Management**
   - View all assets
   - Add new assets
   - Assign assets to employees
   - Move assets to inventory

2. ✅ **Inventory Management**
   - View all assets in inventory
   - Search and filter inventory
   - Permanently delete from inventory

3. ✅ **Request Management**
   - Approve/reject asset requests
   - Manage transfer requests

4. ✅ **Manager Management**
   - Add team managers
   - Assign cost centers to managers (2-5 per manager)

### Manager Dashboard Features
1. ✅ **Cost Center Management**
   - Filter by cost center
   - View assets in managed cost centers only

2. ✅ **Asset Operations**
   - Add assets to managed cost centers
   - Upload bulk assets via Excel/CSV
   - Generate reports

## 🚨 Important Notes

1. **Database**: Ensure MongoDB is running before starting the backend
2. **Ports**: Backend runs on 5000, Frontend on 3000
3. **Authentication**: Login required to access dashboards
4. **Permissions**: Admin has full access, Manager has limited access to assigned cost centers
5. **Deletion**: Deletion from inventory is permanent and cannot be undone
6. **Validation**: Managers must have 2-5 cost centers assigned

## 📞 Support

For issues or questions:
1. Check the console logs for errors
2. Verify database connection
3. Ensure all dependencies are installed
4. Check that ports 3000 and 5000 are available

## ✅ Testing Checklist

- [ ] Backend starts without errors
- [ ] Frontend starts without errors
- [ ] Can login as admin
- [ ] Can view all assets
- [ ] Can move assets to inventory
- [ ] Can search in inventory
- [ ] Can delete from inventory
- [ ] Can add new assets
- [ ] Can assign assets to employees
- [ ] Cost center filtering works
- [ ] Date formatting is correct
- [ ] Email fields display properly

---

**Happy Tracking! 🎉**

