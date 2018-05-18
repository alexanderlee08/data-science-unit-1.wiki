I had to first change the encoding to 'latin'.  I then took the non-digit symbols out of the money column.

To clean the journal titles I sorted them alphabetically, and then tried to find duplicate names.  Below is the code I used to suss out the top five journals.

```python
plt.figure(figsize=(10, 5))

pnas = df[df['Journal title'] == 'proceedings of the national academy of sciences']
pnas['cost'] = pnas.cost.astype(float)
pnas_cost = pnas[pnas['cost'] < 9900]['cost']
pnas_std = np.std(pnas_cost, axis=0)
pnas_mean = np.mean(pnas_cost)
pnas_median = np.median(pnas_cost)

plt.subplot(2, 2, 1)
plt.xlim(0, 3000)
plt.ylim(0, 20)
plt.hist(pnas_cost, bins=5, color='red') 
plt.axvline(x=pnas_mean, color='b')
plt.axvline(x=(pnas_median), color='g')
plt.axvline(x=(pnas_mean + pnas_std), color='b', linestyle='--')
plt.axvline(x=(pnas_mean - pnas_std), color='b', linestyle='--')

ni = df[df['Journal title'] == 'neuroimage']
ni['cost'] = ni.cost.astype(float)
ni_cost = ni['cost']
ni_std = np.std(ni_cost, axis=0)
ni_mean = np.mean(ni_cost)
ni_median = np.median(ni_cost)

plt.subplot(2, 2, 2)
plt.xlim(0, 2700)
plt.ylim(0, 20)
plt.hist(ni_cost, bins=5, color='red') 
plt.axvline(x=ni_mean, color='b')
plt.axvline(x=(ni_median), color='g')
plt.axvline(x=(ni_mean + ni_std), color='b', linestyle='--')
plt.axvline(x=(ni_mean - ni_std), color='b', linestyle='--')

nar = df[df['Journal title'] == 'nucleic acids research']
nar['cost'] = nar.cost.astype(float)
nar_cost = nar['cost']
nar_std = np.std(nar_cost, axis=0)
nar_mean = np.mean(nar_cost)
nar_median = np.median(nar_cost)

plt.subplot(2, 2, 3)
plt.xlim(0, 2700)
plt.ylim(0, 20)
plt.hist(nar_cost, bins=5, color='red') 
plt.axvline(x=nar_mean, color='b')
plt.axvline(x=(nar_median), color='g')
plt.axvline(x=(nar_mean + nar_std), color='b', linestyle='--')
plt.axvline(x=(nar_mean - nar_std), color='b', linestyle='--')

aids = df[df['Journal title'] == 'aids']
aids['cost'] = aids.cost.astype(float)
aids_cost = aids['cost']
aids_std = np.std(aids_cost, axis=0)
aids_mean = np.mean(aids_cost)
aids_median = np.median(aids_cost)

plt.subplot(2, 2, 4)
plt.xlim(0, 2700)
plt.ylim(0, 20)
plt.hist(aids_cost, bins=5, color='red') 
plt.axvline(x=aids_mean, color='b')
plt.axvline(x=(aids_median), color='g')
plt.axvline(x=(aids_mean + aids_std), color='b', linestyle='--')
plt.axvline(x=(aids_mean - aids_std), color='b', linestyle='--')

plt.show()

plos_one = df[df['Journal title'] == 'plos one']
plos_one['cost'] = plos_one.cost.astype(float)
plos_one_cost = plos_one[plos_one['cost'] < 25000]['cost']
plos_one_std = np.std(plos_one_cost, axis=0)
plos_one_mean = np.mean(plos_one_cost)
plos_one_mean = np.mean(plos_one_cost)
plos_one_median = np.median(plos_one_cost)

plt.subplot(1, 1, 1)
plt.xlim(0, 2700)
plt.hist(plos_one_cost, bins=5, color='red') 
plt.axvline(x=plos_one_mean, color='b')
plt.axvline(x=(plos_one_median), color='g')
plt.axvline(x=(plos_one_mean + plos_one_std), color='b', linestyle='--')
plt.axvline(x=(plos_one_mean - plos_one_std), color='b', linestyle='--')
plt.show()
```
The bottom two histograms show a valley where the mean is.  For these the median is a better determiner of the average.  This may be due to the economics, new management or a change in the the cost of doing research.

![](https://github.com/alexanderlee08/data-science-unit-1/blob/master/4_histv5.png)

I separated this histogram because its scale is wildly different, in part, due to the significantly larger number of publications.  If I compared this histogram with all the other histograms then the other histograms would barely register.  For this publication, it seems that as an institute, it is able to maintain a stable price, where the mean and median are fairly close to one another.  This publication also has the largest amount of discarded data with values in the 100,000s.

![](https://github.com/alexanderlee08/data-science-unit-1/blob/master/plos_histv2.png)

I suppose for the challenge, we might be able to calculate the price per subject area by identifying keywords of the subject area and filtering the dataset by those keywords.  Since I only cleaned enough to do the assignment for the top 5 journals I am not going to do the challenge.