# Visual Fusion: Early & Late Fusion with LiDAR and Camera

This repository contains hands-on projects from a **[Visual Fusion course](https://courses.thinkautonomous.ai/visual-fusion)**, exploring **early fusion** and **late fusion** techniques to combine **LiDAR point clouds** and **camera images** for obstacle detection.

---

## Projects & Workshops

### 1. LiDAR-Camera Projection

* Load and visualize **Point Clouds**
* Load and visualize **Images**
* Fuse LiDAR and Camera data manually
* Project LiDAR **Point Clouds onto Images**
* Run projections on videos

![Demo1](output/out_proj_3d_to_2d.gif) 

### 2. Early Fusion Project

1. Project 3D Point Clouds → 2D Images
2. Detect obstacles in **2D (Camera)**
3. Fuse results for improved detection

![Demo1](output/out_early_fusion.gif) 

### 3. Late Fusion Project

1. Detect obstacles in **2D (Camera)**
2. Detect obstacles in **3D (LiDAR)**
3. Project 3D bounding boxes onto images
4. Fuse **3D LiDAR bboxes with 2D Camera bboxes**
5. Visualize final fused objects

---

## Key Learnings

* Handling **multimodal data** (LiDAR + Camera)
* Difference between **early and late fusion strategies**
* Projecting **3D point clouds onto 2D images**
* Visualizing **fused results** in images and videos