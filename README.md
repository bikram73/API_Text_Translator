# Text Translator for Brahmi Script using API keys

A web-based multilingual text translator with special support for Brahmi script conversion. This application provides real-time translation between 60+ languages using Google Translate API, with additional features for text-to-speech and image editing.

## Features

### Core Translation
- **Multi-language Support**: Translate between 60+ languages including major world languages
- **Brahmi Script**: Special support for ancient Brahmi script (𑀩𑁆𑀭𑀸𑀳𑁆𑀫𑀻) conversion
- **Real-time Translation**: Instant translation as you type
- **Language Swapping**: Quick swap between source and target languages
- **Character Limit**: 5000 character input limit with live counter

### Additional Features
- **Text-to-Speech**: Listen to translations in multiple languages
- **Copy/Paste**: Easy clipboard integration
- **Image Editor**: Built-in image annotation with translated text overlay
- **Responsive Design**: Works on desktop and mobile devices

### Supported Languages
English, Hindi, Spanish, French, German, Chinese, Japanese, Arabic, Russian, Portuguese, Italian, Korean, and 50+ more languages including regional scripts.

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection for translation services
- Optional: Microphone for speech features

### Installation
1. Clone or download the project files
2. Open `index.html` in a web browser
3. Start translating!

### Local Development
```bash
# Using Python's built-in server
python -m http.server 8000

# Using Node.js live-server
npx live-server

# Using PHP's built-in server
php -S localhost:8000
```

## Usage

### Basic Translation
1. Select source language from the left dropdown
2. Type or paste text in the input area
3. Select target language from the right dropdown
4. View translation in the output area

### Brahmi Script
- Select "Bhrami Lipi" as source or target language
- The app automatically converts between Devanagari and Brahmi scripts
- Supports bidirectional conversion

### Text-to-Speech
1. Click the speaker icon next to input or output text
2. Browser will read the text aloud in the selected language
3. Click again to stop playback

### Image Editor
1. Click to open the image editor
2. Select a photo to annotate
3. Add translated text overlays
4. Download the annotated image

## File Structure
```
├── index.html              # Main application file
├── script/
│   ├── script.js           # Core translation logic
│   ├── languages.js        # Language definitions
│   └── pintura.js          # Image editor functionality
├── styles/
│   ├── style.css           # Main stylesheet
│   ├── crousal.css         # Carousel components
│   └── pintura.css         # Image editor styles
├── requirements.txt        # Project dependencies
└── README.md              # This file
```

## Technical Details

### APIs Used
- **Google Translate API**: Free tier via `translate.googleapis.com`
- **Web Speech API**: Browser-native text-to-speech
- **Clipboard API**: Copy/paste functionality

### Browser Compatibility
- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+

### Character Encoding
- Full Unicode support
- Special handling for Brahmi script (U+11000–U+1107F)
- Devanagari script support (U+0900–U+097F)

## Limitations
- Requires internet connection for translation
- Google Translate API rate limits may apply
- Some languages may have limited speech synthesis support
- Brahmi script conversion is specialized for Hindi-Brahmi pairs

## Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly across browsers
5. Submit a pull request

## License
This project is open source. Please respect Google Translate API terms of service.

## Support
For issues or questions:
1. Check browser console for errors
2. Verify internet connection
3. Ensure microphone permissions for speech features
4. Try refreshing the page

## Acknowledgments
- Google Translate API for translation services
- Ionicons for UI icons
- Pintura.js for image editing capabilities
- Unicode Consortium for Brahmi script standards
