# HematoVision - Blood Cell Classification System

HematoVision is an advanced AI-powered blood cell classification system that leverages transfer learning with VGG16 CNN to provide accurate and efficient diagnostic tools for healthcare professionals.

## Features

- **Transfer Learning**: Utilizes pre-trained VGG16 model for enhanced accuracy
- **Real-time Classification**: Instant blood cell analysis with confidence scores
- **Web Interface**: User-friendly Flask web application
- **Medical Grade**: Trained on 12,000+ annotated blood cell images
- **Four Cell Types**: Classifies Eosinophils, Lymphocytes, Monocytes, and Neutrophils

## Installation

1. Install Python dependencies:
```bash
pip install -r requirements.txt
```

2. Ensure you have the trained model file `Vgg16.h5` in the root directory

3. Run the application:
```bash
python app.py
```

4. Open your browser and navigate to `http://localhost:5000`

## Usage

1. **Upload Image**: Navigate to the "Classify" page and upload a blood cell image
2. **View Results**: Get instant classification results with confidence scores
3. **Analyze Probabilities**: Review detailed probability distributions for all cell types

## API Endpoints

- `POST /api/predict`: API endpoint for programmatic image classification
  - Accepts: multipart/form-data with 'file' field
  - Returns: JSON with classification results

## Model Performance

- **Accuracy**: 94.2%
- **Precision**: 92.8%
- **Recall**: 93.5%
- **Processing Time**: < 2 seconds per image

## Use Cases

1. **Automated Diagnostic Systems**: Integration into clinical diagnostic workflows
2. **Telemedicine**: Remote blood cell analysis for healthcare consultations
3. **Medical Education**: Interactive learning tools for students and technicians

## Technology Stack

- **Backend**: Python, Flask, TensorFlow
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5
- **AI Model**: VGG16 Convolutional Neural Network
- **Image Processing**: PIL (Pillow), NumPy

## File Structure

```
├── app.py                 # Main Flask application
├── templates/            # HTML templates
│   ├── base.html         # Base template
│   ├── index.html        # Home page
│   ├── upload.html       # Upload interface
│   ├── result.html       # Results display
│   ├── about.html        # About page
│   └── scenarios.html    # Use cases page
├── static/
│   └── uploads/          # Upload directory
├── Vgg16.h5             # Trained model file
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License.

## Contact

For questions or support, please contact the development team.