
# SWASTHRA — Smart Women's Health Screening & Risk Assessment

An AI-assisted smartphone-based preliminary anemia screening prototype for community healthcare workers.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Status](https://img.shields.io/badge/Status-Research_Prototype-orange?style=for-the-badge)

## Project Overview

SWASTHRA is a healthcare technology prototype designed to explore accessible, non-invasive preliminary anemia screening using smartphone-captured eye images and deep learning.

The project aims to support community healthcare workers by providing a digital screening workflow and facilitating appropriate medical referrals.

## Problem Statement

Access to conventional anemia screening may be limited in underserved communities due to infrastructure, equipment and accessibility challenges.

SWASTHRA explores how smartphone technology and artificial intelligence can support preliminary risk assessment and encourage timely clinical evaluation.

## Objectives

- Explore smartphone-based preliminary anemia risk screening.
- Develop a user-friendly healthcare screening interface.
- Integrate image-based deep learning predictions.
- Support beneficiary registration and screening workflows.
- Encourage appropriate clinical testing and referrals.

## Designed Features

- Healthcare worker authentication
- Beneficiary registration
- Guided image capture and upload
- Preliminary AI-based risk screening
- Screening history and dashboard
- Referral and follow-up workflows
- Mobile-friendly user interface

Feature availability may vary depending on the current prototype version.

## System Architecture

```mermaid
flowchart TD
    A[Healthcare Worker] --> B[Web Application]
    B --> C[Beneficiary Registration]
    C --> D[Eye Image Capture]
    D --> E[Python ML API]
    E --> F[Image Preprocessing]
    F --> G[MobileNetV2 Model]
    G --> H[Preliminary Risk Assessment]
    H --> I[Result Interface]
    I --> J[Clinical Referral]
```

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, TypeScript |
| Development Tools | Vite |
| Backend Model API | Python |
| Deep Learning | TensorFlow, MobileNetV2 |
| Image Processing | OpenCV |
| Model Development | Google Colab |
| Version Control | Git and GitHub |

## Machine Learning Approach

The associated machine learning component uses transfer learning with MobileNetV2 to classify eye images for preliminary anemia screening.

The model workflow includes:

1. Image collection and preprocessing.
2. Image resizing and normalization.
3. Feature extraction using MobileNetV2.
4. Binary classification.
5. Threshold tuning and performance evaluation.
6. Integration with the application through an API.

## Getting Started

### Prerequisites

- Node.js
- Bun
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/Nehaka-del/swasthra-health.git
cd swasthra-health
```

Install dependencies:

```bash
bun install
```

Start the development server:

```bash
bun run dev
```

Open the local URL displayed in your terminal.

## Related Repository

The machine learning inference API is maintained separately:

[SWASTHRA Anemia Screening API](https://github.com/Nehaka-del/swasthra-anemia-api)

## Future Enhancements

- Larger and more diverse training datasets
- Improved image quality assessment
- Robust real-world performance validation
- Multilingual accessibility
- Secure healthcare data management
- Improved referral tracking

## Important Disclaimer

SWASTHRA is an academic research prototype intended for preliminary screening exploration. It is not a clinically validated diagnostic tool and must not replace blood tests, professional medical advice or clinical diagnosis.

## Contributors

Developed as a collaborative student project.

## Author Profile

[Neha K A — GitHub](https://github.com/Nehaka-del)

---

**Technology for accessible healthcare.**
