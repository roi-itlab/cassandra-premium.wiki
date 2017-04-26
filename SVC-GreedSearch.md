# SVC
Основная идея метода — перевод исходных векторов в пространство более высокой размерности и поиск разделяющей гиперплоскости с максимальным зазором в этом пространстве. Две параллельных гиперплоскости строятся по обеим сторонам гиперплоскости, разделяющей классы. Разделяющей гиперплоскостью будет гиперплоскость, максимизирующая расстояние до двух параллельных гиперплоскостей. Алгоритм работает в предположении, что чем больше разница или расстояние между этими параллельными гиперплоскостями, тем меньше будет средняя ошибка классификатора.
***

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/20/SVM_margins.svg/220px-SVM_margins.svg.png)
__Оптимальная разделяющая гиперплоскость для метода опорных векторов, построенная на точках из двух классов. Ближайшие к параллельным гиперплоскостям точки называются опорными векторами__
***
# Параметры
## код для генерации
<pre>
    C_array = np.logspace(-2, 2, num=3)
    gamma_array = np.logspace(-3, 2, num=3)
    svc = SVC(kernel='rbf')
    grid = GridSearchCV(svc, param_grid={'C': C_array, 'gamma': gamma_array}, scoring='neg_log_loss')
    grid.fit(X_train, y_train)
</pre>
<table>
<tr> 
    <td>gamma</td>
    <td>C</td> 
    <td>degree</td> 
    <td>kernel</td> 
</tr>
<tr> 
    <td>0.00719685673001</td>
    <td>10.0</td>
    <td>2</td> 
    <td>'rbf'</td> 
</tr>
 
</table>

# Результат работы
<table>
<tr> 
    <td>**Method**</td>
    <td>50k_time</td> 
    <td>250k_time</td> 
    <td>1. Profit</td> 
    <td>2. Profit</td> 
    <td>brier_score</td> 
    <td>log_loss</td> 
</tr>
<tr> 
    <td>knn</td>
    <td>~60s</td>
    <td>~600s</td> 
    <td></td> 
    <td></td> 
</tr>
<tr> 
    <td>SVC</td> 
    <td>~90s</td>
    <td>3600s</td>
    <td>''</td> 
</tr>
 
</table>
KNN
Isotonic:
	Brier: 0.1437
	Profit: -0.0021

1. Profit:  0.101833324905 , deals:  0.6328
2: Profit:  -0.0112311679195 , deals:  0.3672
log_loss:  0.451587485258
SVC
Isotonic:
	Brier: 0.1473
	Profit: -0.0026
  

avg / total       0.78      0.80      0.76    125000

1. Profit:  0.0803543701573 , deals:  0.734088
2: Profit:  -0.0094341958648 , deals:  0.265912
log_loss:  0.485006359091