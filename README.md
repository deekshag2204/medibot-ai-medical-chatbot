# MediBot - AI-Powered Medical Chatbot

Welcome to MediBot! A modern, friendly AI-powered medical assistant web application that helps users understand their symptoms and provides general health guidance.

![MediBot](https://img.shields.io/badge/Medical-Chatbot-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-green?style=flat-square)

## 🩺 Features

### Core Features
- **Friendly AI Assistant**: Empathetic, calm, and supportive medical conversations
- **Symptom Analysis**: Input symptoms to get possible conditions and guidance
- **Medical File Upload**: Upload and analyze medical reports, prescriptions, and documents
- **File Type Support**: PDF, JPG, PNG, and TXT file formats
- **Conversation History**: Context-aware conversations that remember previous symptoms
- **Emergency Detection**: Automatic warnings for emergency-level symptoms

### User Experience
- **Beautiful Medical UI**: Clean, hospital-inspired design with calming colors
- **Smooth Animations**: Floating MediBot avatar, typing indicators, and smooth transitions
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Dark Mode**: Optional dark mode for comfortable viewing
- **Quick Symptom Chips**: One-click selection of common symptoms
- **Health Tips**: Daily tips for better health

### Additional Features
- **Settings Panel**: Easy API key configuration
- **Sound Notifications**: Optional notification sounds
- **Emergency Alert System**: Highlights dangerous symptoms
- **Clear Disclaimers**: Always reminds users this is not a replacement for medical advice
- **Session Persistence**: Settings saved in browser storage

## 🚀 Quick Start

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A Gemini 2.5 Flash API key from Google

### Getting Your API Key

1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Click "Create API Key" 
3. Create a new API key in Google Cloud project (or select existing)
4. Copy the API key
5. **Keep it safe and never share it publicly!**

### Installation & Setup

1. **Clone or Download the Repository**
   ```bash
   # If you have git
   git clone <repository-url>
   cd medbot
   
   # Or simply download the files
   ```

2. **Start a Simple HTTP Server**
   
   Since this is a frontend application, you need to serve it through a web server (not as a file:// URL).

   **Option 1: Using Python** (if you have Python installed)
   ```bash
   # Python 3.x
   python -m http.server 8000
   
   # Python 2.x
   python -m SimpleHTTPServer 8000
   ```

   **Option 2: Using Node.js** (if you have Node installed)
   ```bash
   # Install http-server globally
   npm install -g http-server
   
   # Start server
   http-server
   ```

   **Option 3: Using Live Server** (VS Code Extension)
   - Install the "Live Server" extension in VS Code
   - Right-click on `index.html` and select "Open with Live Server"

3. **Open in Browser**
   - Navigate to `http://localhost:8000` (or the URL shown in your terminal)

4. **Configure API Key**
   - Click the ⚙️ Settings button (top right)
   - Paste your Gemini API key
   - Click "Save API Key"
   - The settings are automatically saved in your browser

5. **Start Chatting**
   - The bot will greet you with a warm welcome
   - Type your symptoms or health concerns
   - Or click quick symptom chips for common symptoms

## 📁 Project Structure

```
medbot/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # All styling and animations
├── js/
│   ├── config.js          # Configuration and constants
│   ├── api.js             # Gemini API integration
│   ├── chatbot.js         # Main chatbot logic
│   ├── filehandler.js     # File upload handling
│   └── ui.js              # Settings and UI management
├── assets/
│   └── icons/             # Icon assets folder
└── README.md              # This file
```

## 🔐 Security & Privacy

- **Local Storage**: Your API key is stored only in your browser's local storage
- **No Server**: This application runs entirely on your device
- **API Calls**: Only sent directly to Google's Gemini API
- **No Data Collection**: We don't collect or store conversation data
- **File Processing**: Documents are processed by the AI but not permanently stored

**⚠️ Important**: 
- Never share your API key with anyone
- Don't commit `config.js` with a real API key to public repositories
- Keep your API key confidential

## 💡 How to Use

### Basic Conversation
1. Type your symptoms in the chat input
2. Describe how long you've had them
3. Share any additional details
4. MediBot will provide analysis and guidance

### Upload Medical Documents
1. Click the upload area or drag & drop files
2. Select PDF, images, or text files
3. Files are analyzed by MediBot
4. Get explanations in simple language

### Using Quick Symptoms
1. Click any symptom chip on the left sidebar:
   - Headache
   - Fever  
   - Cough
   - Stomach Pain
   - Fatigue
   - Sore Throat
2. Input is automatically added to the message box
3. Click Send or Continue typing

### Managing Settings
1. Click the Settings ⚙️ button
2. Update or change API key
3. Toggle sound notifications
4. Enable dark mode
5. Settings auto-save

### Health Tips
- Check the Health Tips section on the left sidebar
- Learn quick wellness tips
- These update regularly

### Emergency Information
- Red emergency alert box lists critical warning signs
- Appears if you mention emergency symptoms
- Always seek immediate medical attention for these symptoms

## ⚠️ Medical Disclaimer

**IMPORTANT**: MediBot is an AI assistant designed for general health information only. It is **NOT a replacement for professional medical advice, diagnosis, or treatment**.

Always consult with qualified healthcare providers for:
- Proper diagnosis
- Treatment plans  
- Prescription medications
- Emergency situations
- Severe symptoms

If you experience life-threatening symptoms:
- Call emergency services (112 or 108 in India)
- Go to the nearest emergency room
- Do not rely on this application

## 🛠️ Customization

### Change Colors
Edit the CSS variables in `css/styles.css`:
```css
:root {
    --primary-blue: #0066cc;      /* Main color */
    --mint-green: #00d4aa;        /* Accent color */
    --soft-white: #f8f9fa;        /* Background */
}
```

### Modify Medical Context
Edit the `MEDICAL_CONTEXT` in `js/config.js` to customize how MediBot responds.

### Add More Symptom Chips
Add buttons to the symptom-chips div in `index.html`:
```html
<button class="symptom-chip" data-symptom="Your Symptom">
    <i class="fas fa-icon"></i> Your Symptom
</button>
```

### Change Health Tips
Update the health-tips section in `index.html` with your own tips.

## 🔧 Troubleshooting

### "API key not configured" error
- Open Settings (⚙️ button)
- Paste your Gemini API key
- Click Save API Key
- Reload the page if needed

### API calls failing
- Check your API key is correct
- Verify internet connection
- Check Google Cloud Console for API quotas
- Ensure Generative AI API is enabled in Google Cloud

### Messages not sending
- Check if you've entered an API key
- Verify the API key has proper permissions
- Try clearing browser cache
- Restart your browser

### Files not uploading
- Check file size is under 10MB
- Verify file type (PDF, JPG, PNG, TXT)
- Try uploading one file at a time
- Check browser console for errors

### Dark mode not working
- Check if toggle is enabled in Settings
- Try clearing browser cache
- Verify JavaScript is enabled

## 📱 Browser Compatibility

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Design Inspiration

MediBot's interface is inspired by:
- Modern hospital digital assistants
- Calming medical design principles
- Healthcare app UX best practices
- Glassmorphism and soft UI trends

Colors used:
- **Primary Blue** (#0066cc) - Trust and professionalism
- **Mint Green** (#00d4aa) - Health and wellness
- **Soft White** (#f8f9fa) - Cleanliness and simplicity
- **Light Gray** (#f0f0f0) - Subtle backgrounds

## 🚀 Performance

- **Fast Loading**: Minimal dependencies, fast initialization
- **Optimized**: Smooth animations at 60 FPS
- **Responsive**: Instant message display
- **Lightweight**: Small file size, quick startup

## 🔄 Updates & Maintenance

The application uses the latest:
- Gemini 2.5 Flash API
- Modern CSS (Grid, Flexbox, Variables)
- ES6+ JavaScript
- Font Awesome 6.4.0 icons

## 📞 Support & Contact

For issues or questions:
1. Check the Troubleshooting section
2. Review browser console (F12) for errors
3. Verify your API key configuration
4. Check internet connection and firewall

## 📄 License

This project is open source and available for educational and personal use.

## 🙏 Acknowledgments

- Powered by Google Gemini 2.5 Flash API
- Icons from Font Awesome
- Medical design principles from healthcare UX

## 🎯 Future Enhancements

Potential features for future versions:
- Symptom history and patterns
- Integration with actual medical databases
- Multiple language support
- User accounts and data sync
- Chat export functionality
- Voice input/output
- Integration with medical professionals
- Advanced file analysis with document OCR

---

**Thank you for using MediBot!** 🏥

Remember: When in doubt, consult a real healthcare professional. Stay healthy! 💚
