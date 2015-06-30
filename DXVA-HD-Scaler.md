### Compatibility

Older drivers / GPUs may not support DXVA HD scaling at all. When this happens, you will get a fallback warning on MPDN's player statistics screen (or debug OSD as some of you call it).

### Scaling Quality

Currently it would appear that all 3 major GPU vendors (Nvidia, AMD and Intel) do not implement different algorithms for the 3 different settings provided by DXVA HD API - Normal, Speed and Quality. This may change in the future so if you find changing scaling mode makes a difference to your image, do let us know.

That said, Intel by far has the best DXVA HD scaling quality. It would appear that Nvidia and AMD both use hardware bilinear scaling. However, being the "best" doesn't mean it's any good. From a brief comparison, it's exactly the same as MPDN's Bicubic scaler with 100 sharpness (without anti-ringing). In fact, its cost of scaling is about the same too (DXVA HD version is a fraction cheaper to run).

### Limitations

DXVA HD only accepts 8-bit input and output - at least for all the hardware tested so far (do let us know otherwise) - so your image will be converted to 8-bit for scaling. Depending on how you configure MPDN's rendering pipeline, this may or may not be a problem. In very basic usage patterns, decimating bits could be negligible but if you want maximum quality, you should give this one a pass.