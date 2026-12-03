# ArtMorph AI — Real-Time Neural Style Transfer

**Developed by:** [Adarsh Singh](https://github.com/Adarsh36029)

**ArtMorph AI** is an end-to-end Deep Learning web application that transfers artistic styles from any reference painting onto content photographs in real time using **Adaptive Instance Normalization (AdaIN)** in PyTorch.

---

## Key Features
- **Real-Time Arbitrary Style Transfer:** Apply any painting or artistic texture onto user-uploaded images without retraining the network for each style.
- **Adjustable Style Strength ($\alpha$):** Interactive slider (`0.0` to `1.0`) to control the blend between the original content image and the stylized output.
- **Responsive Web Interface:** Built with Flask, Bootstrap 5, and WTForms featuring live client-side image previews, built-in gallery examples, and one-click result downloads.
- **CPU & GPU Compatible:** Automatically detects CUDA availability and runs smoothly on CPU environments.

---

## Tech Stack
- **Deep Learning & Computer Vision:** Python, PyTorch, Torchvision (VGG-19 Encoder & Custom AdaIN Decoder), Pillow, NumPy
- **Backend & Web Framework:** Flask, Flask-WTF, WTForms, Werkzeug, Gunicorn
- **Frontend UI:** HTML5, CSS3, Bootstrap 5, JavaScript

---

## Project Structure
```text
ArtMorph-AI/
├── NST_Code/
│   ├── experiment/final_exp/      # Trained AdaIN decoder weights (decoder_final.pth)
│   ├── static/uploads/            # Uploaded and generated stylized images
│   ├── style_data/                # Reference artistic style images
│   ├── templates/index.html       # Web interface template
│   ├── utils/                     # VGG encoder, decoder & AdaIN modules
│   ├── app.py                     # Main Flask application
│   ├── train.py                   # Model training script
│   └── vgg_normalised.pth         # Pre-trained VGG-19 feature extractor
├── Demo_IO_Images/                # Sample content and style images for testing
├── code.ipynb                     # Experimentation & feature extraction notebook
├── requirements.txt               # Python dependencies
└── README.md

## Installation & Local Setup

1. Clone the repository
   git clone https://github.com/Adarsh36029/AI-Neural-Style-Transfer-AdaIN.git
   cd AI-Neural-Style-Transfer-AdaIN

2. Create and activate a virtual environment
   python -m venv venv
   venv\Scripts\activate

3. Install required dependencies
   pip install -r requirements.txt

4. Run the Flask web application
   cd NST_Code
   python app.py

5. Open in browser
   http://localhost:5000