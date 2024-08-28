# Face Recognition Projects Wiki

## Overview

Welcome to the Face Recognition Projects Wiki. This repository contains two distinct face recognition implementations developed during an internship at Diffuse AI:

1. **Face Recognition from Uploaded Video**: Detects and recognizes faces from video files.
2. **Live Face Recognition via Webcam**: Performs real-time face recognition using a webcam.

## Table of Contents

- [Repo1A: Face Recognition from Uploaded Video](#repo1a-face-recognition-from-uploaded-video)
  - [About Repo1A](#about-repo1a)
  - [Requirements Repo1A](#requirements-repo1a)
  - [Installation Repo1A](#installation-repo1a)
  - [Usage Repo1A](#usage-repo1a)
  - [Results Repo1A](#results-repo1a)
- [Repo1B: Live Face Recognition via Webcam](#repo1b-live-face-recognition-via-webcam)
  - [About Repo1B](#about-repo1b)
  - [Requirements Repo1B](#requirements-repo1b)
  - [Installation Repo1B](#installation-repo1b)
  - [Usage Repo1B](#usage-repo1b)
  - [Results Repo1B](#results-repo1b)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## Repo1A: Face Recognition from Uploaded Video

### About Repo1A

This project focuses on recognizing faces from an uploaded video file. It processes the video frame by frame to detect and identify faces using pre-trained models.

### Requirements Repo1A

- **Google Colab** or **Local Python Environment**
- **Python 3.6+**

### Installation Repo1A

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/a1n13a1n13d4/Machine-Learning-Intern-DiffuseAi.git
   cd Machine-Learning-Intern-DiffuseAi
   ```

2. **Install Dependencies**:
   ```bash
   pip install numpy opencv-python dlib face_recognition imutils
   ```

3. **Setup in Google Colab**:
   - Upload the `REPO1A.ANAND.Face_Recognition_From_Upload_Video` folder to Google Drive.
   - Modify the `video_path` variable in `face_recognition_video.py` to point to your video file in Google Drive.

### Usage Repo1A

1. **Upload Your Video**: Place your video file in Google Drive.
2. **Modify Script**: Update `video_path` in `face_recognition_video.py` to your video’s location.
3. **Run the Script**: Execute the script in Google Colab.
4. **Output**: Processed video and logs saved in Google Drive.

### Results Repo1A

- Processed video with recognized faces.
- Log file with detected face information.

---

## Repo1B: Live Face Recognition via Webcam

### About Repo1B

This project enables real-time face recognition using a webcam. It captures video frames from the webcam and detects faces live.

### Requirements Repo1B

- **Anaconda Navigator** or **Local Python Environment**
- **Python 3.6+**

### Installation Repo1B

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/a1n13a1n13d4/Machine-Learning-Intern-DiffuseAi.git
   cd Machine-Learning-Intern-DiffuseAi
   ```

2. **Create and Activate Environment**:
   ```bash
   conda create -n face_recognition_env python=3.6
   conda activate face_recognition_env
   ```

3. **Install Dependencies**:
   ```bash
   pip install numpy opencv-python dlib face_recognition imutils
   ```

### Usage Repo1B

1. **Ensure Webcam Connection**.
2. **Run the Script**:
   ```bash
   python live_face_recognition.py
   ```
3. **View Output**: Real-time face recognition displayed in the webcam feed window.

### Results Repo1B

- Real-time face recognition in the webcam feed.
- Log of recognized identities and timestamps.

---

## Contributing

Contributions are welcome! To contribute:

1. **Fork the Repository**.
2. **Clone Your Fork**:
   ```bash
   git clone https://github.com/your-username/Machine-Learning-Intern-DiffuseAi.git
   ```
3. **Create a New Branch**:
   ```bash
   git checkout -b feature-or-bugfix
   ```
4. **Make Changes** and **Test**.
5. **Commit and Push**:
   ```bash
   git commit -m "Description of changes"
   git push origin feature-or-bugfix
   ```
6. **Create a Pull Request** on GitHub.

Please follow coding standards and include documentation for your contributions.

---

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/a1n13a1n13d4/Face-Recognition-Project/blob/main/LICENSE) file for more details.

## Contact

For inquiries or collaboration, contact:

**Anand Sundaramoorthy**  
**Email:** [sanand03072005@gmail.com](mailto:sanand03072005@gmail.com?subject=Inquiry%20About%20Face%20Recognition%20Project&body=Hi%20Anand,%0A%0AI'm%20interested%20in%20learning%20more%20about%20the%20Face%20Recognition%20Projects%20you%20developed%20during%20your%20Machine%20Learning%20Internship%20at%20Diffuse%20AI.%20I%20have%20some%20questions%20and%20would%20like%20to%20discuss%20potential%20collaborations.%0A%0AThank%20you!%0A%0ABest%20regards,%0A[Your%20Name])  
**LinkedIn:** [Anand Sundaramoorthy](https://www.linkedin.com/in/anands37/)
