## Correlation matrix with lower triangular only, red into blue (color blind friendly)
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
