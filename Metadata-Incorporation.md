## Problem

Different counties have different demographic distributions and geo-spatial properties. Therefore spread of infection varies a lot based on the size of the county, population density, population age, industries, etc. In order to effectively incorporate this into the model we need leverage the following factors:
- [ ] Age (mean or median)
- [ ] Population density 
- [ ] Male to female ratio 
- [ ] Core industries 
- [ ] Transportation methods 
- [ ] Average income
- [ ] Racial makeup (specifically precent black, hispanic, non-white, etc)
- [ ] Number of store/shops/bars ([bars very important](https://www.cnn.com/2020/06/30/health/fauci-stop-going-to-bars-trnd/index.html))
- [ ] Road networks and city layout.

### Relevant tickets 
- [ ] [Collect demographic data](https://github.com/CoronaWhy/task-ts/issues/44)
- [ ] [Add flow forecast module for meta-data embedders]()
- [ ] [Add flow forecast parameter to specify meta-model fusion]()
- [ ] [Run experiments with auto-encoder meta-data](https://github.com/CoronaWhy/task-ts/issues/66)

### Relevant Meetings 
[Discussion with Kriti and Isaac](https://drive.google.com/file/d/1GoR5e97BSLZc7PJI47tC3zhxZXZAmHKY/view?usp=sharing) 

[Discussion on general call]()
## Data-sources 

Some of the data can be found on Kaggle datasets other data we will have to build scrapers to the official Census website. Secondly, its not clear yet where we can find data on other countries (i.e. Western Europe, Canada, etc). Acquiring geospatial data poses another issue. One idea is to use a high-resolution satellite image of the county and feed it into a CNN model where it would learn to extract good features.  

- [Population and demographic data](https://www.kaggle.com/ringhilterra17/enrichednytimescovid19?select=us_county_pop_and_shps.csv)
- [Geospatial data](https://developers.google.com/maps/documentation/staticmaps/)

## Generating an embedding

| Method  | Pros  | Cons |
|---|---|---|
| Supervised learning task  |    <li> Learned representations likely have actual association with infection rates. </li> | <li> Most likely the model architecture will not generalize to other forecasting tasks. </li> |
| Raw model  | <li> No need to pre-train model </li>  <li> Embeddings would directly relate to forecasting </li>   | <li>Might be hard for model to learn good county level features from general forecasts noise</li> |  |
| Unsupervised methods  | <li>Generalizable to any task</li> <li> No labels or supervised task required </li>  | <li> Not COVID specific </li>    | 

### Dummy supervised task 

One setup is to train a model on a dummy supervised task then use the resulting intermediate representation. With this method we could train a model to predict the total number of new cases thirty days after the first case. This could for instance give the model an effective representation of how meta attributes relate to the target county. There are many types of these "dummy" supervised tasks we could explore for instance also:

- Predicting average number of new cases per day (for first three months)
- Predicting total cases after two months. 
- Predicting total hospitalizations after 30 days.
- Using some multitask combination of the above methods to form a better spread representation.




### Unsupervised approaches 

**Autoencoders** 

Auto-encoders are potentially very useful for forming a representation of high-dimensional data. Below is an example of an auto-encoder architecture we are currently testing. In this case the embedding 

<img src="https://raw.githubusercontent.com/CoronaWhy/task-ts/master/images/base_autoencoder.png" alt="Basic auto encoder for meta-data" width=350px height=390px>

### Using raw features and fine-tuning 

Another option is to simply create an embedding model and train it with the rest of the model. For this we still have a separate model we just train it end-to-end with the rest of the model. 

## Preliminary evaluation of embeddings

### Cosine similarity 

One method of eval. Here we look at the most similar counties based on cosine values. The intuition is that the embeddings should show demographically close counties with high scores and distant counties with poor ones.

### Clustering

We can also cluster based on the embeddings. In theory similar counties should form distinct sub-clusters. 

### Classification task

We can also create a classification to classify the total number of cases and test on that.


## Incorporating embedding 

Once we have the embedding we need to find an effective way to fuse it with the temporal data. There are multiple ways to fuse representations.

### Vanilla Concatenation 

One simple method of adding the embedding to the model is vector concatenation. 

###

### 