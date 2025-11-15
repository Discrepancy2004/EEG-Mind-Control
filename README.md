# SSVEP BCI Experiment

A Steady-State Visual Evoked Potential (SSVEP) Brain-Computer Interface experiment using BrainFlow and PsychoPy. This system supports both OpenBCI Cyton/Ganglion hardware and synthetic (simulated) boards for testing.

## Features

- **Multi-frequency SSVEP stimulation** with customizable flicker frequencies
- **Real-time EEG recording** via BrainFlow (Cyton, Ganglion, or Synthetic boards)
- **Visual stimulus presentation** using PsychoPy with corner-positioned flicker targets
- **CCA-based classification** for frequency detection
- **Comprehensive signal processing** including:
  - Band-pass filtering
  - Notch filtering (60 Hz line noise)
  - Band-stop filtering
  - Sliding window analysis
- **Command classification** using multi-trial voting system

## Requirements

### Hardware

- **OpenBCI Cyton** or **Ganglion** board (optional - can run in synthetic mode)
- Computer with display for stimulus presentation
- EEG electrodes and gel (if using real hardware)

### Software

- Python 3.8+
- See `requirements.txt` for Python dependencies

## Installation

1. **Clone the repository:**

```bash
git clone https://github.com/yourusername/ssvep-bci.git
cd ssvep-bci
```

2. **Install dependencies:**

```bash
pip install -r requirements.txt
```

3. **Verify BrainFlow installation:**

```bash
python -c "import brainflow; print('BrainFlow version:', brainflow.__version__)"
```

## Usage

### Running with Synthetic Board (No Hardware Required)

Perfect for testing the system without EEG hardware:

```bash
python ssvep_experiment.py run \
    --board synthetic \
    --freqs 7.0 9.5 12.0 \
    --trial-sec 8 \
    --rest-sec 4 \
    --reps 2 \
    --outfile data/recording_synth.csv
```

### Running with OpenBCI Cyton

```bash
python ssvep_experiment.py run \
    --board cyton \
    --serial /dev/tty.usbserial-XXXX \
    --freqs 7.0 9.5 12.0 \
    --trial-sec 10 \
    --rest-sec 5 \
    --reps 3 \
    --outfile data/recording_cyton.csv \
    --first-4-channels
```

**Note:** Replace `/dev/tty.usbserial-XXXX` with your actual serial port:

- **macOS/Linux:** Usually `/dev/tty.usbserial-*` or `/dev/ttyUSB*`
- **Windows:** Usually `COM3`, `COM4`, etc.

### Running with OpenBCI Ganglion

```bash
python ssvep_experiment.py run \
    --board ganglion \
    --serial /dev/tty.usbserial-XXXX \
    --freqs 7.0 9.5 12.0 \
    --trial-sec 10 \
    --rest-sec 5 \
    --reps 3 \
    --outfile data/recording_ganglion.csv \
    --first-4-channels
```

## Command Line Arguments

### Required Arguments

- `--board`: Board type (`cyton`, `ganglion`, or `synthetic`)

### Optional Arguments

- `--serial`: Serial port for hardware boards (required for cyton/ganglion)
- `--freqs`: Target flicker frequencies in Hz (default: `7.0 9.5 12.0`)
- `--trial-sec`: Duration of each trial in seconds (default: `10.0`)
- `--rest-sec`: Rest period between trials in seconds (default: `5.0`)
- `--reps`: Number of repetitions per trial (default: `3`)
- `--outfile`: Output CSV filename (default: `recording.csv`)
- `--first-4-channels`: Use only first 4 EEG channels

## How It Works

### Stimulus Presentation

The system displays flickering boxes at specified frequencies in the corners of the screen:

- **2 frequencies:** Top-Left, Bottom-Right (diagonal)
- **3 frequencies:** Top-Left, Top-Right, Bottom-Left
- **4 frequencies:** All four corners

Default frequencies map to specific colors:

- **7.0 Hz:** Red
- **9.5 Hz:** White
- **12.0 Hz:** Green

### Signal Processing Pipeline

1. **Acquisition:** EEG data recorded at board's sampling rate (typically 200-250 Hz)
2. **Preprocessing:**
   - Band-pass filter (5.5-15 Hz)
   - Notch filter (60 Hz for line noise)
   - Band-stop filter (10-11 Hz)
3. **Windowing:** Sliding 1-second windows with 0.25s overlap
4. **Classification:** CCA applied to each window
5. **Voting:** Majority vote across windows determines detected frequency

### CCA Classification

Canonical Correlation Analysis (CCA) compares EEG signals with reference sine/cosine signals at target frequencies. The frequency with highest correlation is selected.

### Command Mapping

The system maps frequency combinations to commands:

- Each trial produces one letter: `a` (7 Hz), `b` (9.5 Hz), or `c` (12 Hz)
- Multiple trials create command sequences (e.g., "abc", "aaa", "bca")
- 27 possible 2-trial commands for flexible BCI control

## Output Files

Data is saved in CSV format with the following columns:

- `timestamps`: Sample timestamps
- `marker`: Event markers (trial start indicators)
- `EEG1`, `EEG2`, `EEG3`, `EEG4`: EEG channel data

Files are named with repetition prefix: `0-recording.csv`, `1-recording.csv`, etc.

## Project Structure

```
ssvep-bci/
├── ssvep_experiment.py    # Main experiment script
├── requirements.txt       # Python dependencies
├── README.md             # This file
├── LICENSE               # License information
├── .gitignore           # Git ignore patterns
├── data/                # EEG recordings (created at runtime)
│   └── .gitkeep
└── results/             # Analysis outputs (created at runtime)
    └── .gitkeep
```

## Troubleshooting

### Display Refresh Rate

The system measures your display refresh rate at startup. For best results:

- Use a monitor with refresh rate ≥60 Hz
- Avoid frequencies that are exact divisors of refresh rate (aliasing)
- Common refresh rates: 60, 75, 120, 144 Hz

### Serial Port Issues

If you can't connect to your OpenBCI board:

```bash
# List available serial ports (macOS/Linux)
ls /dev/tty.*

# List available serial ports (Windows)
# Use Device Manager → Ports (COM & LPT)
```

### PsychoPy Window Issues

If the stimulus window doesn't appear:

- Check if another application is using fullscreen mode
- Try running in windowed mode (default)
- Update graphics drivers

## Scientific Background

SSVEP-based BCIs exploit the brain's natural response to flickering visual stimuli. When viewing a flickering target, the visual cortex generates electrical activity at the same frequency as the flicker. This frequency-specific response can be detected in EEG signals and used for communication.

### Key References

- Lin et al. (2007). "Frequency recognition based on canonical correlation analysis for SSVEP-based BCIs"
- Bin et al. (2009). "An online multi-channel SSVEP-based brain–computer interface using a canonical correlation analysis method"

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Acknowledgments

- **BrainFlow** for unified board interface
- **PsychoPy** for stimulus presentation
- **OpenBCI** for open-source EEG hardware
- **scikit-learn** for CCA implementation

## Contact

For questions or issues, please open an issue on GitHub.

---

**Note:** This is research/educational software. Not intended for medical use.
