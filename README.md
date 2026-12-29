# EIS-Based Battery Screening Pipeline

Automated electrochemical impedance spectroscopy (EIS) screening of prismatic
Li-ion cells for second-life applications. The pipeline covers raw data
validation, Savitzky–Golay filtering, Akima resampling, equivalent-circuit
features, graphical Nyquist features, and SOH / group prediction with
pre-trained CatBoost (regression) and LightGBM (classification) models.

Developed at Fraunhofer LBF, Darmstadt, as part of a master thesis.

## Features

- **Kramers–Kronig (KK) validation** of every EIS file using `pyimpspec`
  (automatic RC-element selection, relative residuals).
- **Signal processing:** Savitzky–Golay smoothing, Akima resampling onto a
  log-frequency grid (19 → 24 points, or 498 points for dense resampling).
- **Graphical analysis:** highest- and lowest-frequency points, zero
  crossing, and arc peak extracted from the Nyquist curve.
- **Nyquist plotting** for raw, filtered and resampled spectra.
- **Machine-learning inference** on five selectable feature sets (FS1–FS5).
- **Embedded firmware** (AD5940/AD5941 front end, EVAL-ADICUP3029 board) for
  sequential multi-cell measurement through a 4-channel relay module.

## Repository structure

```
.
├── data/                    # raw EIS Excel files (e.g. BAT_1.xlsx, BAT_2.xlsx)
├── scripts/
│   ├── kk_validation.py     # Kramers–Kronig test with pyimpspec
│   ├── dense_resampling.py  # Akima resampling to 498 points, Nyquist plot
│   ├── graphical_analysis.py# Feature points on the Nyquist curve
│   └── nyquist_plot.py      # Raw Nyquist plot
├── models/                  # pre-trained models (CatBoost_model_[2].cbm, LightGBM_model_[2].txt)
├── latex/                   # pgfplots figures and tables used in the thesis
├── firmware/                # embedded C code (main.c, relay.c, eis_app.c, uart.c, ...)
├── gui/                     # screening GUI source
├── results/                 # generated figures and CSV outputs
├── requirements.txt
└── README.md
```

Adjust the tree to match your repository.

## Installation

Requires Python 3.9 or newer.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

`requirements.txt`:

```
numpy
pandas
scipy
matplotlib
openpyxl
pyimpspec
catboost
lightgbm
```

## Input data format

Each Excel file must contain three columns, in this order, with no header
row, or with the header removed:

| Column | Meaning              | Unit |
|--------|----------------------|------|
| 1      | Frequency            | Hz   |
| 2      | Z′ (real part)       | Ω    |
| 3      | Z″ (imaginary part)  | Ω    |

The scripts sort the data by ascending frequency and plot −Z″ against Z′.

## Usage

Set the input path in each script, or pass it as an argument. The examples
below assume the files are in `data/`.

**1. Kramers–Kronig validation**

```bash
python scripts/kk_validation.py data/BAT_2.xlsx
```

Prints the number of RC elements, the log F extension, and the relative
residuals for the real and imaginary parts.

**2. Dense Akima resampling and Nyquist plot (498 points)**

```bash
python scripts/dense_resampling.py data/BAT_2.xlsx
```

**3. Graphical analysis of the Nyquist curve**

```bash
python scripts/graphical_analysis.py data/BAT_2.xlsx
```

Marks the highest frequency (1), lowest frequency (2), zero crossing (3) and
peak (4) on the Akima-resampled curve.

**4. Raw Nyquist plot**

```bash
python scripts/nyquist_plot.py data/BAT_1.xlsx
```

## Method summary

| Step | Method | Setting |
|------|--------|---------|
| Filtering | Savitzky–Golay | window [5], polynomial order [2] |
| Resampling | Akima (cubic, local slopes) | log₁₀(frequency) grid |
| Peak search | Maximum −Z″ | 5 Hz to 500 Hz band |
| Zero crossing | First sign change of −Z″ on the high-frequency side of the peak | linear interpolation |
| KK validation | pyimpspec, automatic RC selection | default settings |

Replace the bracketed settings with the values used in the thesis.

## Results (example: BAT_2)

- KK validation: 8 RC elements, log F extension −0.72.
- Mean absolute relative residuals: ≈ 0.9 % (real), ≈ 1.8 % (imaginary).
- Largest deviations at low frequency (≈ 2.015 Hz and ≈ 1.22 Hz).

## Hardware (for reproducing the measurements)

- Analog Devices AD5941 analog front end on an EVAL-ADICUP3029 board
- 4-channel relay module (SRD-05VDC-SL-C), active-low inputs
- Coaxial four-wire Kelvin probes, spring-loaded, on prismatic cell terminals
- Sivonic EIS-meter for reference measurements

## Firmware

The firmware is written in C for the ADuCM3029 with the AD5940 driver library.
Build it with Keil µVision or the ADI CrossCore toolchain. Open
`firmware/MultiBattery_EIS_AD5941.uvprojx` (or your project file) and build.

## Citation

If you use this code, please cite the thesis:

```
Balda, A. (2026). Development of an Automated EIS-Based Battery Screening
Pipeline for Second-Life Applications. Master thesis, [University], Darmstadt.
```

## License

[Choose a license, for example MIT, and add a LICENSE file.]

## Acknowledgements

Fraunhofer LBF, supervisor Savan Dihora. [Add any other acknowledgements.]

## Contact

Ashish Balda — [email address]
