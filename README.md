# FACEAI — Face-Recognition-Based Student Analysis System

FACEAI marks student attendance by recognising faces in a webcam feed or a class photo. Each student is enrolled
once from a few photos; after that, the system tags every known face it sees and labels the rest as unknown.

This repo holds the recognition engine behind the paper
**"Facial Recognition Based Student Analysis System Using CNN"** (IJNIET, Vol. 24, 2024).

## How it works

```mermaid
flowchart LR
    P[people/&lt;name&gt;/ photos] --> E[Face Encoding.py<br/>128-d face embeddings]
    E --> K[(encoded_people.pickle)]
    K --> W[Face Recognition Webcam.py<br/>live tagging]
    K --> I[Face Recognition Image.py<br/>tag a class photo]
    N[Add new person to trained data.py] --> K
```

1. **Enrol** — put each student's photos in `people/<student name>/` and run `Face Encoding.py`. It detects the face in every
   photo, turns it into a 128-dimension embedding (dlib CNN via `face_recognition`) and saves all of them to `encoded_people.pickle`.
2. **Recognise** — `Face Recognition Webcam.py` reads the webcam, downsizes each frame 4× for speed, finds faces with HOG and
   compares each one against the stored embeddings (tolerance 0.5). Matches are boxed and named on screen.
3. **Tag a photo** — `Face Recognition Image.py` does the same for a single image and picks the person with the most matching embeddings.
4. **Add a student later** — `Add new person to trained data.py` appends a new person without re-encoding everyone.

## Run it

```bash
pip install -r requirements.txt        # face_recognition needs dlib (CMake + a C++ compiler)
cd Multiple-Face-Recognition-in-Videos
# add photos under ../people/<name>/ (or copy the people folder here), then:
python "Face Encoding.py"
python "Face Recognition Webcam.py"     # press q to quit
```

The scripts read `people/` and `encoded_people.pickle` from the folder you run them in.

## Privacy

Face photos and the trained `.pickle` file are biometric data, so they are git-ignored and never committed. Collect consent
before enrolling anyone.

## Stack

Python · face_recognition (dlib) · OpenCV · Pillow · NumPy

## License

Apache 2.0 — see [LICENSE](LICENSE).
