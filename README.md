# CV_CCA
# Smart Surveillance & Crowd Analytics System
**Complex Computing Activity | Computer Vision**
**Roll Numbers: 23-AI-21, 23-AI-45, 23-AI-47**

## What This Project Does
This system processes a video stream to detect and count people in real time,
monitors a restricted zone, draws motion trails, overlays a crowd density
heatmap, and triggers a visual alert when the crowd count exceeds a threshold.

## Required Libraries

Run these commands in your terminal before running the code:

pip install ultralytics
pip install opencv-python
pip install numpy
pip install matplotlib

## Project Folder Structure

project_folder/
├── surveillance.py        ← main source code
├── crowd_video2.mp4       ← input video
├── yolov8n.pt             ← downloaded automatically on first run
├── output_annotated.avi   ← generated after running
├── density_graph.png      ← generated after running
├── edge_samples.png       ← generated after running
└── README.md              ← this file

## How to Run

1. Place your input video in the same folder as surveillance.py
2. Make sure VIDEO_PATH in the config section matches your video filename
3. Open terminal in the project folder
4. Run: python surveillance.py
5. A preview window will open. Press Q to stop early.
6. After completion, three output files are saved automatically:
   - output_annotated.avi  (fully annotated video)
   - density_graph.png     (crowd density over time graph)
   - edge_samples.png      (Canny and Sobel edge detection samples)

## Configuration (top of surveillance.py)

| Parameter         | Default             | Description                          |
|-------------------|---------------------|--------------------------------------|
| VIDEO_PATH        | crowd_video2.mp4    | Input video filename                 |
| OUTPUT_PATH       | output_annotated.avi| Output video filename                |
| DENSITY_THRESHOLD | 5                   | Alert triggers above this count      |
| TRAIL_LENGTH      | 25                  | Number of past positions in trail    |
| SKIP_FRAMES       | 3                   | YOLO runs every Nth frame            |
| SAMPLE_INTERVAL   | 60                  | Edge sample saved every N frames     |


## Notes
- YOLOv8n model (~6MB) downloads automatically on first run
- No GPU required — runs on CPU
- Open output_annotated.avi with VLC or Movies & TV app for best playback
