# Face Recognition

Recognise faces from a webcam in three steps, using OpenCV's Haar cascade detector and LBPH recogniser.

## Run
```bash
pip install opencv-contrib-python numpy
```
1. `capture_faces.py` collects face samples for a person
2. `train_model.py` trains the recogniser
3. `recognize.py` labels faces live, and marks low-confidence matches as Unknown (press `q` to quit)

Run `python capture_faces.py --help` for the capture options. Face images and models stay on your computer.

*Task 3 of my AI internship at SyntecxHub.*
