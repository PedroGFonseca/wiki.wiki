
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