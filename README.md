# Image Resizer

A collection of Python experiments that implement nearest-neighbor-style image enlargement and reduction for color and grayscale images. The repository also includes a Jupyter notebook exploring a Numba-optimized resizing implementation.

This is an educational code collection, not a packaged library or command-line application. The scripts are independent experiments with hard-coded example paths and parameters.

## Repository contents

| File | Purpose |
| --- | --- |
| `resize_colored_images.py` | Enlarges a color image by replicating each source pixel into a square block. |
| `resize_colored_images_real.py` | Resizes a color image using a scalar scale factor and source-pixel lookup. |
| `resize_colored_images_real_not_equal.py` | Uses separate row and column scale factors; its input path is currently an absolute Windows path. |
| `resize_colored_images_real_shape.py` | Resizes a color image toward a requested output shape; its input/output directory is currently hard-coded. |
| `resize_colored_scalable_rate.py` | Enlarges a color image by an integer replication factor. |
| `resize_gray_fixed_rate_2.py` | Demonstrates fixed-factor pixel replication on a color image. |
| `resize_gray_scalabale_rate.py` | Converts a color image to grayscale and enlarges it by pixel replication. |
| `resize_numba.ipynb` | Interactive notebook containing a Numba-based resizing experiment. |

The scripts use different sample filenames. The tracked images in the repository are examples and are not automatically selected by every script.

## Requirements

For the standalone scripts:

- Python
- NumPy
- scikit-image
- tqdm (used by scripts that display progress bars)
- Matplotlib (used by the comparison/plotting scripts)

For the notebook, the imports also include Numba and Matplotlib.

Install the common dependencies with:

```bash
python -m pip install numpy scikit-image tqdm matplotlib
```

For the notebook:

```bash
python -m pip install jupyter numba
```

## Running the examples

Clone the repository and install the dependencies. Then choose a script and review its input filename, output filename, and resize parameters before running it:

```bash
python resize_colored_images_real.py
```

Most scripts read an image immediately when executed and write a result to a relative path. A few scripts contain absolute Windows paths that must be changed to a valid local image path first. Some scripts also open image display windows, so run them in a graphical desktop environment.

To explore the notebook, start Jupyter:

```bash
jupyter notebook
```

Open `resize_numba.ipynb` and run its cells in order. Review the notebook's image path and parameters before execution. Numba may compile functions on first use, making the initial call slower than later calls.

## Algorithm notes and limitations

- The script implementations are experiments, not a unified API; parameters and input/output paths are configured inside each file.
- Pixel-replication examples implement nearest-neighbor-style enlargement. They do not provide high-quality reconstruction filters.
- Reduction examples select source pixels by coordinate mapping; they do not apply an anti-aliasing prefilter.
- Input dimensionality is assumed by several scripts (for example, some unpack image shape into exactly three dimensions), so grayscale and alpha-channel inputs may need adaptation.
- There is no automated test suite or package-level interface currently defined in the repository.

## License

See [LICENSE](LICENSE).
