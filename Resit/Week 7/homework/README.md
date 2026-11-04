# Resit - Workshop Week 7: Computer vision (object recognition)

I missed the Week 7 workshop. This folder shows that I did the in-class
work, together with Domile Žukaitė.

## In-class assignment
Our MVP: **How many bikes are parked in front of the school?**
A photo of the bike racks goes in, and the number of bikes comes out.
We used the object recognition technique with a pre-trained YOLOv8 model.

- [Week7_Object_Recognition_Bikes.ipynb](Week7_Object_Recognition_Bikes.ipynb):
  data processing, ground truth, model, evaluation, MVP, and failures and
  harm (section 8)
- [Slides - Workshop 7 retake.pdf](Slides%20-%20Workshop%207%20retake.pdf):
  the five parts of the presentation
- [photos_safe/](photos_safe/): our 28 photos of the bike racks, with people
  in the background blurred

Result: on photos with 0–5 bikes the model is off by about 1 bike on average
(MAE 1.1), but in full racks it misses about half of the bikes (MAE 10.1).
