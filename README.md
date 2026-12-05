# Automatic-modulation-Classification-
A laptop-based Automatic Modulation Classification system using a Lightweight 1D-CNN and the RadioML 2016.10a dataset to classify digital modulation schemes (BPSK, QPSK, QAM16) from I/Q signal samples, with a Streamlit interface for predictions and confidence scores.
Automatic Modulation Classification Using a Lightweight 1D-CNN
A machine-learning project for classifying digital and analog modulation schemes from in-phase/quadrature (I/Q) radio signal samples using the RadioML 2016.10a dataset.
Project note: This repository is a GitHub-ready starter implementation based on the project description available so far. It is not a copy of the original project source code, trained model, or measured experimental results. The included baseline uses PyTorch; the framework used in the original implementation has not yet been confirmed. Replace or verify the baseline with your actual project files and add genuine results before presenting it as the final implementation.

Project overview
Automatic Modulation Classification (AMC) identifies the modulation format of a received radio signal without requiring prior knowledge of the transmitter's modulation scheme. This project uses a lightweight one-dimensional convolutional neural network (1D-CNN) to learn features from I/Q signal samples.
Workflow
1. Load I/Q samples from the RadioML 2016.10a dataset.
2. Select the modulation classes and SNR range required for an experiment.
3. Split the data into training and test sets using stratified sampling.
4. Train a compact 1D-CNN on the I/Q time series.
5. Evaluate classification performance and inspect per-class results.
6. Run inference through a Streamlit interface and display the predicted modulation class with its confidence score.
Computing platform
The laptop is the computing platform used to run the Python environment, dataset preprocessing, model training/inference, and Streamlit interface. No ESP32 or OLED hardware is included in this repository description. The laptop's exact processor, RAM, and GPU configuration should be added only after verification.
Target modulation classes
The project description currently identifies BPSK, QPSK, and 16-QAM (QAM16) as the target classes. The training script allows the class list to be changed if your experiment uses a different subset supported by the dataset.
Repository structure
AMC_RadioML/
├── app.py                     # Streamlit inference interface
├── train.py                   # Model training entry point
├── evaluate.py                # Evaluation on a selected dataset
├── requirements.txt
├── .gitignore
├── README.md
├── PROJECT_DETAILS.md
├── src/
│   └── amc/
│       ├── __init__.py
│       ├── data.py             # RadioML pickle loading and preprocessing
│       └── model.py            # Lightweight 1D-CNN architecture
├── checkpoints/               # Store trained weights locally (not committed)
└── reports/                   # Store genuine plots and evaluation reports
Dataset
This project is designed for RadioML 2016.10a. The dataset is not bundled with this repository. Obtain it from the dataset's original distribution/source and follow its applicable terms. Place the pickle file in a local data/ directory, for example:
data/RML2016.10a_dict.pkl
Do not commit large dataset files to GitHub. The loader expects the commonly used dictionary format where each key is (modulation_name, SNR) and each value contains I/Q samples shaped (number_of_samples, 2, 128).
Setup
Python 3.10 or later is recommended.
git clone https://github.com/jhonny596/automatic-modulation-classification.git
cd automatic-modulation-classification
python -m venv .venv
Activate the environment:

Windows PowerShell
.venv\Scripts\Activate.ps1
macOS/Linux
source .venv/bin/activate
Install dependencies:
pip install -r requirements.txt
Train the model
Run from the repository root. The command below trains on BPSK, QPSK, and QAM16 across all available SNR values:
python train.py --data data/RML2016.10a_dict.pkl --classes BPSK,QPSK,QAM16 --epochs 15
For a quick smoke test, limit the number of samples per modulation/SNR group:
python train.py --data data/RML2016.10a_dict.pkl --classes BPSK,QPSK,QAM16 --max-per-class-snr 100 --epochs 2
The checkpoint is written to checkpoints/amc_1dcnn.pt. Checkpoints are ignored by Git by default; add a small, intentionally shareable model artifact only after checking its size and licensing.
Evaluate
python evaluate.py --data data/RML2016.10a_dict.pkl --checkpoint checkpoints/amc_1dcnn.pt
The evaluation script prints accuracy, a classification report, and a confusion matrix. Save actual outputs in reports/ only after running the experiment.
Run the Streamlit interface
streamlit run app.py
The interface accepts a NumPy .npy file containing one I/Q sample with shape (2, 128) or a batch with shape (N, 2, 128). It returns the predicted class and model confidence. Use samples with the same representation and preprocessing conventions as the training data.
Model architecture
The starter model is a compact 1D-CNN with convolution, batch-normalization, ReLU activation, downsampling, global average pooling, and a fully connected classification layer. It accepts tensors with shape (batch, 2, 128).
Results
No accuracy, F1-score, or confusion-matrix values are stated here yet. Add results only after running the final model on a clearly defined held-out test set. Report the dataset split, SNR conditions, selected classes, and random seed alongside the metrics.

Suggested result table:
Experiment	Classes	SNR range	Test accuracy	Macro F1
To be measured	BPSK, QPSK, QAM16	To be measured	—	—


Future improvements
- Compare model size, inference time, and accuracy against a larger CNN baseline.
- Evaluate performance separately across SNR levels.
- Add training curves and a confusion-matrix visualization.
- Measure laptop CPU/GPU inference latency and document the test environment.
- Validate the Streamlit interface with recorded I/Q samples.
Author
Mahur Gore
B.Tech. Electronics & Telecommunication Engineering
Bharati Vidyapeeth (Deemed to be University), Pune
GitHub: @jhonny596
