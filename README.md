# QUASAR EEG + ECG Interactive Plot
## How to run
1. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt

2. Run:
    jupyter lab

3. Open eegecg_plot.ipynb and run all cells.

4. Open eeg_ecg_plot.html in a browser to see the plot.

## Design choices

 EEG is plotted on the left Y-axis.ECG and CM signals are shown on the right Y-axis.A range slider and built-in zoom is provided which makes scrolling through the data easy.Legend allows turning channels on/off to reduce clutter and better readability and understanding.

## AI Use
 Parts of the code structure (plotting templates) were assisted by AI. Setup, loading,final cleaning, scaling choices, and submission setup were done manually.

## Future work

1. Stack EEG traces vertically for better readability.
2. Add GUI checkboxes for selecting channels interactively.
3. Add z-score per channel.