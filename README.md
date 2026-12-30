# DSH-Net-Dual-Stream-Harmonization-Network
DSH-Net (Dual-Stream Harmonization Network) integrates biomechanical and bioelectrical signals to recognize driving tasks.
The network first processes the two streams separately to account for their distinct temporal and spectral characteristics. A temporal encoder extracts features from biomechanical signals, while a multiscale frequency-domain encoder represents bioelectrical activity. At three successive stages, gated cross-attention enables information exchange between the streams while preserving their individual representations. The resulting features are combined and processed by a transformer-based fusion module and a classifier. This architecture integrates body movement and physiological activity for multimodal driving behaviour recognition.

# The code will be made public soon
