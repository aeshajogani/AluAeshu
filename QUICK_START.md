# 🚀 QUICK START - Profile Photo Upload

## ✅ Both Servers Running?
- **Backend**: http://localhost:4000 ✅
- **Frontend**: http://localhost:5173 ✅

## 4 Simple Steps to Test

### Step 1️⃣ Open Browser
```
Go to http://localhost:5173
Login if needed
```

### Step 2️⃣ Go to Profile
```
Click your avatar in top-right
OR click "Profile" in menu
```

### Step 3️⃣ Upload Photo
```
Click on your profile photo (circular frame at top)
Select an image from your computer
Wait 2-3 seconds for upload to finish
```

### Step 4️⃣ See It Work
```
✅ Photo updates immediately on profile
✅ Navbar shows same photo  
✅ Feed shows new author photo
✅ All connected users see update in real-time
```

## 🔍 Check Console Logs

### If upload is slow:
Open browser DevTools (F12 → Console) and look for:
```
📸 [Profile] Selected file: ...
📤 [Profile] Uploading to alumni/upload-profile-photo...
✅ [Profile] New photo URL: https://res.cloudinary.com/...
```

### If upload fails:
Look for error messages in console and send them to me.

## ⚡ Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| "404 Not Found" | Restart backend: `npm start` in /backend |
| "No file uploaded" | Make sure to select a file (< 5MB) |
| Photo doesn't update | Hard refresh: `Ctrl+Shift+R` |
| Upload hangs | Check internet connection |

## 🎯 What Should Happen

1. Click photo → file picker opens
2. Select image → upload spinner shows
3. Wait 2-3 seconds → success toast appears
4. Page refreshes → new photo visible
5. Open navbar → same photo there too
6. Check feed → author photo updated

**That's it! Try it now!** 🎉

---

## 📝 Need Detailed Help?
See `TESTING_GUIDE.md` in this folder for comprehensive testing instructions.

## 📊 System Status
- Backend: ✅ Running on port 4000
- Frontend: ✅ Running on port 5173
- Database: ✅ MongoDB connected
- Cloudinary: ✅ Configured with credentials
- Upload Endpoint: ✅ /api/alumni/upload-profile-photo (200 OK)

**Everything is ready. Start testing!** 🚀
