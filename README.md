# AI Smart Mirror — Adaptive LED Lighting

**Computer vision for personalized, inclusive lighting**

A research prototype that uses camera-based skin-tone recognition to adjust the intensity of smart-mirror LED lighting. The goal is to improve the lighting experience under varying conditions.

## Approach

1. Capture and preprocess an image.
2. Use computer vision and a MobileNetV2-based model for skin-tone recognition.
3. Translate the estimated skin tone into LED intensity adjustment on a Raspberry Pi 4.

The original project reports **95.4% accuracy** in its experiment. That figure is reported from the project, not independently reproduced here or a guarantee for new lighting conditions or populations.

## Technology

Python · OpenCV · MobileNetV2 · TensorFlow / TensorFlow Lite · Raspberry Pi 4

## Repository guide

- [Project notebooks](Capsule%20AI%20SKIN%20TONE%20RECOGNITION%20SMART%20MIRROR%20PROJECT/) — preprocessing, training and model execution
- `processed model/` and `trained models/` — model artifacts

Hardware and compatible model dependencies are required to reproduce the physical prototype. Use consented inputs when testing image-based systems. The system is not intended to identify individuals.

**Status:** academic computer-vision research prototype.
