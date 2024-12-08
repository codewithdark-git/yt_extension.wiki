# YouTube Video Analysis Chrome Extension

## Project Title
YouTube Video Analysis Chrome Extension

## Project Overview
A Chrome extension that analyzes YouTube videos, providing sentiment analysis, blog post generation, Q&A capabilities, and visual representations through word clouds.

## Features
- **Sentiment Analysis**: Extracts sentiment from video transcripts and provides insights.
- **Blog Post Generation**: Generates customizable blog posts based on video content.
- **Q&A System**: Allows users to ask questions about video content and retrieves answers.
- **Word Cloud Visualization**: Creates a visual representation of frequently used words in the transcript.

## Technical Architecture
- **Frontend**: Chrome Extension (Manifest V3)
- **Backend**: FastAPI with Python
- **Communication**: REST API calls to localhost:8000
- **Libraries Used**: 
  - FastAPI
  - Langchain
  - Sentence Transformers
  - Pytube
  - YouTube Transcript API
  - Wordcloud
  - Matplotlib

## Installation
To set up the YouTube Video Analysis Chrome Extension, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/codewithdark-git/yt_extension.git
   ```

2. Navigate to the project directory:
   ```bash
   cd yt_extension
   ```

3. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

4. Start the FastAPI server:
   ```bash
   uvicorn api:app --host 0.0.0.0 --port 8000 --reload
   ```
   OR
   ```bash
   .\run_api.bat
   ```

5. Load the Chrome extension in your browser:
   - Navigate to `chrome://extensions`
   - Enable "Developer mode"
   - Click "Load unpacked" and select the `chrome_extension` directory.

## Usage
1. Navigate to a YouTube video.
2. Click the extension icon in the browser toolbar.
3. Use the available features:
   - Click "Analyze Sentiment" to get sentiment insights and generate a word cloud.
   - Ask questions related to the video content.
   - Generate blog posts based on the video transcript.

## Contributing
We welcome contributions to the YouTube Video Analysis Chrome Extension! If you would like to contribute, please follow these guidelines:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them with descriptive messages.
4. Push your changes and submit a pull request.

### Code of Conduct
Please follow the project's code of conduct when you contribute.
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## License
This project is licensed under the MIT License. See the LICENSE file for more details.

## FAQ
**Q: How do I report a bug?**  
A: You can report bugs by opening an issue in the GitHub repository.

**Q: Can I use this extension on other video platforms?**  
A: Currently, the extension is designed specifically for YouTube. Support for other platforms may be added in the future.
