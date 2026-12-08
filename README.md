# Image Resizer

A Python project exploring simple image-resizing algorithms for grayscale and
color images, including a Numba-optimized implementation in
`resize_numba.ipynb`.

## Requirements

The notebook imports the following libraries:

- NumPy
- scikit-image
- Matplotlib
- Numba

Install them with:

```bash
python -m pip install numpy scikit-image matplotlib numba
```

## Getting started

1. Clone this repository.
2. Install the requirements above.
3. Start Jupyter:

   ```bash
   python -m pip install jupyter
   jupyter notebook
   ```

4. Open `resize_numba.ipynb` and run the cells in order.
5. Set the input image in the notebook before running the resize examples.
   The notebook uses a scale factor such as `(2, 2)` for its resize call.

## Notes

- The notebook is an experimental, interactive example rather than a packaged
  command-line application.
- Numba may compile a function on its first call; that first run can take
  longer than subsequent calls.
- The notebook contains saved execution outputs. For a clean run, use
  **Kernel → Restart Kernel and Run All Cells** and address any notebook-specific
  missing imports or input-image paths reported by Jupyter.

## License

See the repository's license information, if provided.
