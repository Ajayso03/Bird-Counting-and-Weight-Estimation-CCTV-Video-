# Bird-Counting-and-Weight-Estimation-CCTV-Video-

A prototype computer vision + FastAPI service that analyzes fixed-camera poultry CCTV videos to:

Count birds over time using detection + tracking

Estimate bird weight using a pixel-area–based weight proxy

Generate annotated output videos

Expose results via a REST API

This project was built as part of a Bird Counting and Weight Estimation candidate task, with a strong focus on ML depth, system design, and practical trade-offs 

Bird_Counting_and_Weight_Estima…

.

🚀 Features

✅ Bird detection using YOLOv8 (Ultralytics)

✅ Stable multi-object tracking with persistent IDs

✅ Time-series bird count output (timestamp → count)

✅ Per-bird weight proxy estimation (pixel area)

✅ Annotated output video with bounding boxes, IDs, and counts

✅ REST API built using FastAPI

✅ Configurable FPS sampling, confidence threshold, and IoU threshold

🧠 Approach Overview
1. Bird Detection & Tracking

Uses YOLOv8 Nano (yolov8n.pt), pretrained on COCO.

Filters detections to the bird class (class ID = 14).

Uses model.track(..., persist=True) to maintain stable tracking IDs across frames.

Prevents double-counting by counting unique active track IDs per frame.

2. Handling Occlusions & ID Stability

YOLOv8’s internal tracker maintains IDs across short occlusions.

If a bird disappears for an extended time, it may receive a new ID (a known limitation).

This behavior is acceptable for a prototype and documented explicitly.

3. Weight Estimation (Proxy-Based)

True bird weights (grams) are not available.

A relative weight proxy is computed using:

Weight Proxy Index = Bounding Box Width × Height (pixel area)


For each bird ID, the average pixel area across frames is used.

A simple confidence heuristic is applied:

high → more than 10 observations

low → limited observations

📌 To convert this proxy into real weight (grams), the following would be required:

Camera calibration (pixel → cm mapping)

Camera height and angle

Ground-truth bird weights for regression or scaling

🏗️ Tech Stack

Python 3.9+

FastAPI

OpenCV

Ultralytics YOLOv8

NumPy

Uvicorn

📂 Project Structure
.
├── bird.py                 # Main FastAPI application
├── temp_data/              # Temporary storage for input/output videos
├── README.md               # Project documentation
└── requirements.txt        # (optional) dependencies

⚙️ Setup Instructions
1. Clone the Repository
git clone https://github.com/your-username/bird-counting-weight-estimation.git
cd bird-counting-weight-estimation

2. Create a Virtual Environment (Recommended)
python -m venv venv
source venv/bin/activate      # Linux / macOS
venv\Scripts\activate         # Windows

3. Install Dependencies
pip install fastapi uvicorn opencv-python ultralytics numpy


⚠️ On first run, YOLOv8 will automatically download yolov8n.pt.

▶️ Running the API
python bird.py


The API will be available at:

http://127.0.0.1:8000


Swagger UI:

http://127.0.0.1:8000/docs

🔌 API Endpoints
✅ Health Check

GET /health

Response

{
  "status": "ok",
  "service": "Poultry Analysis API"
}

🎥 Analyze Video

POST /analyze_video
Content-Type: multipart/form-data

Parameters
Name	Type	Default	Description
file	video	required	CCTV video file
fps_sample	int	30	Frames per second to sample
conf_thresh	float	0.3	Detection confidence threshold
iou_thresh	float	0.5	IoU threshold for tracking
Example curl Command
curl -X POST "http://127.0.0.1:8000/analyze_video" \
  -F "file=@sample_video.mp4" \
  -F "fps_sample=30" \
  -F "conf_thresh=0.3" \
  -F "iou_thresh=0.5"

📊 Sample JSON Response (Truncated)
{
  "counts_timeseries": [
    { "timestamp_sec": 0.0, "bird_count": 5 },
    { "timestamp_sec": 0.5, "bird_count": 6 }
  ],
  "weight_estimates": [
    {
      "bird_id": 3,
      "estimated_weight_proxy_index": 12450.3,
      "unit": "pixel_area",
      "confidence": "high"
    }
  ],
  "tracks_sample": [
    {
      "frame": 12,
      "id": 3,
      "box": [120, 80, 210, 190],
      "weight_proxy": 9900
    }
  ],
  "artifacts": {
    "annotated_video_path": "/absolute/path/to/annotated_video.mp4"
  }
}

🎞️ Output Artifacts

📹 Annotated video

Bounding boxes

Tracking IDs

Bird count overlay

📄 Structured JSON output

Count time series

Weight proxy estimates

Sample tracking data

⚠️ Limitations & Future Improvements

Uses generic COCO bird class, not poultry-specific

Weight estimation is relative, not absolute

ID switches may occur during heavy occlusion

Future enhancements:

Poultry-specific fine-tuned model

Camera calibration for real-world weight (grams)

Re-ID logic for long occlusions

Batch processing & cloud deployment

🧪 Compliance with Task Requirements

✔ Bird detection & tracking
✔ Count over time
✔ Weight estimation (proxy)
✔ Annotated output video
✔ FastAPI service
✔ Configurable parameters
✔ Clear assumptions documented

All requirements from the candidate task specification are fulfilled 

Bird_Counting_and_Weight_Estima…

.

📌 Author

Ajay S
AI / ML Engineer
GitHub: https://github.com/Ajayso03
