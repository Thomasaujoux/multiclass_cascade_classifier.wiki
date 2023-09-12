# Package: use cases

Some examples can be found in the *examples* folder. This page explains their contents.

This page is for anyone who wants to use the package in their own code.

## Partitioning (split)

```python
from multiclass_cascade_classifier import split
```

#### Function

This is where the user wishes to partition their dataset into a training set and a test set.

#### Arguments

```python
data_file_path = "../data/oqali_product_02-14-2022.csv"
train_file = "../data/train_split.csv"
test_file = "../data/test_split.csv"
test_size = 20 # Default value
```

- `data_file_path` is the path to the file containing the raw data.
- `train_file` is the path to the file where the training set will be saved.
- `test_file` is the path to the file where the test set will be saved.
- `test_size` is the size of the test set (in %).

#### Execution

```python
split(data_file_path, train_file, test_file, int(test_size)/100)
```

## Training

```python
from multiclass_cascade_classifier import train
```

#### Function

These are cases where the user wishes to train the algorithm on a training/data set.

### Case 1: selection of all hyperparameters

#### Function

The algorithm will :
- select the best-performing hyperparameters in the sector classification ;
- train an initialised classifier with these hyperparameters;
- partition the game into sectors;
- for each sector, select the best-performing hyperparameters in the classification by family;
- for each sector, train a classifier initialised with these hyperparameters;
- save all these classifiers as *joblib* files;
- save the selected hyperparameters in two *yaml* files.

#### Arguments

```python
train_csv = "../data/train_split.csv" file
models_folder = "../data/test/models_folder/"
```

- `train_csv` is the path to the file containing the training set.
- `models_folder` is the path to the folder where the *joblib* and *yaml* files will be saved.

Note that if the *models_folder* folder does not exist, it will be created and if it is empty, the files it contains will be deleted.

#### Execution

```python
train(train_csv, models_folder)
```

### Case 2: No hyperparameter selection

#### Function

The algorithm will :
- load the hyperparameters for classification by sector from a *yaml* file;
- train a classifier initialised with these hyperparameters;
- partition the game into sectors;
- for each sector, load the hyperparameters for classification by family from a *yaml* file;
- for each sector, train a classifier initialised with these hyperparameters;
- if some sectors have not been entered in the *yaml* file: stop the algorithm or select the hyperparameters for that sector;
- save all these classifiers as *joblib* files;
- save the selected hyperparameters in two *yaml* files.

#### Arguments

```python
train_csv = "../data/train_split.csv"
models_folder = "../data/models_folder/"
yaml_sector_in = "../data/hyper-sector.yaml"
yaml_families_in = "../data/hyper-family.yaml"
```

- `train_csv` is the path to the file containing the training set.
- `models_folder` is the path to the folder where the *joblib* and *yaml* files will be saved.
- `yaml_sector_in` is the path to the *yaml* file containing the hyperparameters to be used when training the sector classifier.
- `yaml_families_in` is the path to the *yaml* file containing the hyperparameters to be used when training the family classifiers.

Once again, it should be noted that if the *models_folder* does not exist, it will be created and if it is empty, the files it contains will be deleted.

### Case 3: Partial selection of hyperparameters

It is also possible to : 

- provide a file for the hyperparameters of the sector classifier and not for those of the family classifiers -> select the hyperparameters for the family classifiers only.
- not provide a file for the hyperparameters of the sector classifier and do so for those of the family classifiers -> select hyperparameters for the sector classifier only.

## Test

```python
from multiclass_cascade_classifier import test
```

#### Function

This is where the user wants to test the classifiers they have previously trained on a test set. The algorithm will generate statistics: 

- the confusion matrix for classification by sector ;
- for each sector, the confusion matrix for classification by family;
- the classification ratio for classification by sector ;
- for each sector, the classification ratio for classification by family;
- the dataset with : 
    - the predicted sector,
    - the probability corresponding to this predicted sector,
    - a TRUE/FALSE comparison with the actual sector for this predicted sector,
    - the predicted families,
    - the probabilities corresponding to these predicted families,
    - a TRUE/FALSE comparison with the actual family for these predicted families.

#### Arguments

```python
csv_test_in = "../data/test_split.csv"
models_folder = "../data/models_folder/"
metrics_folder = "../data/metrics_folder/"
N_max = 5
```

- `csv_test_in` is the path to the file containing the training set.
- `models_folder` is the path to the folder where the *joblib* files are saved.
- `metrics_folder` is the path to the folder where the generated statistics will be saved.
- `N_max` is the number of families to predict for each product.

Note that if the *metrics_folder* folder does not exist, it will be created and if it is empty, the files it contains will be deleted.

#### Execution

```python
test(csv_test_in, models_folder, metrics_folder, N_max)
```

## Prediction

```python
from multiclass_cascade_classifier import predict
```

#### Function

This is where the user wants to predict the sectors and families in a prediction game. The algorithm will generate a file containing :
- the product (id, description),
- the predicted sector
- the probability corresponding to this predicted sector
- the predicted families,
- the probabilities corresponding to these predicted families.


#### Arguments

```python
csv_predict_in = "../data/test_split.csv"
models_folder = "../data/models_folder/"
csv_predict_out = "../data/predictions.csv"
N_max = 5
```

- `csv_predict_in` is the path to the file containing the training set.
- `models_folder` is the path to the folder where the *joblib* files are saved.
- `csv_predict_out` is the path to the file where the generated predictions will be saved.
- `N_max` is the number of families to predict for each product.

#### Execution

```python
predict(csv_predict_in, models_folder, csv_predict_out, N_max)
```