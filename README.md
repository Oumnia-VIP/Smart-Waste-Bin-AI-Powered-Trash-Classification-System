An intelligent waste management system that automatically sorts garbage into the correct bins using computer vision and deep learning. When a user approaches to throw away trash, a camera detects the waste type in real-time and opens only the appropriate bin lid.


 Project Overview
 
This project combines AI, computer vision, and IoT hardware to create an automated waste sorting solution. The system uses a ResNet-50 deep learning model trained on three categories of waste and controls Arduino-powered motorized bins to facilitate proper waste disposal.


✨ Features

-Real-time Waste Detection: Camera captures and classifies trash instantly

-Automatic Bin Control: Opens only the correct bin based on AI prediction

-Three Waste Categories:
   🥤 Plastic
   📦 Cardboard
   👕 Cloth

-Transfer Learning: Leverages pre-trained ResNet-50 for high accuracy with limited data

-Hardware Integration: Arduino-controlled servo motors for automated bin lids

-Efficient Processing: GPU-accelerated inference for fast response times


🛠️Technology Stack


-Software

Python 3.x - Main programming language 

PyTorch - Deep learning framework

OpenCV (cv2) - Real-time video capture and processing

PIL (Pillow) - Image preprocessing

PySerial - Arduino communication

ResNet-50 - Pre-trained CNN architecture (transfer learning)


-Hardware

Camera - Webcam for trash detection

3x Arduino Boards - Microcontroller units for bin control

3x Servo/DC Motors - Automated lid opening mechanism

3x Waste Bins - Separate containers for plastic, cardboard, and cloth

Power Supply - For Arduino and motors

USB Cables - Serial communication between PC and Arduinos


🎬 System Workflow 


User approaches with trash
       
Camera captures image
        
AI model classifies (plastic/cardboard/cloth)
        
Signal sent to correct Arduino
        
Motor opens corresponding bin lid
        
User disposes trash
        
Lid closes automatically
