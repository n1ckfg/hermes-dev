- This is a Raspberry Pi with a V3D GPU and no active display. You will need to set up a private X display for testing. 
- Identify the OpenGL version used by the repo code (for example, desktop GL 2.1) and the Raspberry Pi hardware version (for example, Pi 4). 
- Check that the real V3D GPU is reachable for benchmarking.
- See if you can get hardware-accelerated GL (the Pi's V3D) through a headless Wayland compositor + Xwayland, rather than only software llvmpipe.
- Headless labwc should give you an Xwayland display (:0) that renders on the real V3D GPU. 
- Finally, check a few OF APIs that are commonly relied on for GPU work (for example interleaved VBO buffers, shader uniforms).

