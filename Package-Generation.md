# Package generation

## Preamble

You can see in the *Commands* folder that the commands files include this line :

```python
from Skeleton import split, train, test, predict
```


## Presentation

| Module | Goal                                                  |
| -------------------------- | -------------------------------------------------------- |
Skeleton.py | Skeleton functions (same arguments as commands) | Scripts.py | Scripts functions (called by skeleton functions) | Scripts.py
| Scripts.py | Scripts functions (called by skeleton functions) |
| Variables.py | Variables |
| ClassifierHelper.py | Loading & saving classifiers | DataFrameNormalizer.py
| PreProcessing.py | Before the preprocessing of the dataset | 
| DataFrameNormalizer.py | Preprocessing the dataset | 
DataHelper.py | DataHelper.py | Loading and saving data | DataTrainer.py
| DataTrainer.py | Data training | DataPredicter.py
| DataPredicter.py | Prediction of sectors and families |
| DataVectorizer.py | Vectorisation of the data set | HyperSelector.py
| HyperSelector.py | Loading, selecting and saving hyperparameters | FeaturesManipulator.py
| FeaturesManipulator.py | DataFrame manipulation | LogJournal.py
| LogJournal.py | Writing and saving logs | MetricsGenerator.py
| MetricsGenerator.py | Generation of metrics/statistics | VariablesChecker.py
| VariablesChecker.py | Verification of user arguments |