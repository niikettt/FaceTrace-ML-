# TraceID – Frame-wise CCTV Monitoring for Missing Individuals

## Overview

TraceID is an AI-powered surveillance system designed to assist in locating missing individuals by analyzing CCTV footage. The system uses facial recognition and computer vision techniques to identify a person's presence across video frames and provide their last seen timestamp and location information.

The project aims to support law enforcement agencies, public safety departments, and organizations in reducing the time required to trace missing persons by automating the CCTV monitoring process.

---

## Problem Statement

Finding missing individuals in crowded environments is a time-consuming process that often requires manually reviewing hours of CCTV footage. Traditional methods are inefficient and may delay rescue or recovery efforts.

TraceID addresses this challenge by:

* Automating face detection and recognition from CCTV footage.
* Identifying matching faces across multiple frames.
* Recording timestamps of detections.
* Providing the last known location of the individual.

---

## Features

* Face Detection using OpenCV.
* Facial Recognition using Deep Learning models.
* Frame-by-frame CCTV video analysis.
* Automatic timestamp extraction.
* Last seen location identification.
* High accuracy matching system.
* Scalable architecture for multiple CCTV feeds.

---

## Tech Stack

| Category                | Technology                    |
| ----------------------- | ----------------------------- |
| Programming Language    | Python                        |
| Computer Vision         | OpenCV                        |
| Deep Learning           | TensorFlow / Face Recognition |
| Data Processing         | NumPy, Pandas                 |
| Development Environment | Jupyter Notebook, VS Code     |
| Version Control         | Git & GitHub                  |

---

## System Architecture

1. Upload CCTV footage.
2. Extract video frames.
3. Detect faces in each frame.
4. Compare detected faces with the target image.
5. Store matched frames and timestamps.
6. Generate a report containing:

   * Match Confidence Score
   * Timestamp
   * Last Seen Frame
   * Location Information

---

## Project Workflow

```text
Input Image
      ↓
CCTV Video Feed
      ↓
Frame Extraction
      ↓
Face Detection
      ↓
Face Recognition
      ↓
Timestamp Logging
      ↓
Last Seen Identification
      ↓
Result Generation
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/niikettt/TraceID.git
```

### Navigate to the Project Directory

```bash
cd TraceID
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python main.py
```

---

## Folder Structure

```text
TraceID/
│
├── dataset/
├── input_videos/
├── output/
├── screenshots/
├── models/
├── main.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Results

* Achieved approximately 94% facial recognition accuracy under controlled conditions.
* Successfully identified target individuals from CCTV footage.
* Reduced manual video analysis efforts significantly.
* Generated timestamp-based tracking reports.

---

## Future Enhancements

* Real-time CCTV monitoring.
* Multi-camera tracking support.
* Integration with cloud services.
* Mobile application for authorities.
* Alert notification system.
* Deployment using Docker and Kubernetes.

---

## Applications

* Missing Person Detection
* Public Safety Surveillance
* Airport Monitoring
* Railway Station Surveillance
* Smart City Initiatives
* Event Security Management

---

## Screenshots

> * Face Detection Output
> * Match Identification
> * Timestamp Report
> * Dashboard (if applicable)

---

## Contributors

* **Niket Mishra**


### "Leveraging AI and Computer Vision to Make Communities Safer."
