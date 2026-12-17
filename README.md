# Traffic sign coordinate editor

Public interactive coordinate editor for the camera, vehicle, signs, building, lawn, and scene model. The page supports coordinate sets **v1** (Night Owl) and **v2** (Morning Lark); v2 opens by default. Editing controls are collapsed until the user selects **Редактировать**.

The scene and coordinates are model hypotheses, not field survey measurements. The sign zone vector and its hatched rectangle are geometric aids in the model, not a legal determination of the sign's area of effect.

## Preview

GitHub Pages: https://iqdoctor.github.io/traffic-sign-coordinate-editor-mvp/

## Map API key

For the local demonstration, the Yandex Maps API key is Base64-obfuscated in the page to keep its literal value out of full-text source searches. This is only light obfuscation: the browser can recover the key from source, and it is sent to Yandex Maps when loading the map. This does not replace server-side authorization.

## Reference

Archived photo-parallax model: https://iqdoctor.github.io/traffic-sign-photo-parallax-model/#scene
