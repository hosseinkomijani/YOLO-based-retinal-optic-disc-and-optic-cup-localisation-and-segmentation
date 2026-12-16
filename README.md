This repository contains the implementation of a YOLO-based deep learning framework for automatic optic disc (OD) and optic cup (OC) segmentation in retinal fundus images. The proposed approach investigates the application of YOLO architectures for pixel-level segmentation of these anatomical structures, enabling the automated delineation of both the optic disc and optic cup. The framework aims to provide accurate and efficient segmentation, facilitating the extraction of clinically relevant morphological features.
This method presents an automated end-to-end system, cascade deep learning framework based on YOLO architecture for robust localisation and precise segmentation of OD and OC regions. First, a customised YOLOv5 detector is employed to localise the optic nerve head under varying imaging conditions. The localised region of interest (ROI) is then forwarded to a YOLOv9-Seg model, which performs fine-grained, pixel-level OD/OC segmentation.

You can find more information: https://link.springer.com/chapter/10.1007/978-3-032-35393-1_8

<img width="925" height="707" alt="image" src="https://github.com/user-attachments/assets/1166f257-7781-4e55-bf83-5b29c6f33680" />
