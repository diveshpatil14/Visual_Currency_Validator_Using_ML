Visual Currency Validator
Android Application for Currency & Fake Currency Detection using Machine Learning

##Project Overview

Visual Currency Validator is an Android application designed to help visually impaired users identify Indian currency denominations and verify whether a currency note is real or counterfeit using image processing and machine learning.

The application captures an image of a currency note, extracts key visual features, analyses their intensity, and provides audio feedback indicating:

Currency denomination (₹10, ₹20, ₹50, ₹100, ₹200, ₹500)

Authenticity status (Real / Fake)

This project focuses on accessibility, low processing time, and cost-effective real-time detection.

##Problem Statement

Visually impaired individuals face serious challenges in identifying currency denominations and detecting counterfeit notes, which can lead to financial dependency and fraud.

Existing solutions such as UV scanners are:

Expensive

Not portable

Not accessible to individuals

This project addresses these gaps using a mobile-based ML solution.

## Solution Approach

The system follows a structured pipeline:

Image Acquisition

Currency image captured via mobile camera

Pre-processing

RGB → Grayscale conversion

Noise reduction and image enhancement

Feature Extraction (ROI)

Security thread

Watermark

Identification mark

Serial number

Intensity Analysis

Feature intensities are calculated

If intensity ≥ 75% → Real

Else → Fake

Audio Output

Text-to-speech announces result and denomination


## System Architecture

Android Application (User Interface)

Image Processing Module

CNN-based Classification Logic

Voice Assistant (Text-to-Speech)

The entire system works offline, ensuring fast response time and accessibility.


## Technologies Used

Programming Language: Kotlin

Platform: Android Studio

Machine Learning: Convolutional Neural Network (CNN)

Libraries & Tools:

TensorFlow

OpenCV

Image Processing Techniques:

Grayscale conversion

Edge detection

ROI extraction

Accessibility:

Text-to-Speech (Audio feedback)


## Results

Achieved ~75–80% accuracy in detecting real vs fake currency

Correctly identifies denominations under good lighting conditions

Real-time response with low processing overhead

Output delivered as clear audio feedback


## Testing

The application was tested for:

Camera permissions

Audio output accuracy

Currency recognition

Error handling when currency is not detected

Test cases are documented in the project report.


## Future Enhancements

Improve accuracy using larger and more diverse datasets

Handle low-light and angled image conditions

Extend support to additional currencies

Improve counterfeit detection using deep learning feature learning

Integrate educational mode for learning currency features


## Team Contribution

This was a group project developed as part of the BE Computer Engineering curriculum.

My contribution included:

Research on image processing & ML techniques

System design and architecture understanding

Documentation and analysis

Supporting Android application logic


## Publications & Recognition

Published in Journal of Research Administration (2024)

Presented at National Conference on Invention and Innovation

Awarded prizes at national-level project competitions

(Details available in the project documentation.)