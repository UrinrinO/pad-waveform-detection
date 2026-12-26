# Early detection of peripheral arterial disease from pulse waveforms

Code for my MSc Artificial Intelligence dissertation at the University of South Wales (2024), supervised by Dr Mabrouka Abuhmida. It won the programme's Best Industrial Project Award.

The question was whether a pulse volume waveform alone could flag peripheral arterial disease (PAD). Recordings were labelled into four stages (control, mild, moderate, critical) using ankle-brachial index thresholds. After Butterworth filtering and baseline correction, I generated synthetic waveforms to balance the classes and compared Random Forest, SVM and neural network models (78 to 88% accuracy; multi-class AUC 0.97 for the SVM). On 16 real recordings the models had not seen, the SVM got 15 right and missed no PAD case. `app.py` serves the model behind a FastAPI endpoint as a screening prototype.

## Data

The clinical recordings, and the models trained on them, are not included in this repository because they contain patient data. To run the code you need pulse recordings in the same format as the original `EX001.csv` to `EX008.csv` files.

## Files

- `machine_learning.ipynb`: the full analysis notebook (outputs cleared)
- `machine_learning.py`: the same pipeline as a script
- `app.py`: FastAPI inference endpoint
