# Click Click Flush: Developer Product Brief

## 1. What we are building

Click Click Flush is a **desktop application that identifies visible parasites from a photo**. A user imports or captures an image, an AI model (YOLO) running on their own computer detects the organism, and the user reviews the result before it is finalised.

It covers parasites visible without a microscope, such as ticks, fleas, lice, mites, bedbugs and worm segments.

It is a **screening and decision support tool, not a diagnostic device**. Nothing in the interface or copy should diagnose or recommend treatment.

## 2. The problem

People who find a suspected parasite usually can't identify it quickly, and expert help may be slow or far away. We give them a fast, private first answer and point them to expert confirmation.

## 3. Who uses it

* **Veterinary clinic staff** need quick identification while examining animals.
* **Pet owners** need plain language answers and advice to see a professional.
* **Pest control technicians** need fast screening to plan treatment.
* **Field and surveillance staff** need offline identification and exportable records.
* **Academic labs** need reliable screening and a record of corrections.

## 4. Core user flow

1. On first run, the user accepts the disclaimer and chooses whether to share telemetry.
2. They import a JPG or PNG, drag and drop it, or capture it with a camera.
3. The app checks for blur, lighting, resolution and missing scale, and suggests a retake if needed.
4. The model runs locally and shows bounding boxes, species labels and confidence scores.
5. The user **must** confirm, relabel, reject or add each detection.
6. The app shows guidance and a "see an expert" path.
7. The user exports a PDF with the image, detections, disclaimer, model version and timestamp.

## 5. What you need to build

**Must have**

* Image import and quality check
* Detection and classification for Wave 1 species, including several organisms in one image, sorted by confidence
* An "uncertain" result when confidence is below the calibrated threshold
* A clear message when nothing is detected or the organism is unsupported
* Mandatory correction flow, with corrections stored locally
* PDF report export
* Disclaimer and consent gate before any results, shown again after major updates
* Model versioning, updates and rollback
* The full core workflow working offline

**Should have:** camera capture and anonymous telemetry that is off unless the user agrees. Sharing images needs a separate consent.

**Could have:** local session history with a delete all option.

## 6. Technical direction

* **Model:** YOLOv8, v10 or v11, trained with PyTorch and Ultralytics
* **Inference:** ONNX Runtime, with no GPU required
* **App:** PyQt/PySide, or Electron with a Python backend (to be decided in M0)
* **Data:** CVAT or Label Studio for annotation, DVC for versioning
* **Platform:** Windows 10 and 11 (64 bit) first, with macOS and Linux assessed in M3

## 7. Quality targets

* At least **85% recall per species** on realistic test photos (proposed, to be agreed with the client)
* Inference in **5 seconds or less** on minimum spec CPU hardware
* At least **99% crash free sessions** in beta
* At least **80% task success** in usability testing
* Signed installer, model integrity check, keyboard navigation, readable contrast and scalable text

Split training and test data **by source image, not by crop**, or our accuracy figures will be falsely high.

## 8. Not in version 1

Microscopic parasites, diagnosis or treatment advice, mobile, live video, cloud inference, user accounts, cloud sync, dashboards and medical record integration.

## 9. Delivery plan

| Milestone | Weeks | Your focus |
|---|---|---|
| M0 Discovery | 1 to 4 | Feasibility and architecture decision |
| M1 Data | 5 to 12 | Dataset and annotation pipeline |
| M2 Baseline | 13 to 18 | Prove accuracy and speed |
| M3 Alpha | 19 to 28 | Build the desktop app |
| M4 Beta | 29 to 36 | Retrain, fix and harden |
| M5 Launch | 37 onwards | Release, monitor and expand |

We launch with **3 to 5 species**, then add more only when the data and accuracy support it. Each milestone must pass its gate before the next begins.

## 10. Issues to resolve before we build

These are my observations on the document:

* **Licensing:** Ultralytics YOLO is released under AGPL 3.0. A closed source commercial app will likely need their paid licence, which isn't budgeted.
* **Code signing:** We require a signed installer, but there is no budget line for a certificate.
* **Telemetry:** M3 includes a telemetry backend, but I see no clear hosting budget for it.
* **Hardware:** "Minimum spec" needs an exact CPU and RAM definition.
* **Accuracy gate:** M2 mentions 85% for "top species", while the PRD says every species. We should settle on one.
