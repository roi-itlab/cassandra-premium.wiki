# Идея
Хотим из плохих классификаторов сделать хороший

![](https://pp.userapi.com/c639322/v639322515/17b39/n_VplsRD10g.jpg)

Искать веса и параметры сложно, поэтому будем жадно добавлять слагаемые, каждое из которых будет пытаться устранять недостатки уже имеющегося классификатора.
# Градиентный бустинг деревьев
ensemble.GradientBoostingClassifier()
## Parameters:
loss - функция потерь {'deviance', 'exponential'} 
(default='deviance') 
'exponential' - для AdaBoost

learning_rate - некоторый дополнительный коэффициент для каждого слагаемого

n_estimators - количество слабых классификаторов (слагаемых)

max_depth,min_samples_split,min_samples_leaf,min_weight_fraction_leaf,max_leaf_nodes,min_impurity_split - всякие параметры деревьев

subsample (default=1.0) - можно брать и не всю выборку для каждого слабого классификатора

max_features - и не все признаки

## Что получилось
|sample_size|mean_fit_time|brier_score_loss|Profit (total)|
|-----------|-------------|----------------|--------------|
|25.000|1s|0.142927411352|0.064181568|
|125.000|7s|0.138573756207|0.06026154496|