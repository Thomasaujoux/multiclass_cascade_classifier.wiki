# Commands: use cases

You can use your commands anywhere in your command line.

This documentation is intended for those who want to use the commands.

## Disclaimer !

You will need to generate and install the package by following [these instructions](Package-Generation).

## Commands

| Command | File | Function |
| -------- | -------- | --------------------------------------------------------------------------|
| Split | split.py | Split the dataset into a training set and a test set. |
| Train | train.py | Train a model. |
| Test | test.py | Test a model. |
| Predict | predict.py | Test a model. |

### Split

#### Function

Split a dataset into a training set and a test set at random using the *sklearn.model_selection.train_test_split* 

#### Options

| Option | Type | Default | Optional | Definition |
| ----------------- | --------- | ----------------- | -------- | ------------------------------------------------------------------------------ |
| `data_file_path` | String |  | No | Path to file containing data to be partitioned |
| `train_file` | String | *train_split.csv* | No | Path to the file where the training set data will be saved |
| `test_file` | String | *train_split.csv* | No | Path to the file where the test set data will be saved |
| `test_size` | Int | 20 | No | Size of test set (as % of initial data set) |

#### Call

```bash
python split.py
```

Here the console should ask the user to enter the various options. Simply press *Enter* if you want to keep the default values (where possible).

They can also be entered directly on the command line.

```bash
py split.py --data_file_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/data/merged_final.csv" --train_file "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/train_test/train_split.csv" --test_file "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/train_test/test_split.csv" --test_size 20
```
classifier-split --data_file_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/data/merged_final.csv" --train_file "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/train_test/train_split.csv" --test_file "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/train_test/test_split.csv" --test_size 20

py split.py --data_file_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/auchan/data/merged_final.csv" --train_file "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/auchan/train_test/train_split.csv" --test_file "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/auchan/train_test/test_split.csv" --test_size 20

## Train

#### Function

Train a model.

- Train a sector classifier on the entire dataset;
- Partition the dataset according to sectors: 
- For each partition (sector), train a family classifier;
- Save these classifiers as *joblib* files.

The training may or may not include the selection of hyperparameters using cross-validation.

#### Options

| Option | Type | Default | Optional | Definition |
| ------------------------- | -------------- | ----------------- | -------- | ----------------------------------------------- |
| `train_set_path` | String | | No | Path to the file containing the test set |
|`models_folder` | String | | No | Path to the folder where the classifiers will be saved as *joblib* files |
|`hyper_sector` | String | *None* | Yes | Path to the *yaml* file containing the hyperparameters to be used in the sector classification |
| `hyper_family_per_sector` | Int | *None* | Yes | Path to *yaml* file containing hyperparameters (sorted by sector) to be used in the family classification |
| `--force` | Flag (Boolean) | False | Yes | When a *yaml* file containing the hyperparameters for family classifications is filled in, one or more sectors may be missing. In this case, and if this flag appears in the command, the algorithm will launch the selection of hyperparameters by cross-validation for the sectors concerned.|

When the `hyper_sector` and `hyper_family_per_sector` files are filled in, the algorithm does not select the corresponding hyperparameters (except in the case of `--force`).

#### Call

```bash
python train.py
```

Here the console should ask the user to enter the various options. Simply press *Enter* if you want to keep the default values (where possible).

They can also be entered directly on the command line.

```bash
py train.py --train_set_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/train_test/train_split.csv" --models_folder "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/models/" --force
```

py train.py --train_set_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/auchan/train_test/train_split.csv" --models_folder "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/auchan/models/" --force

As this command has options that are not required, it is also possible to leave certain hyperparameters blank:

```bash
python train.py --train_set_path "../data/train_split.csv" --models_folder "../data/models_folder/" --hyper_sector "../data/hyper_sector.yaml"
```

## Test

#### Function

Test a model.

- Predict the product sectors in the dataset;
- Partition the dataset according to the predicted sectors: 
- For each partition (sector), predict one (or more) families;
- Save the predictions in a csv file;
- Generate metrics to assess the model's performance.

#### Options

| Option | Type | Default | Optional | Definition |
| ------------------------- | -------------- | ----------------- | -------- | --------------------------------------------------------------- |
| `test_set_path` | String | | No | Path to the file containing the test set |
|`models_folder` | String | | No | Path to the folder where the classifiers are saved as *joblib* files |
|`stats_folder` | String | | No | Path to the folder where the statistics will be saved |
| `n_families` | Integer | 5 | No | Number of families to predict. |
| `--force` |Flag (Boolean) | False | Yes | Sometimes the database contains products belonging to sectors that have not been taken into account in the training (because they are not present). In this case, if this flag does not appear in the command, the algorithm stops.|

#### Call

```bash
python test.py
```
Here the console should ask the user to enter the various options. Simply press *Enter* if you want to keep the default values (where possible).

You can also enter them directly on the command line.

```bash
py test.py --test_set_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/train_test/test_split.csv" --models_folder "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/models/" --metrics_folder "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/metrics/" --n_families 5 --force
```

## Predict

#### Function

Test a model.

- Predict the product sectors in the dataset;
- Partition the dataset according to the predicted sectors: 
- For each partition (sector), predict one (or more) families;
- Save predictions in a csv file.

| Option | Type | Default | Optional | Definition |
| ------------------------- | -------------- | ----------------- | -------- | --------------------------------------------------------------- |
| `prediction_set_path` | String | | No | Path to file containing test set |
|`models_folder` | String | | No | Path to the folder where the classifiers are saved as *joblib* files |
|`predicted_set_path` | String | | No | Path to the folder where the statistics will be saved. |
| `n_families` | Integer | 5 | No | Number of families to predict. |

#### Appel

```bash
python predict.py
```
Here the console should ask the user to enter the various options. Simply press *Enter* if you want to keep the default values (where possible).

You can also enter them directly on the command line.

```bash
py predict.py --prediction_set_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/train_test/test_split.csv" --models_folder "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/models/" --predicted_set_path "C:/Users/Thomas Aujoux/Documents/GitHub/multiclass_cascade_classifier/examples/predict_out/predictions.csv" --n_families 2
```