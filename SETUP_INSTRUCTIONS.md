# MediBot Setup Instructions

This document provides step-by-step instructions to get MediBot running on your computer.

## 📋 Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge)
- A Gemini API key from Google AI Studio
- 50 MB of free disk space

## 🔑 Step 1: Get Your Gemini API Key

### Getting API Key from Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com/app/apikey) in your browser
2. Sign in with your Google account (create one if needed)
3. Click "Create API Key" button
4. Select or create a Google Cloud Project
5. Click "Create API Key in new API key"
6. Your API key will appear - **Copy it to a safe place**
7. Keep this key private - never share it with anyone!

**Your API key looks something like:**
```
AIza_YOUR_LONG_API_KEY_HERE...
```

## 🔧 Step 2: Set Up MediBot

### Option 1: Using Python (Recommended for Windows/Mac/Linux)

**Windows:**
1. Download the MediBot folder to your Desktop or Documents
2. Right-click in the folder and select "Open PowerShell here" or "Open Command window here"
3. Type this command:
   ```
   python -m http.server 8000
   ```
   Or if that doesn't work:
   ```
   python3 -m http.server 8000
   ```
4. You should see: `Serving HTTP on 0.0.0.0 port 8000`

**Mac/Linux:**
1. Download the MediBot folder
2. Open Terminal
3. Navigate to the folder:
   ```bash
   cd path/to/medbot
   ```
4. Start the server:
   ```bash
   python3 -m http.server 8000
   ```

### Option 2: Using Node.js

**All Platforms:**
1. Install Node.js if you don't have it: [nodejs.org](https://nodejs.org)
2. Open Command Prompt/Terminal in the MediBot folder
3. Install http-server:
   ```
   npm install -g http-server
   ```
4. Start the server:
   ```
   http-server
   ```

### Option 3: Using VS Code Live Server (Easiest)

**Requirements:** VS Code installed

1. Open VS Code
2. Open the MediBot folder (File → Open Folder)
3. Install "Live Server" extension (search in Extensions tab)
4. Right-click on `index.html`
5. Select "Open with Live Server"
6. The application opens automatically in your browser

### Option 4: Using Other Web Servers

- **IIS** (Windows): Configure to serve the folder
- **Apache** (Linux/Mac): Set up virtual host
- **Nginx**: Configure server block
- **Docker**: Create a simple Docker container (optional)

## 🌐 Step 3: Open the Application

Once your server is running, open your browser and go to:

```
http://localhost:8000
```

If using a different port, replace `8000` with that port number.

You should see the MediBot interface with:
- Blue header with MediBot logo
- Chat area in the center
- Symptoms and tips on the left
- Message input at the bottom

## ⚙️ Step 4: Configure Your API Key

### First Time Setup

1. You'll see the MediBot welcome message
2. Try to send a message
3. You'll get a message asking to configure API key
4. Click the ⚙️ **Settings** button (top right)
5. In the Settings panel, you'll see "Gemini API Key" field
6. Paste your API key (from Step 1)
7. Click **Save API Key**
8. Close the Settings panel

### Verify It's Working

1. Click the quick symptom button "Headache"
2. Click Send
3. Wait for response
4. If you see a response from MediBot, everything works! ✅

## 🚀 Using MediBot

### Start a Consultation

1. Type a symptom in the chat box:
   ```
   I have a sore throat and slight fever
   ```
2. Click Send or press Enter
3. MediBot will provide analysis and guidance

### Use Quick Symptoms

1. Click any symptom button on the left:
   - Headache, Fever, Cough, Stomach Pain, Fatigue, Sore Throat
2. Modify the text if needed
3. Send your message

### Upload Medical Files

1. Click the "Drag files here or browse" area
2. Select files (PDF, JPG, PNG, or TXT)
3. Or drag files directly into the upload zone
4. Once uploaded, ask MediBot about them:
   ```
   Can you explain these test results?
   ```

### Settings Options

Click ⚙️ Settings to:
- Change or update your API key
- Enable/disable notification sounds
- Toggle dark mode

### Start Fresh

- Click the 🗑️ trash icon to clear chat history
- This starts a new consultation
- Your API key is preserved

## 🆘 Troubleshooting

### Server Won't Start

**Error: "Address already in use"**
- Port 8000 is already taken
- Try a different port: `python -m http.server 8001`
- Or kill the process using that port

**Error: "Command not found"**
- Python might not be installed
- Install Python from [python.org](https://python.org)
- Or use Node.js method instead

### White/Blank Screen

- Refresh the page (F5)
- Check browser console (F12) for errors
- Clear browser cache (Ctrl+Shift+Delete)
- Try a different browser

### "API key not configured" Error

- Make sure you entered the API key correctly
- Verify it's from gemini-2.5-flash API
- No extra spaces before/after
- Try copying again from AI Studio

### API calls not working

- Verify API key is valid
- Check internet connection
- Verify you're using the correct API key
- Check Google Cloud Console for API quotas
- Try creating a new API key

### File upload not working

- Files must be under 10MB
- Accepted types: PDF, JPG, PNG, TXT
- Try uploading one file at a time
- Check browser console for error messages (F12)

### Messages taking too long

- First response might be slow (API warmup)
- Check internet connection speed
- Verify API key has proper rate limits
- Try a simpler message

### Dark mode not working

- Refresh page
- Open Settings and toggle dark mode again
- Clear browser storage

## 💾 Saving Your Work

MediBot automatically saves:
- ✅ Your API key (in browser storage)
- ✅ Chat history (during session)
- ✅ Your settings (dark mode, sound, etc.)

The chat history is cleared when you:
- Click the trash icon
- Close the browser tab
- Clear browser cookies

## 🔐 Security Notes

1. **Keep API Key Safe**
   - Don't share your API key
   - Don't commit it to GitHub
   - Delete it if compromised

2. **Local Storage**
   - API key saved only in your browser
   - Not sent to any server except Google
   - Deleted if you clear browser data

3. **File Privacy**
   - Files analyzed by AI but not permanently stored
   - Don't upload sensitive personal information
   - Use responsibly for health-related documents

## ✅ Verification Checklist

Before using MediBot, verify:

- [ ] MediBot folder downloaded and ready
- [ ] Server started without errors
- [ ] Can access http://localhost:8000
- [ ] MediBot interface visible and colorful
- [ ] Settings button ⚙️ works
- [ ] API key configured
- [ ] Can send test message "Hi"
- [ ] Got response from MediBot

If all are checked, you're ready to use MediBot! 🎉

## 🎓 First Message Ideas

Try these to test MediBot:

1. **Symptom Check:**
   ```
   I've been feeling tired and have a mild headache
   ```

2. **Condition Info:**
   ```
   What should I know about the common cold?
   ```

3. **Health Advice:**
   ```
   How can I improve my sleep quality?
   ```

4. **Emergency Test (should show warning):**
   ```
   I'm having chest pain
   ```

## 📞 Getting Help

If you get stuck:

1. Check the **README.md** file for detailed info
2. Review **Troubleshooting** section above
3. Check browser console (F12 → Console tab)
4. Verify API key in Settings
5. Try a fresh browser tab

## 🎊 You're All Set!

Congratulations! MediBot is ready to help. Remember:

- ⚠️ MediBot is **not a substitute for real doctors**
- 🏥 Always consult healthcare professionals for serious issues
- 💊 For emergencies, call 112 or 108 or go to ER
- 📚 Use MediBot for general health information

Enjoy using MediBot! 💚

---

**Questions?** Check the README.md file for comprehensive documentation.
