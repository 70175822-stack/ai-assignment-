# A2 data
The notebook downloads the data automatically with `ucimlrepo` (id 165):

```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
```
Offline fallback: download from https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength, save as `data/concrete.csv`
(8 input columns followed by the strength column, with a header row). Do not commit the data.
