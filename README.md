# Shipment segmentation with PCA and K-means

Two groups of shipments averaged the same volume, 0.17 m³, yet one travelled nearly three times as far as the other. A third group stood out for its size.

I used 1,000 LogiTrans shipments to see which patterns emerged without using complaint labels or customer IDs. After standardising the numerical variables and encoding the categorical ones, I reduced 36 features to five principal components. Together they retained 73.36% of the variance.

![The three shipment groups projected onto the first two principal components, with red crosses marking their centres](figures/clusters.png)

## Why three groups?

I compared K-means solutions from two to eight clusters. Two clusters scored slightly higher on silhouette (0.3036 versus 0.3006). I kept three because the extra group made it possible to distinguish the 101 larger shipments from the two groups of smaller ones.

| Group | Shipments | Mean distance | Mean weight | Mean volume |
| --- | ---: | ---: | ---: | ---: |
| Small, long routes | 411 | 724 km | 10.1 kg | 0.17 m³ |
| Small, short routes | 488 | 253 km | 8.8 kg | 0.17 m³ |
| Large, intermediate routes | 101 | 442 km | 35.8 kg | 0.81 m³ |

The plot shows the first two components. K-means used all five, so shipments that appear close together here can still fall into different groups.

[View the notebook](shipment_segmentation.ipynb) · [Download the report (.doc)](shipment_segmentation.doc)

To rerun the analysis in [Google Colab](https://colab.research.google.com/github/laurefisika/shipment-segmentation/blob/main/shipment_segmentation.ipynb), upload `datos_envios_logitrans.csv` when prompted. The course dataset is not included. The plots and tables are saved in the notebook.
