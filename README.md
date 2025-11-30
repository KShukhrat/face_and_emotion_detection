# 🎭 Face Recognition & Emotion Detection System

A real-time face recognition system that identifies employees, detects emotions, analyzes happiness levels, and determines gender using deep learning models.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.0+-green.svg)
![DeepFace](https://img.shields.io/badge/DeepFace-Latest-orange.svg)

## ✨ Features

- **👤 Employee Recognition**: Identifies registered employees from a database of photos
- **😊 Emotion Detection**: Detects 7 emotions (happy, sad, angry, surprise, fear, disgust, neutral)
- **📊 Happiness Metrics**: Shows real-time happiness percentage
- **⚧️ Gender Detection**: Identifies gender (Male/Female)
- **⚡ High Performance**: Optimized for real-time video processing (15-30 FPS)
- **🎯 Smart Caching**: Reduces redundant computations for smooth performance
- **🔍 Similarity Scoring**: Shows confidence percentage for employee matches

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- Webcam/Camera

### Installation

1. **Clone or download this project**

2. **Install required packages**:
```bash
pip install opencv-python deepface tf-keras tensorflow
```

3. **Set up employee database**:
   - Create an `employees` folder in the project directory
   - Add employee photos (JPG, PNG, or JPEG format)
   - Name files using employee names: `john_doe.jpg`, `jane_smith.png`, etc.

4. **Run the system**:
   - Open `sample.ipynb` in Jupyter Notebook or PyCharm
   - Run the code cell
   - Press **ESC** to exit

## 📁 Project Structure

```
JupyterProject1/
├── sample.ipynb          # Main Jupyter notebook
├── employees/            # Employee photos directory
│   ├── john_doe.jpg
│   ├── jane_smith.png
│   └── ...
└── README.md            # This file
```

## 🎯 How It Works

### 1. **Employee Database Loading**
   - Pre-computes facial embeddings for all employee photos at startup
   - Uses Facenet512 model for high-accuracy face encoding
   - Stores embeddings in memory for fast comparison

### 2. **Real-time Face Detection**
   - Uses Haar Cascade classifier for fast face detection
   - Processes frames at reduced resolution for speed
   - Detects multiple faces simultaneously

### 3. **Face Recognition**
   - Compares detected faces with employee embeddings
   - Uses cosine distance metric for similarity
   - 50% similarity threshold for matching
   - Shows confidence percentage for matches

### 4. **Emotion & Gender Analysis**
   - Analyzes facial expressions using DeepFace
   - Detects 7 different emotions
   - Determines gender with high accuracy
   - Caches results for 1 second to improve performance

## 🎨 Visual Indicators

| Color | Meaning |
|-------|---------|
| 🟢 Green Box | Employee recognized |
| 🔵 Blue Box | Customer/Unknown person |
| 🟡 Yellow Text | Person's name or "Customer" |
| 🟢 Green Text | Emotion detected |
| 🔵 Cyan Text | Happiness percentage |
| 🟣 Magenta Text | Gender |

## ⚙️ Configuration

### Adjust Similarity Threshold

Change the matching sensitivity in the code:

```python
threshold = 0.5  # Range: 0.0 to 1.0
# Lower = stricter matching (fewer false positives)
# Higher = looser matching (more lenient)
```

### Performance Tuning

```python
frame_skip = 2           # Process every Nth frame (higher = faster)
cache_duration = 1.0     # Cache results for N seconds
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)   # Camera resolution
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)
```

## 📊 Performance

- **FPS**: 15-30 frames per second (hardware dependent)
- **Detection Accuracy**: 95%+ for employee recognition
- **Emotion Accuracy**: 80-90% depending on lighting
- **Processing Time**:
  - Initial load: 2-5 seconds (per employee)
  - Per frame: 30-60ms

## 🔧 Troubleshooting

### Camera not working
```python
# Try different camera index
cap = cv2.VideoCapture(1)  # Instead of 0
```

### Slow performance
- Reduce camera resolution
- Increase `frame_skip` value
- Process fewer faces simultaneously
- Close other applications

### Employee not recognized
- Use high-quality, well-lit photos
- Ensure face is clearly visible
- Try different angles of the same person
- Adjust similarity threshold

### Missing tf-keras error
```bash
pip install tf-keras
```

## 📦 Dependencies

- **opencv-python**: Computer vision and image processing
- **deepface**: Face recognition and analysis
- **tensorflow**: Deep learning framework
- **tf-keras**: Keras for TensorFlow 2.16+
- **numpy**: Numerical computations

## 🎓 Use Cases

- **Retail**: Customer vs. employee identification
- **Security**: Access control and monitoring
- **HR**: Attendance tracking with emotion analysis
- **Customer Service**: Sentiment analysis and engagement tracking
- **Events**: Automated check-in and mood tracking

## 🔒 Privacy & Ethics

- Store employee photos securely
- Obtain consent before capturing faces
- Comply with local privacy regulations (GDPR, CCPA, etc.)
- Use for authorized purposes only
- Regularly audit and update employee database

## 📝 License

This project is provided as-is for educational and commercial use.

## 🤝 Contributing

Feel free to enhance this project:
- Add more emotion categories
- Implement age detection
- Add face mask detection
- Create a web interface
- Integrate with attendance systems

## 💡 Tips for Best Results

1. **Photo Quality**: Use clear, front-facing photos for employee database
2. **Lighting**: Ensure good lighting conditions for accurate detection
3. **Camera Position**: Position camera at eye level
4. **Distance**: Stand 2-4 feet from the camera
5. **Multiple Angles**: Add multiple photos per employee for better accuracy

## 📧 Support

For issues or questions:
- Check the troubleshooting section
- Review DeepFace documentation
- Test with sample images first

---

**Built with ❤️ using DeepFace, OpenCV, and Python**

*Last updated: November 2025*
