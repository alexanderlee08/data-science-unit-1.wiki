For this research I picked: https://www.kaggle.com/gabrio/board-games-dataset-exploratory-analysis which is a dataset of boardgames.  The data set was constructed with the question of finding what combination of aspects correlate with a highly rated boardgame.

A glance at the information available shows many detailed columns many of which are NAN.

```python
RangeIndex: 90400 entries, 0 to 90399
Data columns (total 81 columns):
row_names                                   90400 non-null int64
game.id                                     90400 non-null int64
game.type                                   90400 non-null object
details.description                         90373 non-null object
details.image                               83508 non-null object
details.maxplayers                          90397 non-null float64
details.maxplaytime                         90397 non-null float64
details.minage                              90397 non-null float64
details.minplayers                          90397 non-null float64
details.minplaytime                         90397 non-null float64
details.name                                90400 non-null object
details.playingtime                         90397 non-null float64
details.thumbnail                           83508 non-null object
details.yearpublished                       90397 non-null float64
attributes.boardgameartist                  34665 non-null object
attributes.boardgamecategory                88869 non-null object
attributes.boardgamecompilation             2295 non-null object
attributes.boardgamedesigner                78517 non-null object
attributes.boardgameexpansion               17787 non-null object
attributes.boardgamefamily                  50168 non-null object
attributes.boardgameimplementation          4688 non-null object
attributes.boardgameintegration             1284 non-null object
attributes.boardgamemechanic                75163 non-null object
attributes.boardgamepublisher               90305 non-null object
attributes.total                            90400 non-null float64
stats.average                               90400 non-null float64
stats.averageweight                         90400 non-null float64
stats.bayesaverage                          90400 non-null float64
stats.family.abstracts.bayesaverage         897 non-null float64
stats.family.abstracts.pos                  858 non-null float64
stats.family.cgs.bayesaverage               342 non-null float64
stats.family.cgs.pos                        264 non-null float64
stats.family.childrensgames.bayesaverage    679 non-null float64
stats.family.childrensgames.pos             670 non-null float64
stats.family.familygames.bayesaverage       1712 non-null float64
stats.family.familygames.pos                1558 non-null float64
stats.family.partygames.bayesaverage        476 non-null float64
stats.family.partygames.pos                 436 non-null float64
stats.family.strategygames.bayesaverage     2002 non-null float64
stats.family.strategygames.pos              1631 non-null float64
stats.family.thematic.bayesaverage          1127 non-null float64
stats.family.thematic.pos                   870 non-null float64
stats.family.wargames.bayesaverage          3036 non-null float64
stats.family.wargames.pos                   2530 non-null float64
stats.median                                90400 non-null float64
stats.numcomments                           90400 non-null float64
stats.numweights                            90400 non-null float64
stats.owned                                 90400 non-null float64
stats.stddev                                90400 non-null float64
stats.subtype.boardgame.bayesaverage        18064 non-null float64
stats.subtype.boardgame.pos                 13693 non-null float64
stats.trading                               90400 non-null float64
stats.usersrated                            90400 non-null float64
stats.wanting                               90400 non-null float64
stats.wishing                               90400 non-null float64
polls.language_dependence                   20728 non-null object
polls.suggested_numplayers.1                17478 non-null object
polls.suggested_numplayers.10               866 non-null object
polls.suggested_numplayers.2                20381 non-null object
polls.suggested_numplayers.3                14809 non-null object
polls.suggested_numplayers.4                15102 non-null object
polls.suggested_numplayers.5                8522 non-null object
polls.suggested_numplayers.6                5984 non-null object
polls.suggested_numplayers.7                2264 non-null object
polls.suggested_numplayers.8                1982 non-null object
polls.suggested_numplayers.9                920 non-null object
polls.suggested_numplayers.Over             16175 non-null object
polls.suggested_playerage                   18205 non-null float64
attributes.t.links.concat.2....             65 non-null object
stats.family.amiga.bayesaverage             1 non-null float64
stats.family.amiga.pos                      1 non-null float64
stats.family.arcade.bayesaverage            1 non-null float64
stats.family.arcade.pos                     1 non-null float64
stats.family.atarist.bayesaverage           1 non-null float64
stats.family.atarist.pos                    1 non-null float64
stats.family.commodore64.bayesaverage       1 non-null float64
stats.family.commodore64.pos                1 non-null float64
stats.subtype.rpgitem.bayesaverage          4 non-null float64
stats.subtype.rpgitem.pos                   2 non-null float64
stats.subtype.videogame.bayesaverage        1 non-null float64
stats.subtype.videogame.pos                 1 non-null float64
```

There were previous examinations of the data, one of which was done fairly well to discover that highly rated games tend to be harder games.  This may be because harder games allow more opportunity to dive more deeply into the complexities of solving those games.  The study I am referencing can be found here: https://www.kaggle.com/gabrio/board-games-dataset-exploratory-analysis/notebook.  One of the limitations of this study is that it does not consider expansions.

I study I decided to look into expansions.  I decide to not look at games with less than 5 ratings, and games that have a rating of 0.  I also want to compare the expansions with the game in question.  Since some games have multiple expansions, in those cases I decide to compare the mean of those expansions with the average stats of the original game.

Some questions to ask:

1. Do expansions do better than the original game?
2. What aspects make an expansion better or worse?

Presumably, the expansions will do worse than the original game.  Since weights are the variable that make the original games better, let's take a look at that aspect in particular.

3. Do weights play a role in the higher ratings of the expansions? 

```python
import pandas as pd
import numpy as np
import seaborn as sns
from matplotlib import pyplot as plt
from scipy import stats

df = pd.read_csv('Google Drive/Python/BoardGames.csv')

#Here we filter out games that do not have expansions.
exp = df[df['attributes.boardgameexpansion'].notnull()]

#This first line establishes the column, since iloc doesn't seem to allow adding new columns.
exp.ix[0, 'expan.mean'] = float(0.0)
for x in range(0, len(exp)):
    if ((exp.iloc[x]['stats.average'] != 0) & (exp.iloc[x]['stats.usersrated'] > 5)):
        #here I add the expansion mean to the relevant game.
        exp.iloc[x, exp.columns.get_loc('expan.mean')] = float(df[df['details.name'].isin(exp.iloc[x]['attributes.boardgameexpansion'].split(','))]['stats.average'].mean())

#Now we make a copy without NA of the expansion and originals, with columns for the expansion weights, the expansions rating and the differences between the two measures.
exp_nomissing = exp
exp_nomissing['mean.dif'] = exp_nomissing.apply(lambda x: float(x['stats.average']) - float(x['expan.mean']), axis=1)
exp_nomissing['mean.weight.dif'] = exp_nomissing.apply(lambda x: float(x['stats.averageweight']) - float(x['expan.weight']), axis=1)
exp_nomissing = exp.dropna(subset = ['expan.mean', 'mean.dif', 'stats.average'])

#Creating the initial chart...
fig, (ax0, ax1) = plt.subplots(ncols=2, figsize=(10, 5))

ax0.hist(exp_nomissing['stats.average'], 100, histtype='stepfilled', facecolor='b', alpha=0.25)
ax0.set(title='Comparison of Game and Expansion', xlabel='Average Rating', ylabel='Number of Ratings')
ax0.hist(exp_nomissing['expan.mean'], 100, histtype='stepfilled', facecolor='r', alpha=0.25)

ax1.hist(exp_nomissing['mean.dif'], 100, histtype='stepfilled', rwidth=0.8)
ax1.set(title='Difference between Original and Expansion', xlabel='Difference in Rating', ylabel='Number of Ratings')

fig.tight_layout()
plt.show()
```
![](https://github.com/alexanderlee08/data-science-unit-1/blob/master/unit1%20capstone_dif%20and%20comparisonv2.png)

This is interesting.  It appears that the original and the expansion have about the same distribution and values, with a slight skew towards the right -- after all, the trend would be to make an expansion for popular games?

