# Pattern Recognition and Machine Learning

A two-person coursework project from the 2025–2026 Pattern Recognition and Machine Learning course. We implemented density estimators and a binary k-nearest neighbors classifier with NumPy, then compared scikit-learn models for a five-class classification problem with 224 features.

## Project files

| File | Contents |
| --- | --- |
| [Probability density and nearest neighbors](src/probability-density-and-nearest-neighbors.ipynb) | **Part A** estimates class-wise Gaussian means and covariances by maximum likelihood. **Part B** compares hypercube and Gaussian Parzen kernels and selects bandwidths by minimizing squared error against a known density. **Part C** implements Euclidean-distance k-NN and visualizes its decision boundary. |
| [Multiclass classifier selection](src/multiclass-classifier-selection.ipynb) | **Part D** compares classifiers, uses confusion matrices and learning curves to inspect errors and overfitting, and tunes an SVM pipeline with PCA. |
| [Project presentation](docs/project-presentation.pdf) | Slides covering the methods and results for Parts A–D. |

## Selected results

| Task | Result | Evaluation |
| --- | --- | --- |
| Part C · Binary k-NN | **74% accuracy** at **k = 11** | The same 50 labeled examples were used to compare all 30 values of k, so this is the best observed accuracy on the set used for selection. |
| Part D · Multiclass classification | **0.8485 macro-F1** and **84.96% accuracy** | Mean scores from five-fold stratified cross-validation during model selection. The final pipeline uses standard scaling, PCA with 30 components, and an RBF SVM. |

The Part D notebook refits the selected pipeline on all 8,743 labeled examples and saves predictions for the 6,955 unlabeled examples in `labels26.npy`.

## Run the notebooks

Open the relevant notebook in **Google Colab** and run the cells in order. Both notebooks use Python 3, NumPy, and Matplotlib. Part D also uses pandas and scikit-learn.

The course-provided CSVs are required for a full rerun and are kept outside this repository. If you have access to the files, upload them when the notebook prompts you. Use the filenames below so the existing cells can find them.

| Part | Required CSVs | Contents |
| --- | --- | --- |
| A | `dataset1.csv` | 300 two-feature samples across three labeled classes |
| B | `dataset2.csv` | 200 one-dimensional samples for density estimation |
| C | `dataset3.csv`, `testset.csv` | 50 labeled samples per file for training and evaluation, respectively |
| D | `datasetTV.csv`, `datasetTest.csv` | 8,743 labeled samples for training and validation, and 6,955 unlabeled samples for prediction |

## Contributors

- Katerina Almpani
- Dimitris Psarras
