# Auto Face Tracker

This project implements an automated face tracking system using computer vision and mechanical control. It consists of two main phases: face detection using a webcam and stepper motor integration for physical tracking.

## Project Overview

The system automatically detects and tracks faces using a webcam, then controls a stepper motor to keep the face centered in the frame, creating an interactive tracking mechanism.

## Project Phases

### Phase 1: Face Detection & Tracking
- Utilizes OpenCV for real-time face detection
- Processes webcam feed for face recognition
- Implements center point calculation for tracking
- Provides visual feedback of detection

### Phase 2: Stepper Motor Integration
- Arduino-based stepper motor control
- Precise angular positioning
- Smooth tracking movement
- Integration with face detection feedback

## Requirements

### Software Requirements
- Python 3.x
- OpenCV (cv2)
- Arduino IDE
- Required Python libraries:
  - opencv-python
  - numpy

### Hardware Requirements
- Webcam
- Arduino board
- Stepper motor
- Appropriate power supply
- USB cable for Arduino connection

## Setup Instructions

1. **Python Environment Setup**
   ```bash
   pip install opencv-python numpy
   ```

2. **Arduino Setup**
   - Install the Arduino IDE
   - Upload the `stepper_motor.ino` sketch to your Arduino board

3. **Hardware Assembly**
   - Connect the stepper motor to the Arduino board
   - Position the webcam on the stepper motor mount
   - Ensure proper power supply connections

## Usage

1. Connect the Arduino to your computer
2. Run the face detection script:
   ```bash
   python face.py
   ```
3. Position yourself in front of the webcam
4. The system will automatically detect and track your face

## Features

- Real-time face detection
- Automatic face tracking
- Smooth motor movement
- Center point calculation
- Visual feedback

## Project Structure

```
├── face.py              # Face detection and tracking implementation
├── stepper_motor.ino    # Arduino stepper motor control code
└── README.md           # Project documentation
```

## Contributing

Feel free to contribute to this project by:
1. Forking the repository
2. Creating your feature branch
3. Committing your changes
4. Pushing to your branch
5. Creating a Pull Request

## License

This project is open source and available under the MIT License.

