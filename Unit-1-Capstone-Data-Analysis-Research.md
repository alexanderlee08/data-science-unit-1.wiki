# The Data Set

For this research I picked: https://www.kaggle.com/gabrio/board-games-dataset-exploratory-analysis which is a dataset of board games.  The data set was constructed with the question of finding what combination of aspects correlate with a highly rated board game.

A glance at the information available shows many detailed columns many of which are NAN.  There are 90400 entries and 81 columns.  Much of this data isn't going to be relevant to the study.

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

# Examining the Data

Based on the previous study, I decided to look into expansions.  I decide to not look at games with less than 5 ratings, and games that have a rating of 0.  I also want to compare the expansions with the game in question.  Since some games have multiple expansions, in those cases I decide to compare the mean of those expansions with the average stats of the original game.

The relevant columns will be the name of the game (detail.name), the average rating (stats.average), the difficulty/weight of the game (stats.averageweight), and the number of ratings (stats.usersrated).

Some questions to ask:

1. Do expansions do better than the original game?
2. What aspects make an expansion better or worse?

Presumably, the expansions will often rate worse than the original game.  Game makers will want to offer an expansion for popular games.  To continually entice resale, these game makers will be interested in making expansions that are popular if not more popular than the original game.

As weightier games are the variable that correlate with higher ratings, let's take a look at that aspect in particular.

3. Do weights play a role in the higher ratings of the expansions? 

To answer this question, we first need to compare the weights of the original with the weights of their expansion.  Since it makes no sense to compare the weights of expansions with an arbitrary original, we first need to match the mean of the expansions with the original and then see if there is any difference.  Since the two variables we are comparing are the weights and their rating we will do this comparison first with the rating and then with the weights.

### Note on this study:
Pairing the dataset down in this way will present us with only 9423 games to look at, about 10% of the original dataset.  While this is still more board games than any single human can be intimately familiar with, the results of this study will be skewed towards the kinds of board games that the kind of users of this website BoardGameGeek will favor.  As the website name suggests, these geeks may like board games that appeal to enthusiasts (such as games with extreme difficulty) which may have a different appeal than the causal board game player.

```python
import pandas as pd
import numpy as np
import seaborn as sns
from matplotlib import pyplot as plt
from scipy import stats

df = pd.read_csv('Google Drive/Python/BoardGames.csv')

#Here we filter out games that do not have expansions, games that have a rating of zero and games with less than 5 users rating it.
exp = df[(df['stats.usersrated'] > 5) & (df['stats.average'] != 0) & (df['attributes.boardgameexpansion'].notnull())]

#Here we create a column 'expan.mean' which contains the mean of the average ratings of the expansions.
exp['expan.mean'] = exp.groupby(['attributes.boardgameexpansion'])['stats.average'].transform(np.mean)

#Now we make a copy without NA of the expansion and originals after we store the difference in the original and expansion ratings.
exp_nomissing = exp
exp_nomissing['mean.dif'] = exp_nomissing['stats.average'] - exp_nomissing['expan.mean']
exp_nomissing = exp.dropna(subset = ['expan.mean', 'mean.dif', 'stats.average'])

#Creating the initial chart... for the ratings
fig, (ax0, ax1) = plt.subplots(ncols=2, figsize=(10, 5))

ax0.hist(exp_nomissing['stats.average'], 100, histtype='stepfilled', facecolor='b', alpha=0.25)
ax0.set(title='Comparison of Game and Expansion', xlabel='Average Rating', ylabel='Number of Ratings')
ax0.hist(exp_nomissing['expan.mean'], 100, histtype='stepfilled', facecolor='r', alpha=0.25)

ax1.hist(exp_nomissing['mean.dif'], 100, histtype='stepfilled', rwidth=0.8)
ax1.set(title='Difference between Original and Expansion', xlabel='Difference in Rating', ylabel='Number of Ratings')

fig.tight_layout()
plt.show()
```

The left chart compares the ratings of the originals with the expansions.  The right chart shows the distribution of the difference in rating between the original and the expansion. Since the difference is calculated from the original, ratings that are negative have expansions that rate higher than the original.  Ratings that are positive have originals that rate higher than the expansion.

![](https://github.com/alexanderlee08/data-science-unit-1/blob/master/unit1%20capstone_dif%20and%20comparisonv2.png)

This is interesting.  As seen on the left chart, the original and the expansions have about the same distribution and values as far as rating goes, which means that in general people who liked the original will probably like the expansion, although it may be slightly less.  The color for the originals also overlap the color for the expansion.  When we turn to the right chart, this overlap is visible as a slight skew in the distribution of their difference towards the right of zero.  We also see that there is a longer tail on the right of zero than left of zero.

How does this compare with difficulty?

From the kernel we are basing this study off, a correlation between weight and rating means that we would expect that the distribution of the weight be similar to the distribution we've already seen from the rating.

I reproduce the same code as above, except for the weight.  I first calculate the mean weight for the expansions and then the differences in the weight between the original and the expansion.  As with the rating, I create two new columns to store these values.  The code below is for the charts which are created in the same configuration as above.  The left chart shows the overlap of the expansion and original weights.  The right chart shows the distribution of their difference in weights.

```python
fig, (ax0, ax1) = plt.subplots(ncols=2, figsize=(10, 5))

ax0.hist(exp_nomissing['stats.averageweight'], 100, histtype='stepfilled', facecolor='b', alpha=0.25, label = 'Original Average Weight')
ax0.set(title='Comparison of Game and Expansion', xlabel='Average Weights', ylabel='Number at each Weight')
ax0.hist(exp_nomissing['expan.weight'], 100, histtype='stepfilled', facecolor='r', alpha=0.25, label='Expansion Average Weight')
ax0.legend(loc='upper left', shadow=True)

ax1.hist(exp_nomissing['mean.dif'], 100, histtype='stepfilled', rwidth=0.8)
ax1.set(title='Difference between Original and Expansion Weights', xlabel='Difference in Weights', ylabel='Number at each Weight')

fig.tight_layout()
plt.show()
```

![](https://github.com/alexanderlee08/data-science-unit-1/blob/master/uni1%20capstone_diff%20weight%20and%20comparison%20v3.png)

What we see here is really interesting but also expected.  We see that there are many originals that exceed their expansions in terms of difficulty.  But in general most of the expansions are more difficult than their original.  yet when it comes to the difference in weight, we have the same distribution but not the same tail.

Since the difference in rating has to do with how much better the original is to the expansions, it's no surprise that there are many originals that are rated far above the expansions.  Both right charts appear to have a greater volume to the right of zero.  Taking another look, we can compare the difference in mean weight with the difference in mean rating.  

I would expect to see that a skew towards the positives, showing that there are more originals that have a higher rating and a higher weight than expansions with a higher rating and a higher weight.  (Again, the expansion values exceeding the original will be negative.)

```python
bpdata = [exp_nomissing['mean.weight.dif'], exp_nomissing['mean.dif']]

mpl_fig = plt.figure()
ax = mpl_fig.add_subplot(111)

ax.boxplot(bpdata)
ax.set(title = 'Comparison of mean weight vs mean ratings', xlabel = 'Difference as Original Minus Expansion(s)', ylabel = 'Mean Differences')
plt.xticks([1, 2], ['Mean Weight', 'Mean Rating'])
```

![](https://github.com/alexanderlee08/data-science-unit-1/blob/master/unit1%20capstone_boxplot%20mean%20weight%20vs%20mean%20difference.png)

Since the difference is the original from the expansions, negative numbers mean that the expansions are rated higher.  From the original study, we might assume that the negative numbers on both boxplots correlate with the same members.  But we do not know.  We need another chart to see if the negative numbers belong to the same members.

We can plot them in a scatter chart to see their relationship.

```python
plot = sns.jointplot(x='mean.weight.dif', y='mean.dif', data=exp_nomissing, kind='reg',
                  joint_kws={'line_kws':{'color':'cyan'}}) 
plt.ylabel('Mean Rating')
plt.xlabel('Mean Weight')
plt.axhline(y=exp_nomissing['mean.dif'].mean(), linewidth=2, color='k')
plt.axhline(y=exp_nomissing['mean.dif'].mean() - exp_nomissing['mean.dif'].std(ddof=1), linewidth=1, color='k', ls='--')
plt.axhline(y=exp_nomissing['mean.dif'].mean() + exp_nomissing['mean.dif'].std(ddof=1), linewidth=1, color='k', ls='--')
plt.axvline(x=exp_nomissing['mean.weight.dif'].mean(), linewidth=2, color='k')
plt.axvline(x=exp_nomissing['mean.weight.dif'].mean() - exp_nomissing['mean.weight.dif'].std(ddof=1), linewidth=1, color='k', ls='--')
plt.axvline(x=exp_nomissing['mean.weight.dif'].mean() + exp_nomissing['mean.weight.dif'].std(ddof=1), linewidth=1, color='k', ls='--')
plt.title('Scatter Plot of the difference of Mean Rating vs the difference of Mean Weight', y=1.24)
plt.show()
```

![](https://github.com/alexanderlee08/data-science-unit-1/blob/master/unit1%20capstone_scatter%20dif%20weight%20and%20mean%20v2.png)

I add the mean and the standard deviations for both rating and weight so we can see the distribution.  Of course, there are many more higher rated and harder originals than expansions, but it appears that the expansions that are rated higher are also harder.  They are the same members.  

From the pearsonr results, we see that there is a weak correlation between weights and ratings between originals and their expansions but this correlation is significant as attested by the very low p value.  

I also add in cyan a regression line so show the correlation between difficulty and rating.  It is a positive correlation as rating and weight are directly proportional. 

Now we should test this hypothesis.

# The Experiment

To test this hypothesis we can take a series of existing games and their expansions that are rated close to the same difficulty and rating.  We can change the difficulty of the expansion to make it easier, harder and keep it the same.  For the test, we should have players who have not played the game or its expansion assigned by experience to play one of the three versions. Players who have not played many of this kind of game should be paired against players who are equally inexperienced.  Players that are moderately experienced should be paired with players who are also moderately experienced.  Players who are very experienced should be paired with players who are very experienced.  This way, stronger players will not ruin the game for weaker players.

We should also evenly distribute the players by experience among the three levels of difficulties so that there are very experienced players playing all three levels of difficulty, moderately experienced players playing all three levels of difficulty and inexperienced players playing all three levels of difficulty.

We can then have them play the game without the expansion, rate it and then play the game with the expansion and then rate the expansion.

Doing this even spread actually goes beyond the dataset because the dataset does not contain information about the experience levels of the players rating the games and their expansions.  But assuming that the players rating games on BoardGameGeeks is evenly distributed, we should see the same directly proportional results:

We would expect to see that the harder version of the expansion is rated higher than the easier version with the easier expansion rated lower than the normal expansion.  The ratings should follow the scatter plot and the regression line.

As an additional thought, we have also not examined if there is a correlation between types of games (dice vs cards vs fantasy), their weights and ratings.  Since this dataset is for all types, given time and funding it may be advisable to find a variety of board games to test this hypothesis out on, to see if it is universal since this dataset was run for over 9000 board games.

If the hypothesis bears fruit, when designing expansions, game makers should always make the expansion harder than the existing game, since that suggests that harder games are more enjoyable and provide more opportunity for improving re-playability for a board game.