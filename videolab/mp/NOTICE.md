# Pose engine files

- `vision_bundle.mjs`, `vision_wasm_internal.*`, `vision_wasm_nosimd_internal.*`: MediaPipe Tasks Vision 0.10.14 (`@mediapipe/tasks-vision` on npm), Apache License 2.0, © Google LLC.
- `pose_model.wasm`: Google's `pose_landmarker_full.task` model (April 2023 build), Apache License 2.0, renamed so that static hosts serve it. It is a zip bundle, not WebAssembly. Taken from the npm package `pose-landmarker-react-native` 0.1.0 and checked byte for byte against `vision-camera-pose-landmarks-plugin` 0.1.0 (SHA-256 `4eaa5eb7a98365221087693fcc286334cf0858e2eb6e15b506aa4a7ecdcec4ad`).
