## Pretty trees: 
```
from matplotlib.pylab import rcParams
rcParams['figure.figsize'] = 80, 20
tree.plot_tree(dt, filled=True, feature_names=X.columns, class_names=['False', 'True'], proportion=True);
```