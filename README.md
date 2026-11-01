# EEE2313 Equipment Classification

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/clang-usq/eee2313-classification/blob/main/ENP2313_Equipment_Classification%20%282%29.ipynb)

This notebook supports both Google Colab and local Jupyter environments such as VS Code. Run the cells from top to bottom; it detects the environment and selects the appropriate dataset upload and Plotly display behaviour.

All 5 members are collaborators and can make code changes to Github source. Use Github to make code changes to main branch and then reopen via the link above.

## Settings

Adjust these in the settings cell near the top of the notebook, then run that cell to apply your changes.

| Setting | Default | Purpose |
| --- | --- | --- |
| `VERBOSE_OUTPUT` | `True` | Shows outputs in the terminal under each cell. Set to `False` for less output |
| `TRAINING_ALLOCATION` | `0.7` | Allocates approximately 70% of each class's photos to training. |
| `VALIDATION_ALLOCATION` | `TRAINING_ALLOCATION + 0.15` | The first 70% is training and the next 15% is validation. |
| `TESTING_ALLOCATION` | `1 - VALIDATION_ALLOCATION` | This is the remaining 15% for testing. The split currently assigns the remaining photos directly, so this variable is for information only. |
| `LEARNING_RATE` | `0.001` |  The scale of the optimiser updates to the final layer weights and biases. |
| `EPOCH_COUNTS` | `10` | Number of complete passes through the training dataset in the loop |
| `SAVE_REQUIRED` | `False` | Set to `True` to save the trained model weights and class names when the final save cell runs. |

## Running in Google Colab

1. Click **Open in Colab** and connect to a runtime. 
2. Upload the dataset ZIP named "equipment.zip" to the runtime's working folder, or let the dataset cell run to be prompted to upload by the kernel (slower).

## Running locally in Jupyter / VS Code

1. Install Pytorch on local PC to run the model on your PC hardware through VSC. This only has to be done once. https://pytorch.org/get-started/locally/ will tell you how, eg. run "%pip install torch torchvision" on pc terminal or in a cell in notebook to install pytorch for running on CPU. Restart kernel after if required.
2. In the notebook, select kernel (IE Latest version of python).
3. Upload the dataset ZIP named "equipment.zip" to the runtime's working folder, or let the dataset cell run to be prompted to upload by the kernel (slower).
4. Run the cells from the beginning.

Place the dataset ZIP in the notebook's current working directory, or set `LOCAL_DATASET_ZIP` in the settings cell to its path. The default is `equipment.zip`. If using a relative path, it is resolved from the notebook's current working directory.

## Dataset format

Use one ZIP file with each equipment class in its own folder and the photos inside those class folders. The folder names become the class labels. Run the cells from the beginning after providing the ZIP.

## Saving changes

To save notebook edits back to this repository, use the local Git repository and standard Git pull/push workflow. The dataset ZIP is not included in the repository; upload it to each runtime or keep it in your local working folder.
