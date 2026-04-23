# AI Concepts - NMS and Fuzzy Logic

### 1. Non-Max Suppression (NMS)
- **Purpose:** A technique used in Object Detection to select the best bounding box for an object.
- **Problem it Solves:** Detection models often predict multiple overlapping boxes for the same object. NMS removes the redundant, less accurate boxes.
- **How it Works:**
    1. It takes all bounding boxes for a single object and sorts them by their **Confidence Score**.
    2. It selects the box with the highest confidence score.
    3. It then calculates the overlap (IoU - Intersection over Union) of this box with all other boxes.
    4. Any box with a high overlap is "suppressed" or removed.
    5. The process repeats for the next highest confidence box.

### 2. Fuzzy Logic
- **Concept:** A form of logic that deals with reasoning that is approximate rather than fixed and exact.
- **vs. Boolean Logic:** Boolean logic is 0 or 1 (True or False). Fuzzy Logic can be any value between 0 and 1 (e.g., 0.8 True, 0.2 False). It mimics human reasoning.
- **Key Processes:**
    - **Fuzzification:** Converts a precise "crisp" input value into a "fuzzy" value.
        - *Example:* Input `Temperature = 28°C` (Crisp) -> `0.7 Hot` (Fuzzy).
    - **Defuzzification:** Converts the fuzzy output back into a precise "crisp" value that can be used for an action.
        - *Example:* Fuzzy Output `Fan Speed = 0.8 High` -> `Set Fan to Level 4` (Crisp Action).
- **Use Case:** Used in systems like air conditioners, washing machines, and anti-lock braking systems where answers are not just yes or no.

---
**Subject:** BIT 1st Year, 2025 - AI Theory  
**Date:** April 23, 2026
