# Track — Computer Vision Engineering

> CV is not the trendiest track in 2026 — but it's the most operationally important in Saudi specifically (Hajj, retail, security, NEOM, healthcare).
> A senior MLE with deployable CV skills is rare and well-paid.

---

## Vocabulary To Own

**Architectures:** ResNet, EfficientNet, ViT (Vision Transformer), ConvNeXt, YOLO family, Mask R-CNN
**Tasks:** classification, detection, segmentation, instance segmentation, pose estimation, face embedding
**Concepts:** receptive field, anchor boxes, NMS, IoU, mAP, backbone vs head
**Production:** ONNX export, TensorRT, model quantization (int8, fp16), edge inference
**Modern:** SAM (Segment Anything), Grounding DINO, CLIP, DINOv2

---

## Papers To Read

1. ResNet (He 2015)
2. Faster R-CNN (Ren 2015)
3. YOLO v3 / v5 / v8 — pick one to read deeply
4. Mask R-CNN (He 2017)
5. ViT (Dosovitskiy 2020)
6. CLIP (Radford 2021)
7. SAM (Kirillov 2023)
8. DINOv2 (Oquab 2023)
9. ConvNeXt (Liu 2022)
10. EfficientNet (Tan 2019)

---

## Books

**[Deep Learning for Vision Systems (Mohamed Elgendy)](https://www.manning.com/books/deep-learning-for-vision-systems)** — practical.
**[Computer Vision: Algorithms and Applications (Szeliski)](https://szeliski.org/Book/)** — free PDF, deeper.

---

## Hard Projects (Pick 2)

### Project 1 — Hilal (Crescent Moon) Detector
- Build an object detector for crescent moon visibility
- Train on amateur astrophotography images (legal sources only)
- Deploy as a web service that processes uploaded images
- Real cultural-religious value — genuine novelty

### Project 2 — Pilgrim Document Verification API
- OCR + face detection + document layout analysis
- Handle low-quality images, multilingual text, partial captures
- Deploy with PII handling (PDPL-compliant)

### Project 3 — Arabic Calligraphy Style Classifier
- Classify Arabic calligraphy by style (Diwani, Kufi, Naskh, Thuluth)
- Train ResNet or ViT on a museum-sourced dataset
- Publish model + dataset

### Project 4 — Retail Shelf Inventory
- Detect products on store shelves (synthetic or open dataset)
- Count, classify, estimate stock
- Edge-deployable (MobileNet, EfficientNet-Lite)

### Project 5 — Medical Imaging (with caution)
- ONLY with proper data, ethics, and disclaimers
- Classification on chest X-ray or similar public dataset
- Heavy emphasis on calibration + uncertainty quantification

---

## Interview Questions

- "How would you reduce a vision model's latency for edge deployment?"
- "Explain anchor boxes vs anchor-free detection."
- "Why does Vision Transformer beat CNN on large datasets?"
- "How do you handle class imbalance in object detection?"
- "What's mAP, exactly, and how does it depend on IoU threshold?"

---

## Voices To Follow

| Person | Focus |
|---|---|
| Yann LeCun | CV foundations + JEPA |
| Justin Johnson | Stanford CS231n lecturer |
| Adrian Rosebrock (PyImageSearch) | Practical CV |
| Ross Wightman (`timm` library author) | Production-grade CV models |
| Ultralytics team | YOLO production line |

---

## Definition of "Specialist"

End of 12 weeks:
- 8 papers interrogated
- 2 hard projects shipped
- One project deployed at production-grade with measurable latency / accuracy targets
- Familiar with `timm` and `torchvision.ops` at production depth
