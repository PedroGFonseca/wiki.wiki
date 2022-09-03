### Pretty trees: 
```
from matplotlib.pylab import rcParams
rcParams['figure.figsize'] = 80, 20
tree.plot_tree(dt, filled=True, feature_names=X.columns, class_names=['False', 'True'], proportion=True);
```

### Toy dataset 
```
import pandas as pd
import numpy as np
def generate_data(corr=0.85, size=1000):
    np.random.seed(5)
    xx = np.array([0, 1])
    yy = np.array([0, 1])
    means = [xx.mean(), yy.mean()]
    stds = [xx.std() / 3, yy.std() / 3]
    covs = [[stds[0]**2 , stds[0]*stds[1]*corr],
    [stds[0]*stds[1]*corr, stds[1]**2]]
    m = np.random.multivariate_normal(means, covs, size).T
    predicted = pd.Series(m[0])
    predicted.loc[predicted < 0] = 0
    predicted.loc[predicted > 1] = 1
    observed = m[1].round()
    data = pd.DataFrame({'Predicted': predicted,
    'Observed': observed})
    return data
```

### ROC curve 
```
def plot_roc(predicted, observed, label=False):
    fpr, tpr, thresholds = roc_curve(observed, predicted)
    plt.plot(fpr, tpr, label=label)

    plt.xlim([-0.05, 1.05])
    plt.ylim([-0.05, 1.05])
    plt.xlabel('False Positive Rate')
    plt.ylabel('True Positive Rate')
    plt.title('ROC curve')
    plt.legend(loc="lower right")
    
```

### Correlation matrix with lower triangular only, red into blue (color blind friendly)
```
import numpy as np 
import seaborn as sns 
from matplotlib import pyplot as plt 

cor_mat = data.corr()

lower_triangle_mask = np.triu(np.ones(cor_mat.shape)).astype(np.bool)

# Now mask the correlation matrix, keeping only the lower triangle 
cor_mat_lower = cor_mat.mask(lower_triangle_mask)

plt.figure(figsize = (12,8)) # <-- just sets the figure size 

sns.heatmap(cor_mat_lower, 
            annot=True,     # <-- write the numbers on the squares
            cmap='RdBu_r'); # <-- use a "red into blue, reversed" colormap 

```

Adding grey lines and rotating x ticks 

```
plt.figure(figsize = (14, 14)) # <-- just sets the figure size 

sns.heatmap(higher_corrs, 
            annot=True,     # <-- write the numbers on the squares
            cmap='RdBu_r',
            linewidths=1, 
           linecolor='#ededed')

plt.xticks(rotation=75) 
plt.show()
```

