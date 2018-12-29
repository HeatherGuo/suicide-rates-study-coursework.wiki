Step
---

1. Transform the other dataset as [country, year, [data type]]
2. Join the dataset with suicide rate by command merge
3. iterate the merged dataset, calculate cor, p-value and create a new dataframe save correlation data
4. Now you have correlation data, tell some story

Real Case
---

### Smoking data

* Data Source: [Global Smoking Prevalence and Cigarette Consumption 1980-2012](http://ghdx.healthdata.org/record/global-smoking-prevalence-and-cigarette-consumption-1980-2012)

### Collect & Clean dataset

1. Read csv file as dataframe
```python=
pd_smoke_prevalence = 
    pd.read_csv("IHME_GLOBAL_TOBACCO_PREVALENCE_1980_2012_BOTH_SEXES.csv")
```

2. Review the data, find some pattern 

```python=
pd_smoke_prevalence.head(20)
```

![](https://i.imgur.com/hMc1Izr.png)

OK, I found yearly data is listed horizontally and I want Age-standardized data for a country, what should I do?

3. Create a new dataframe to save processed data

```python=
pd_smoke_prevalence_process = 
    pd.DataFrame(columns=['country', 'year', 'smoke_prevalence'])
```

4. Write some loop read the horizontal data and put into new dataframe

```python=
for index, row in pd_smoke_prevalence[pd_smoke_prevalence['Age'] == 'Age-standardized'].iterrows():
    for year in range(1980, 2013):
        pd_smoke_prevalence_process = pd_smoke_prevalence_process.append({"country":row['Country'], "year":year, "smoke_prevalence":row['Smoking Prevalence (%) '+str(year)]}, ignore_index=True)
```

5. Remember to save the new frame as a csv file

```python=
pd_smoke_prevalence_process.to_csv("Smoke_prevalence.csv")
```

If your dataset is not clean, you may have to do some data cleaning


#### Merge dataset with suicide rate

1. Before you merge data, you may have to cast data type for year column

```python=
pd_smoke_prevalence_process['year'] = pd_smoke_prevalence_process['year'].astype(pd_adjusted_suicide_rate['year'].dtype)
```

:::info
If you want to join two dataset, the joining column must be the same type
:::

2. Merge data into a new dataframe, use inner join

```python=
df_merge_suicide_smoke_prevalece = pd.merge(pd_adjusted_suicide_rate, pd_smoke_prevalence_process, left_on=['country', 'year'], right_on=['country', 'year'], how='inner')
```

The `df_merge_suicide_smoke_prevalece` is merged data

3. Use scipy pearsonr and calcuate cor,p for each country and save it to a new dataframe

```python=
from scipy.stats.stats import pearsonr

pd_suicide_rate_suicide_smoke_cor = pd.DataFrame(columns=['country', 'cor', 'p'])



for country in df_merge_suicide_smoke_prevalece.country.unique():    
    suicide_rate_list = df_merge_suicide_smoke_prevalece[df_merge_suicide_smoke_prevalece['country'] == country]['suicide_rate']
    smoke_prevalence_list = df_merge_suicide_smoke_prevalece[df_merge_suicide_smoke_prevalece['country'] == country]['smoke_prevalence']
    cor, p = pearsonr(smoke_prevalence_list, suicide_rate_list)
    print("Country: %s, cor:%f, p:%f"%(country, cor, p))
    pd_suicide_rate_suicide_smoke_cor = pd_suicide_rate_suicide_smoke_cor.append({'country': country, 'cor': cor, 'p': p}, ignore_index=True)

```

4. Remember save you data

```python=
pd_suicide_rate_suicide_smoke_cor.to_csv("pd_suicide_rate_suicide_smoke_cor.csv")
```

5. Now you can the correlation data and find some interesting thing

Show strong positive correlation
```python=
pd_suicide_rate_suicide_smoke_cor[(pd_suicide_rate_suicide_smoke_cor.p < 0.05) & (pd_suicide_rate_suicide_smoke_cor.cor > 0.7)]
```
![](https://i.imgur.com/CxbtzZN.png)

Show strong negative correlation
```python=
pd_suicide_rate_suicide_smoke_cor[(pd_suicide_rate_suicide_smoke_cor.p < 0.05) & (pd_suicide_rate_suicide_smoke_cor.cor < -0.7)]
```
![](https://i.imgur.com/22voJ1S.png)