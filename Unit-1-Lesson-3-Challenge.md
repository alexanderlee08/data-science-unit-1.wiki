I had to first change the encoding to 'latin'.  I then took the non-digit symbols out of the money column.

To clean the journal titles I sorted them alphabetically, and then tried to find duplicate names.  Below is the code I used to suss out the top five journals.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
get_ipython().run_line_magic('matplotlib', 'inline')

iter_csv = pd.read_csv('Google Drive/Python/WELLCOME_APCspend2013_forThinkful.csv', chunksize=1000, encoding='latin1')
df = pd.concat([chunk for chunk in iter_csv])

def ismoney(x):
    if (str(x).isdigit() or (x == '.')):
        return x

df['cost'] = df['COST (£) charged to Wellcome (inc VAT when charged)'].apply(lambda x: ''.join(list(filter(ismoney, str(x)))))
```

This is the series of str_replace statements I used to clean the journal titles.

```python
df['Journal title'] = df['Journal title'].str.lower()
df['Journal title'] = df['Journal title'].str.strip()
df['Journal title'] = df['Journal title'].str.replace('journal of', '')
df['Journal title'] = df['Journal title'].str.replace('aids uk', 'aids')
df['Journal title'] = df['Journal title'].str.replace('aids journal', 'aids')
df['Journal title'] = df['Journal title'].str.replace('acquired immune deficiency syndromes', 'aids')
df['Journal title'] = df['Journal title'].str.replace('acs chemical biology', 'aids')
df['Journal title'] = df['Journal title'].str.replace('med chem', 'medicinal chemistry')
df['Journal title'] = df['Journal title'].str.replace('biological chemistry', 'acs chemical biology')
df['Journal title'] = df['Journal title'].str.replace('&', 'and')
df['Journal title'] = df['Journal title'].str.replace('autism and development disorders', 'autism and developmental disorders')
df['Journal title'] = df['Journal title'].str.replace('biol chem.', 'biol chemistry')
df['Journal title'] = df['Journal title'].str.replace('cell sci.', 'cell science')
df['Journal title'] = df['Journal title'].str.replace('medicinal chemistry.', 'medicinal chemistry')
df['Journal title'] = df['Journal title'].str.replace('  ', ' ')
df['Journal title'] = df['Journal title'].str.replace('the  aids', 'aids')
df['Journal title'] = df['Journal title'].str.replace('neurolmage', 'neuroimage')
df['Journal title'] = df['Journal title'].str.replace('nucleic acid research', 'nucleic acids research')
df['Journal title'] = df['Journal title'].str.replace('plosone', 'plos one')
df['Journal title'] = df['Journal title'].str.replace('pnas', 'proceedings of the national academy of sciences')
df['Journal title'] = df['Journal title'].str.replace('proc natl acad sci u s a.', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas (pnas)', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas of the united states of america', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas of the usa', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas usa', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas \(pnas of the united states of america', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas (pnas)', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas pnas\)', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas \(pnas', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('pnas\)', 'pnas')
df['Journal title'] = df['Journal title'].str.replace('plos 1', 'plos one')
df['Journal title'] = df['Journal title'].str.replace('acs chemical biology', 'acs chemical biology')
df['Journal title'] = df['Journal title'].str.replace('the acs chemical biology', 'acs chemical biology')
df['Journal title'] = df['Journal title'].str.replace('proceedings of the national academy of sciences of the united states of america', 'proceedings of the national academy of sciences')
df['Journal title'] = df['Journal title'].str.replace('proceedings of the national academy of sciences \(proceedings of the national academy of sciences of the united states of america', 'proceedings of the national academy of sciences')
df['Journal title'] = df['Journal title'].str.replace('proceddings of the national academy of sciences of usa', 'proceedings of the national academy of sciences')
df['Journal title'] = df['Journal title'].str.replace('acquired immune deficiency syndroms \(jaids\)', 'aids')
```

To find the top 5 journals I used this statement:

```python
df['Journal title'].value_counts()

#result:
plos one                                                                                                                        207
aids                                                                                                                             75
proceedings of the national academy of sciences                                                                                  33
neuroimage                                                                                                                       31
nucleic acids research                                                                                                           29
```