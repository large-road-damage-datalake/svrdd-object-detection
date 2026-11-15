# SVRDD

## Overview

Object detection packaging of SVRDD (Street View Road Damage Dataset), a Beijing city road-surface benchmark with region-wise imagery annotated in VOC and YOLO formats.

- Task: object_detection
- Images: 8000
- Annotations: 20804
- Classes: 7 (Alligator Crack, Longitudinal Crack, Longitudinal Patch, Manhole Cover, Pothole, Transverse Crack, Transverse Patch)
- Annotation format: PASCAL VOC XML (source also includes YOLO TXT labels)
- Viewpoint: wide-view
- Country: China (Beijing)

## Region Coverage

- Chaoyang: 2000 images
- Dongcheng: 1000 images
- Fengtai: 2000 images
- Haidian: 2000 images
- Xicheng: 1000 images

## Imagery

- Street-view images from Baidu Maps (0 and 45 degree pitch views concatenated into 1024x1024 images), captured mainly in 2019 and 2020.
- 8,000 images were retained from a pool of 844,432 after cleaning; use of the imagery is subject to the Baidu Maps Open Platform Terms of Service (see LICENSE.md).
- Annotated with LabelImg by three trained annotators who cross-checked each other's work.

## Source Dataset

- Source: https://zenodo.org/records/10100129
- Paper: https://www.nature.com/articles/s41597-024-03263-7
- License: CC BY 4.0

## Package Repository

- https://github.com/large-road-damage-datalake/svrdd-object-detection
