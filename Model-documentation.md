# Documentation - Model

## Architecture

    ├── LICENSE
    ├── README.md
    ├── datas
    │   ├── interim        <- Pre-processed data
    │   ├── processed      <- Vectorised data, ready to use
    │   ├── raw            <- Original raw data
    │   └── out
    │       ├── clf        <- Classification ratio and confusion matrices
    │       └── predicted  <- Predicted data
    │
    ├── models             <- Trained models
    │
    ├── notebooks          <- Notebooks Jupyter
    │       
    ├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
    │   └── figures        <- Generated graphics and figures
    │
    ├── requirements.txt   <- Required libraries
    │
    ├── setup.py           <- makes project pip installable (pip install -e .) so
    │					src can be imported
    └── src                <- Code source du projet
        ├── __init__.py    <- Makes src a Python module
        │
        ├── data           <- Scripts for downloading and pre-processing data
        │   ├── split.py
        │   └── make_dataset.py
        │
        ├── features       <- Scripts for vectorising data
        │   ├── build_features.py
        │   └── build_features_split.py
        │
        ├── models         <- Scripts for training and using models
        │   ├── train_model.py
        │   ├── predict_model.py
        │   ├── train _cascade.py
        │   ├── predict_cascade.py
        │   ├── train_cascade_proba_multi.py
        │   └── predict_cascade_proba_multi.py
        │
        ├── visualization  <- Scripts for analysing results
        │   ├── visualize.py
        │   ├── visualize_cascade.py
        │   └── ctfidf.py
        │── utils          <- The modules used by the model
        │   ├── CSVModule.py
        │   ├── ctfidf.py
        │   ├── DataChargement.py
        │   ├── DataFrameNormalizer.py
        │   ├── DataSauvegarde.py
        │   ├── ExcelModule.py
        │   ├── LogJournal.py
        │   ├── TrainPredictModule.py
        │   └── VectorizationModule.py
        └── variable.py    <- Contains general variables

## Variables

#### variables.py
A file initializes variables that can be used by the entire file:

* the names of the database fields
    * `columns`: all the fields the model needs (sector, family, brand, label, etc.).
    * `id_sector`: the column corresponding to the sector of the products.
    * `id_family`: the column corresponding to the family of products.
    * `product_id`: the column corresponding to the product id.
    * `columns_group_pre`: the fields corresponding to help for the group by operation.
    * `columns_ingredient_pre`: the fields corresponding to the product ingredients.
    * `columns_text_pre`: the product text fields (`sales_name`, `libel`, `libel_precision`) which will be pre-processed.
    * `columns_X`: the fields corresponding to the product description.
    * `columns_text`: the product text fields (`sales_name`, `libel`, `libel_precision`) which will be pre-processed.
    * `columns_binary` : the binary fields of the product (`id_mode_conservation`).
    * `columns_frozen`: the frozen fields (`id_marque`) which contain the words spared by pre-processing when they appear in the text fields, this field won't be use in the latest version.

* Paths to file folders in the source code
    * `raw_folder`: to the raw data folder.
    * `interim_folder`: to the pre-processed data folder.
    * `processed_folder` : to the vectorised data folder.
    * `predicted_folder` : to the predicted data folder.
    * `split_folder` : to the train/test partitioning statistics folder (no longer used).
    * `clf_folder` : to the classification reports folder.
    * `models_folder`: to the folder where trained models are stored.
    * `logs_folder`: folder where logs are stored.

* The file base
    * `product_raw`: name of the file containing the raw data.
    * `product_interim`: name of the file containing the raw data.
    * `produit_processed` file.
    * `models_file`.
    * `clf_file`.
    * `model_logs_file`: file that keeps track of logs.
    * `model_cascade_logs_file`.

#### Parameter variables

At the start of each file, variables are initialised whose purpose will be to be transformed into parameters when the library is developed.

* Data management
    * `path_chargement` and `file_chargement`: path to the data to be loaded.
    * `path_backup` and `file_backup`: path to the data to be backed up.
    * `path_model` and `file_model_famille`: path to models.
    * `product_frac`: if you wish to work on a restricted portion of the dataset (by default, 1).
* Pre-processing management
    * `no_preprocessing`: `True` if no preprocessing, `False` otherwise.
    * `digit`: `True` if digits are removed, `False` otherwise.
* Vectorisation management:
    * `tfidf`: `True` if vectorisation via tf-idf, `False` otherwise (no longer used).
* Algorithm management
    * `sector`: True if training and predicting sectors, False otherwise.
    * `classifier_type`: several types of classifier have been tested, this variable allows you to switch from one to another without any problem.

## Utils
The utils folder contains nine modules.

* *CSVModule.py* whose functions manage the conversion of *.csv* files into `pandas.DataFrame` and vice versa
*DataChargement.py*, whose functions manage the loading of data depending on whether it is raw, pre-processed or vectorised data.
*DataFrameNormalizer.py* which contains a class for pre-processing the data supplied to it in the form of a `pandas.DataFrame`.
* *ExcelModule.py* whose functions manage the passage of data contained in `pandas.DataFrame` into *.xslx* files
* *LogJournal.py* containing a class for saving logs
* *TrainPredictModule.py* with functions for training, prediction, etc.
* *VectorizationModule.py* whose functions manage vectorisation

## Execution

### Pre-processing (*data* folder)

#### split.py
The algorithm performs a train/test partitioning on the raw data (path: `path_load + file_load`). It saves two files *train_split.csv* and *test_split.csv*.

Modules used: 
* *DataChargement.py*
* *CSVModule.py*

#### make_dataset.py
The algorithm retrieves the raw data (path: `path_chargement + file_chargement`) and pre-processes it. It then saves them (path: `path_save + file_save`).

Modules used: 
* *DataChargement.py*
*DataframeNormalizer.py*
* *CSVModule.py*

Methods/Objects used : 
* *pandas.DataFrame*
* *sklearn.preprocessing*
* *nltk.corpus.stopwords*
* *nltk.word_tokenize*
* *nltk.stem.WordNetLemmatizer*
* *nltk.stem.PorterStemmer*

### Vectorisation (*features* folder)

#### build_features.py
The algorithm retrieves the pre-processed data (path: `path_load + file_load`) and vectorises it. It then saves them (path: `path_save + file_save`).

Modules used: 
* *DataChargement.py*
* VectorizationModule.py*
* *CSVModule.py*

Methods/Objects used: 
* *pandas.DataFrame*
* *sklearn.feature_extraction.text.TfidfVectorizer*

#### build_features_split.py
Same process as the previous algorithm: it retrieves the pre-processed data (path: `path_load + file_load`) and vectorises it. It then saves them (path: `path_savegarde + file_savegarde`).

The difference is that it will take care to separate the data into a training set and a test set (the one determined via *split.py*). It will also ensure that the two vectorised sets contain the same number of *features* (words) by selecting the intersection.

Modules used: 
*DataChargement.py*
*VectorizationModule.py*
* *CSVModule.py*

Methods/Objects used: 
* *sklearn.feature_extraction.text.TfidfVectorizer*

### Model (*model* folder)

#### train_model.py

The algorithm retrieves the vectorised data (path: `path_chargement + file_chargement`) and trains a classifier (determined by the `classifier_type` variable) on the training set. It then saves the model using *joblib* (path: `path_model + file_model_family`).

Modules used: 
* *DataChargement.py*
* *TrainPredictModel.py*

Methods/Objects used : 
* *pandas.DataFrame*
* *joblib.dump*
* *sklearn.ensemble.RandomForestClassifier*
* *sklearn.ensemble.SVC*

#### predict_model.py

The algorithm retrieves the vectorised data (path: `path_load + file_load`) and the model (path: `path_model + file_model_family`). It then uses the model to predict the classes (family or sector) in the test set. It then derives statistics to evaluate performance: 
* Accuracy*
* Classification ratio (uncommented line)
    * Accuracy
    * Recall
    * F1-score

It notes the overall *accuracy* in the logs (path: `path_journal + file_journal`) and saves the classification report (path: `path_clf + file_clf`).

Modules used: 
* *DataChargement.py*
* *TrainPredictModel.py*
* *CSVModule.py*
* *LogJournal.py*

Methods/Objects used : 
* *pandas.DataFrame*
* *joblib.load*
* *sklearn.metric.accuracy_score*
* *sklearn.metrics.classification_report*

#### train_cascade.py

The algorithm retrieves the vectorised data (path: `path_load + file_load`) and partitions the training set into sectors. It initializes a classifier for each sector and uses cross-validation to find the best-performing parameters for predicting the product families in that sector. It then trains it with the selected parameters.

It saves : 
* all the classifiers via *joblib* (path: `path_model_famille + file_model_famille + index`)
* a *.csv* file associating a sector with an `index` (path `path_model + file_model`)

Modules used: 
* *CSVModule.py*
*DataChargement.py*
* *TrainPredictModel.py*

Methods/Objects used : 
* *pandas.DataFrame*
* *joblib.dump*
* *sklearn.ensemble.RandomForestClassifier*
* *sklearn.ensemble.SVC*
* *sklearn.model_selection.cross_val_score*

#### predict_cascade_model.py

The algorithm retrieves the vectorised data (path: `path_chargement + file_chargement`), the models (path: `path_model + file_model_famille + index`) using the file assigning an index per sector (path: `path_model + file_model`). It also retrieves the predicted sectors for each product in the test set using *train_model.py* and *predict_model.py*.

It partitions the test set according to the predicted sectors and, for the products in each sector, predicts the families using the corresponding classifier.

It then derives statistics to evaluate performance: 
* *Accuracy* total
* Accracy* for each sector
* Classification ratio for each sector
    * Accuracy
    * Recall
    * F1-score
* Confusion matrix for each sector

It notes the overall *accuracy* in the logs (path: `path_journal + file_journal`) and saves the classification reports (path: `path_clf + file_clf`). It also saves confusion matrices in an Excel file.

Modules used: 
*DataChargement.py*
* *TrainPredictModel.py*
*CSVModule.py*
* *ExcelModule.py*
* *LogJournal.py*

Methods/Objects used : 
* *pandas.DataFrame*
* *joblib.load*
* *sklearn.metric.accuracy_score*
* *sklearn.metrics.classification_report*
* *sklearn.metrics.confusion_matrix*
* *sklearn.metrics.confusionMatrixDisplay* (line to be expanded)

#### train_cascade_multi_proba.py

Same algorithm as for *train_cascade.py* except that the `probability` hyperparameter is True for SVMs.

Modules used: 
* *CSVModule.py*
*DataChargement.py*
* *TrainPredictModel.py*

Methods/Objects used : 
* *pandas.DataFrame*
* *joblib.dump*
* *sklearn.ensemble.RandomForestClassifier*
* *sklearn.ensemble.SVC*
* *sklearn.model_selection.cross_val_score*

#### predict_cascade_multi_proba.py

Same algorithm as for *train_cascade.py*. It retrieves the vectorised data (path: `path_chargement + file_chargement`), the models (path: `path_model + file_model_famille + index`) using the file assigning an index per sector (path: `path_model + file_model`). It also retrieves the predicted sectors for each product in the test set using *train_model.py* and *predict_model.py*.

It partitions the test set according to the predicted sectors and, for the products in each sector, predicts the families using the corresponding classifier. However, instead of only outputting the predicted family, it will retrieve the probability matrix which will indicate for each product and each family the probability that the product belongs to that family. It will then extract the `N_max` most likely families.

For each sector, he saves an Excel sheet with : 
* The products
* Their families
* The `N_max` most likely families and the associated probability.

Modules used: 
*DataChargement.py*
* *TrainPredictModel.py*
*CSVModule.py*
* *ExcelModule.py*
* *LogJournal.py*

Methods/Objects used : 
* *pandas.DataFrame*
* *joblib.load*

### Visualization (*visualization* folder)

#### visualize.py

There are a few functions implemented here: 
* *plot_rc_bar* which displays the evolution of the number of families/sector according to the f1-score from the classification report.
*bar_score_sector*, which displays the scores for each sector in a bar chart
* *bar_score_family* which displays the scores for each family in a bar chart


As it stands, running this file produces a confusion matrix for the simple classification (of sectors more specifically).

#### visualize_cascade.py

The algorithm produces statistics based on the cascade classifiers: 
* Type of classifier
* Selected hyperparameters

#### ctfidf.py

This file explores the concept of class-based tf-idf.

As it stands, it saves in a *.csv* file the ten most relevant/discriminating words for each family in its sector.
