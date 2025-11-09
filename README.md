🐾 Animal Classification Model using TensorFlow & Streamlit

This project is a Deep Learning-based Animal Classification Web App that can accurately identify animals from images. Built using TensorFlow (Keras) for model development and Streamlit for deployment, the app provides a fast, simple, and interactive way to classify animal species using state-of-the-art computer vision techniques.

🔍 Project Overview

The model is trained on a diverse dataset containing 15 animal classes:
Bear, Bird, Cat, Cow, Deer, Dog, Dolphin, Elephant, Giraffe, Horse, Kangaroo, Lion, Panda, Tiger, and Zebra.
It uses Transfer Learning with ResNet50, a powerful convolutional neural network pre-trained on ImageNet. By fine-tuning the final layers and applying data augmentation, the model achieves exceptional accuracy in predicting the correct animal species.

🚀 Features

🧠 High Accuracy (≈99%) on validation data.
📷 Image Upload Support — users can upload JPG, JPEG, or PNG images.
⚡ Real-Time Prediction — instant inference through the Streamlit web interface.
🐘 ResNet50 Backbone — ensures robust feature extraction and transfer learning efficiency.
🖥️ Deployed Web App — intuitive, lightweight, and responsive design.

⚙️ Technical Details

Frameworks: TensorFlow, Keras, Streamlit
Model Type: Convolutional Neural Network (ResNet50 base)
Input Size: 224×224 pixels
Output Classes: 15 animals
Optimizer: Adam
Loss Function: Sparse Categorical Crossentropy
Deployment: Streamlit web application

💡 How It Works

The uploaded image is resized and preprocessed using ResNet’s input pipeline.
The trained model predicts the class probabilities for all 15 animals.
The app displays the top prediction with its confidence score in real-time.

❤️ Acknowledgment

This project demonstrates how AI and deep learning can be used to recognize and classify animals efficiently. Developed with passion and curiosity, it’s a step toward understanding how computer vision can help in wildlife research, education, and environmental monitoring.

This project demonstrates how AI and deep learning can be used to recognize and classify animals efficiently. Developed with passion and curiosity, it’s a step toward understanding how computer vision can help in wildlife research, education, and environmental monitoring.
