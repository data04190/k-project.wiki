<br>

## 1. 필요한 패키지 설치

- backtrader 설치
```pyhon
!pip install backtrader
```
- backtesting 설치
```python
!pip install backtesting
```
- deap 설치
```python
!pip install deap
```
- talib 설치하기
```python
#talib 설치
!wget -q http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz 2>&1 > /dev/null
!tar xvzf ta-lib-0.4.0-src.tar.gz 2>&1 > /dev/null

import os

os.chdir('ta-lib')  

!./configure --prefix=/usr 2>&1 > /dev/null
!make 2>&1 > /dev/null
!make install 2>&1 > /dev/null

os.chdir('../')

!pip install TA-Lib 2>&1 > /dev/null
```
<br>

## 2. 필요한 라이브러리 불러오기
```python
import re
import sys
import json
import time
import talib
import pickle
import random
import logging
import os.path
import numpy as np
import pandas as pd
import seaborn as sns
from tqdm import trange
import backtrader as bt
from google.colab import drive
import matplotlib.pyplot as plt
from backtesting import Strategy
from backtesting import Backtest
import backtrader.feeds as btfeeds
from IPython.display import display, Image
from datetime import datetime, date, timedelta
from deap import base, creator, tools, algorithms
```

## 3. Backtrader Strategy 설정



