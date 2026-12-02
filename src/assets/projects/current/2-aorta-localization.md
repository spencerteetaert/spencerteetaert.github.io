---
title: "Robot Localization Inside the Aorta"
dates: "April - November 2026"
bannerImg: "images/aorta_localization.png"
abstract: "Flouroscopy-based localization of a continuum robot during endovascular intervention."
publications:
  - Magnan2027
---
## Background

One of the interventions used for stroke patients is an endovascular thrombectomy, where a catheter is inserted into the patient's thigh and navigated through the vascular system to the brain. This procedure is extremely difficult and requires a specialist to perform. This makes the procedure out of reach for smaller medical centers, motivating robotic automation of the procedure. One of the most challenging parts of the procedure is navigating through the aortic arch, a branching part of the vasculature that typically contains large bends. This work, in collaboration with researchers at the University of California San Diego, proposes a localization method for estimating the location of a robot while navigating this region.

## The Idea

We mount uniquely identifiable radio-opaque markers on the robot that can be detected using a single fluoroscopy imager (i.e. x-ray). This provides position information in 2 axes. We use a white noise robot motion and shape prior and a tendon actuation model to further regularize the estimates. A fluoroscopy imager is typically mounted to an arm that allows it to move, a fact that we take advantage of to recover information in the 3rd axis. Lastly, a pre-operative scan of the patient provides an estimate of the shape of the arch, information that we further include to [softly] constrain the estimate.

## Results

Coming soon...

## Acknowledgement

This project was led by Aedan Mangan of UCSD's Moritmoto lab and supported by large number of other doctors and researchers, without whom this work would have not been possible.
