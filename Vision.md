# Vision

Axiom includes a native image preprocessing and vision execution path that is
kept separate from the text-only decode path.

## Image path

The public implementation covers image input preparation and the vision-tower
integration boundary. A model-family adapter is responsible for connecting
vision features to the appropriate language-model input format.

## Video path

Video-container decoding is optional. It is enabled only when the verified
FFmpeg development toolchain is available:

```sh
make CUDA_ARCH=sm_120 MEDIA=1
```

Unsupported containers return an explicit error. A container must not be
reported as supported merely because an image frame can be extracted from it.

## Verification checklist

- Confirm image dimensions and color format.
- Check the vision-tower tensor layout for the selected family.
- Verify preprocessing normalization against the model contract.
- Test unsupported media with an expected explicit error.
- Record the model, checkpoint and preprocessing configuration.
