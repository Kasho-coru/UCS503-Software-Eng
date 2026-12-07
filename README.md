# UCS503-Software-Engineering
Project : AgriVision-Edge


Smallholder farmers and field agronomists frequently encounter crop foliar diseases in 
rural agricultural zones where cellular connectivity is intermittent or unavailable, rendering 
cloud-dependent diagnostic applications unusable. AgriVision-Edge addresses this gap as 
a completely offline Android application designed to operate strictly within a 100 MB 
installation and asset footprint. The system integrates an on-device image preprocessing 
pipeline (camera capture/gallery import, resolution and blur validation, ROI cropping, 
resizing, and tensor normalisation), a post-training quantized TensorFlow Lite (TFLite) 
convolutional neural network for multi-class crop leaf disease classification (16 disease 
classes across four crops, trained on the PlantVillage dataset), a confidence-based 
abstention gate that prevents unreliable predictions on ambiguous or non-leaf inputs, and 
an embedded offline SQLite agronomic knowledge base providing symptoms, causative 
agents, and actionable field remedies. Evaluated on representative leaf image test suites on 
a mid-range Android device (OnePlus Nord CE 3), AgriVision-Edge achieves sub-second 
local inference latency, maintains total packaged size under 100 MB, and reliably flags 
low-confidence captures for retaking. Key limitations include restriction to trained crop
disease classes, sensitivity to extreme lighting or severe occlusion, and the need for 
periodic application updates to expand disease coverage.
