# EEE2313 Equipment Classification

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/clang-usq/eee2313-classification/blob/main/ENP2313_Equipment_Classification%20%282%29.ipynb)

Click **Open in Colab** to open the equipment classification notebook, then connect to a runtime to run it.

<<<<<<< HEAD
To save notebook edits back to this repository use GitHub local repo and standard push pull

Images and ZIP uploads are to be uploaded when using the notebook
=======
All 5 members are collaborators and can make code changes to Github source. Use Github to make code changes to main branch and then reopen via the link above.

## Settings

Adjust these in the settings cell near the top of the notebook, then run that cell to apply your changes.

| Setting | Default | 
| --- | --- | --- |
| `VERBOSE_OUTPUT` | `True` | Shows outputs in the terminal under each cell. Set to `False` for less output |
| `TRAINING_ALLOCATION` | `0.7` | Allocates approximately 70% of each class's photos to training. |
| `VALIDATION_ALLOCATION` | `TRAINING_ALLOCATION + 0.15` | The first 70% is training and the next 15% is validation. |
| `TESTING_ALLOCATION` | `1 - VALIDATION_ALLOCATION` | This is the remaining 15% for testing. The split currently assigns the remaining photos directly, so this variable is for information only. |
| `LEARNING_RATE` | `0.001` |  The scale of the optimiser updates to the final layer weights and biases. |
| `EPOCH_COUNTS` | `10` | Number of complete passes through the training dataset in the loop |
| `SAVE_REQUIRED` | `False` | Set to `True` to save the trained model weights and class names when the final save cell runs. |

## Running the model

Run the cells from the beginning. 
Choose either options for loading dataset Options use a single zip folder, with each subfolder classified as a class with the photos directly inside each class folder. The folder names become the class labels.

### Option 1: Drop the zip into colabs main terminal

1. Must name the dataset ZIP `equipment.zip`. Open the **Files** tab on the left and drag the zip into the current working folder. Wait for the upload to finish before proceed. This method is much faster than using the uplaod for some reason.
2. The notebook detects that `equipment.zip` is already present and skips the file chooserfor `Option 2` below.

Keep only the intended ZIP in that folder: the current code checks for `equipment.zip`, then searches the folder for `.zip` files and uses the last one it finds.

### Option 2: Upload through the notebook

1. Start with no `equipment.zip` in the working folder.
2. Run the notebook and it uses `colab_files.upload()` to opens a file chooser below the cell.
3. Select one dataset zip and wait for the upload to finish - This takes a few minutes (up to 7 minutes) with 100MB or so of photos.
>>>>>>> dev
