# Multimedia Image Processing

Python implementation of fundamental image processing techniques.

## Techniques Implemented

### Color Quantization
- Greyscale conversion
- Median Cut algorithm
- Octree quantization

### Compression
- Frequency domain compression
- Spatial frequency analysis

### Tone Mapping
- HDR processing
- Brightness/darkness adjustment

### Filtering
- Gaussian filter (normalized)
- Gaussian filter (non-normalized)
- Box filter 5x5
- Box filter 20x20
- Median filtering

## Layout

One folder per question, each holding the script, its input image, and the
outputs that script writes:

| Folder | Technique | Input |
|---|---|---|
| `Question 1/` | Greyscale, median cut, octree quantization | `Tiger.jpg` |
| `Question 2/` | k-means colour compression (k = 16) | `Dog.jpg` |
| `Question 3/` | Spatial vs. frequency sampling at 2/4/8/16 | `Zebra.jpg` |
| `Question 4/` | HDR from bracketed exposures (Debevec) | `dark/med/bright.jpg` |
| `Question 5/` | Box and Gaussian filters, normalized and not | `Torgya-Arunachal Festival.jpg` |
| `Question 6/` | Bit-plane slicing and reconstruction | `low_light.jpg`, `bright_light.jpg` |

## Running

The scripts use relative paths, so run each from inside its own folder:

```bash
cd "Question 1" && python Question1.py
```

## Dependencies

```bash
pip install numpy pillow opencv-python scikit-learn scipy imageio
```

`numpy` and `pillow` are used everywhere; `opencv-python` and `scikit-learn` by
Question 2, `scipy` by Question 5, `imageio` by Question 4.
