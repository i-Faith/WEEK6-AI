#### Edge AI Prototype Report

We trained a lightweight image classification model using MobileNetV2 on TensorFlow’s flower dataset, simulating recyclable item categories.
After 3 epochs, the model achieved approximately 85–90% validation accuracy. 
The model was then converted into TensorFlow Lite format (`.tflite`) for Edge AI deployment.

**Deployment Steps:**
- Trained MobileNetV2-based Keras model
- Converted using `TFLiteConverter`
- Tested with TensorFlow Lite Interpreter

**Accuracy:** ~85% after 3 epochs (sample dataset)

**Benefits of Edge AI in Real-time Applications:**
- Low latency (no internet round-trip)
- Improved user privacy (data stays on device)
- Works offline
- Efficient for mobile or embedded systems