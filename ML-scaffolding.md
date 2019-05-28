Toy dataset 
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

ROC curve 
```
def plot_roc(data, label):
    fpr, tpr, thresholds = roc_curve(data['Observed'], data['Predicted'])
    plt.plot(fpr, tpr, label=label)

    plt.xlim([-0.05, 1.05])
    plt.ylim([-0.05, 1.05])
    plt.xlabel('False Positive Rate')
    plt.ylabel('True Positive Rate')
    plt.title('Full population receiver operating characteristic (not what we see)')
    plt.legend(loc="lower right")
    
```

