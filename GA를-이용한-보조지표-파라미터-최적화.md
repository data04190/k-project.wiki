<br>

## 1. 필요한 패키지 설치

- backtrader 설치
```shell
!pip install backtrader
```
- backtesting 설치
```shell
!pip install backtesting
```
- deap 설치
```shell
!pip install deap
```
- talib 설치하기
```shell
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

- Golden Dead Cross
```Python
class SmaCross1(bt.Strategy):
  params = dict(
    pfast=50, # period for the fast moving average
    pslow=200 # period for the slow moving average 
    ) 
  
  def __init__(self):
    sma1 = bt.ind.SMA(period = self.p.pfast) # fast moving average 
    sma2 = bt.ind.SMA(period = self.p.pslow) # slow moving average 
    self.crossover = bt.ind.CrossOver(sma1, sma2) # crossover signal 

  def next(self): 
    if not self.position: # not in the market 
      if self.crossover > 0: # if fast crosses slow to the upside 
        close = self.data.close[0] # 종가 값 
          
        size = int(self.broker.getcash() / close) # 최대 구매 가능 개수 
        self.buy(size=size) # 매수 size = 구매 개수 설정 
    elif self.crossover < 0: # in the market & cross to the downside 
        self.close() # 매도
```
- RSI

```python
class RSI(bt.Strategy):
  params = dict(period=26)

  def __init__(self):
    self.rsi = bt.indicators.RSI(self.data.close, period=self.p.period)

  def next(self):    
    if not self.position:  #아직 주식을 사지 않았다면

      if self.rsi <30 :
        self.order = self.buy()

    elif self. rsi >70 :
      self.order = self.sell()
```
- ROC

```python
class ROC(bt.Strategy):
  params = dict(period=14)

  def __init__(self):
    self.roc = bt.indicators.ROC(self.data.close, period=self.p.period)

  def next(self):    
    if not self.position:  #아직 주식을 사지 않았다면

      if self.roc > 0:
        self.order = self.buy()

    elif self.roc < 0:
      self.order = self.sell()
```
- Moving Average Envelop

```python
class MAP(bt.Strategy):
  params = dict(period = 12, upperLimit = .07, lowerLimit = .07)

  def __init__(self):
    # self.sma = bt.ind.SMA(self.data.close, period = self.p.period) # fast moving average 
    self.sma = bt.ind.SMA(period = self.p.period)
    self.ul = self.sma + (self.p.upperLimit * self.sma)
    self.ll = self.sma + (self.p.lowerLimit * self.sma)

  def next(self): 
    if not self.position: # 아직 주식을 사지 않았다면
      if self.sma <= self.ll:
        close = self.data.close[0] # 종가 값             
        size = int(self.broker.getcash() / close) # 최대 구매 가능 개수 
        self.buy(size=size) # 매수 size = 구매 개수 설정 

    elif self.sma > self.ul:
        self.sell() # 매도lf.sell() # 매도
```
- Stochastic

```python
class StochasticSR(bt.Strategy):
    '''Trading strategy that utilizes the Stochastic Oscillator indicator for oversold/overbought entry points, 
    and previous support/resistance via Donchian Channels as well as a max loss in pips for risk levels.'''
    # parameters for Stochastic Oscillator and max loss in pips
    # Donchian Channels to determine previous support/resistance levels will use the given period as well
    # http://www.ta-guru.com/Book/TechnicalAnalysis/TechnicalIndicators/Stochastic.php5 for Stochastic Oscillator formula and description
    params = (('period', 14), ('pfast', 3), ('pslow', 3), ('upperLimit', 80), ('lowerLimit', 20), ('stop_pips', .002))

    def __init__(self):
        '''Initializes logger and variables required for the strategy implementation.'''
        # initialize logger for log function (set to critical to prevent any unwanted autologs, not using log objects because only care about logging one thing)
        for handler in logging.root.handlers[:]:
            logging.root.removeHandler(handler)

        logging.basicConfig(format='%(message)s', level=logging.CRITICAL, handlers=[
            logging.FileHandler("LOG.log"),
            logging.StreamHandler()
            ])

        self.order = None
        self.donchian_stop_price = None
        self.price = None
        self.stop_price = None
        self.stop_donchian = None

        self.stochastic = bt.indicators.Stochastic(self.data, period=self.params.period, period_dfast=self.params.pfast, period_dslow=self.params.pslow, 
        upperband=self.params.upperLimit, lowerband=self.params.lowerLimit)


    def next(self):
        '''Checks to see if Stochastic Oscillator, position, and order conditions meet the entry or exit conditions for the execution of buy and sell orders.'''
        if self.order:
            # if there is a pending order, don't do anything
            return
        if self.position.size == 0:
            # When stochastic crosses back below 80, enter short position.
            if self.stochastic.lines.percD[-1] >= 80 and self.stochastic.lines.percD[0] <= 80:
                # stop price at last support level in self.params.period periods
                self.donchian_stop_price = max(self.data.high.get(size=self.params.period))
                self.order = self.sell()
                # stop loss order for max loss of self.params.stop_pips pips
                self.stop_price = self.buy(exectype=bt.Order.Stop, price=self.data.close[0]+self.params.stop_pips, oco=self.stop_donchian)
                # stop loss order for donchian SR price level
                self.stop_donchian = self.buy(exectype=bt.Order.Stop, price=self.donchian_stop_price, oco=self.stop_price)
            # when stochastic crosses back above 20, enter long position.
            elif self.stochastic.lines.percD[-1] <= 20 and self.stochastic.lines.percD[0] >= 20:
                # stop price at last resistance level in self.params.period periods
                self.donchian_stop_price = min(self.data.low.get(size=self.params.period))
                self.order = self.buy()
                # stop loss order for max loss of self.params.stop_pips pips
                self.stop_price = self.sell(exectype=bt.Order.Stop, price=self.data.close[0]-self.params.stop_pips, oco=self.stop_donchian)
                # stop loss order for donchian SR price level
                self.stop_donchian = self.sell(exectype=bt.Order.Stop, price=self.donchian_stop_price, oco=self.stop_price) 
  
        if self.position.size > 0:
            # When stochastic is above 70, close out of long position
            if (self.stochastic.lines.percD[0] >= 70):
                self.close(oco=self.stop_price)
        if self.position.size < 0:
            # When stochastic is below 30, close out of short position
            if (self.stochastic.lines.percD[0] <= 30):
                self.close(oco=self.stop_price)
```
<br><br>
## 4. Backtest 데이터 가공

수집한 데이터를 <Table 2> 같은 데이터프레임의 형태로 변환 필요<br>

<img width="600" alt="image" src="https://user-images.githubusercontent.com/77683645/160953935-26deeea4-5987-4775-8651-746e82d299be.png"><br><br>

```python
  #시간순 재정렬
  df = df.sort_values(by=['TRD_DD'])
  df.reset_index(drop=True,inplace=True)
  df['TRD_DD'] = pd.to_datetime(df['TRD_DD']) #datetime변환

  #인풋 데이터 모양 맞춰주기(backtest에 들어갈 데이터 모양)
  df_bt = df[['TRD_DD','TDD_OPNPRC','TDD_HGPRC','TDD_LWPRC','TDD_CLSPRC', 'ACC_TRDVOL']]
  df_bt['TRD_DD'] = pd.to_datetime(df_bt['TRD_DD'])
  df_bt.rename(columns={'TRD_DD':'Date', 'TDD_OPNPRC':'Open', 'TDD_HGPRC':'High','TDD_LWPRC':'Low','TDD_CLSPRC':'Close', 'ACC_TRDVOL':'Volume'}, inplace=True)
  df_bt.set_index('Date',drop=True,inplace=True)

  
  def backtest_data(data_bt):
    check_dtype = data_bt.dtype == 'object'
    if (check_dtype):   
      return data_bt.str.replace(',','').astype('float')
    else :
      return data_bt.astype('float')        
          

  #데이터프레임 콤마(,) 제거 그리고 타입 소수로 변환
  df_bt['Open'] = backtest_data(df_bt['Open'])
  df_bt['High'] = backtest_data(df_bt['High'])
  df_bt['Low'] = backtest_data(df_bt['Low'])
  df_bt['Close'] = backtest_data(df_bt['Close'])
  df_bt['Volume'] = backtest_data(df_bt['Volume'])
```
<br><br>
## 5. GA를 이용한 보조지표 파라미터 최적화

```python
  try:

    random.seed(3)

    PARAM_NAMES = ["pfast", "pslow"]  #PARAM_NAMES 부분은 각 전략마다 최적화할 부분 적용.

    NGEN = 5  # 알고리즘 5번 반복.
    NPOP = 100 #인구 초기
    CXPB = 0.5  #교차 전략 
    MUTPB = 0.3  #돌연변이 전략.


    #최소fintness 설정 (fitness값이 작을수록 좋도록 설정)
    creator.create("FitnessMin", base.Fitness, weights=(-1.0,))
    creator.create('Individual', list, fitness=creator.FitnessMin)
```
- 가장 수익률이 높을 때의 파라미터 채택하도록 설정

```python
    def evaluate(individual, plot=False, log=False):

      strategy_params = {k: v for k, v in zip(PARAM_NAMES, individual)}

      cerebro = bt.Cerebro(stdstats=False)

      data = bt.feeds.PandasData(dataname = df_bt)

      cerebro.adddata(data)

      initial_capital = 1000000
      cerebro.broker.setcash(initial_capital)

      cerebro.addstrategy(SmaCross1, **strategy_params)

      cerebro.addanalyzer(bt.analyzers.DrawDown)

      cerebro.broker.setcommission(commission=0.0025, margin=False)  #수수료 설정

      strats = cerebro.run()

      profit = cerebro.broker.getvalue() - initial_capital
      
      if profit == 0:
        return [np.inf]

      # max_dd = strats[0].analyzers.drawdown.get_analysis()["max"]["moneydown"] # max.moneydown - max drawdown value in monetary units
      # fitness = profit / (max_dd if max_dd > 0 else 1)
      fitness = round(1 / profit, 15)

      if log:
        print(f"Starting Portfolio Value: {initial_capital:,.2f}")
        print(f"Final Portfolio Value:  {cerebro.broker.getvalue():,.2f}")
        print(f"Total Profit:       {profit:,.2f}")
        print(f"Profit / Max DD:     {fitness}")

      # if plot:
        # cerebro.plot()

      return [fitness]
```
- 최적화할 파라미터 수치 범위 지정해주기
```python
    toolbox = base.Toolbox()
    toolbox.register("indices", random.sample, range(NPOP), NPOP)

    # crossover strategy
    toolbox.register("mate", tools.cxUniform, indpb=CXPB)
    # mutation strategy
    toolbox.register("mutate", tools.mutUniformInt, low=1, up=151, indpb=0.2)
    # selection strategy
    toolbox.register("select", tools.selTournament, tournsize=3)
    # fitness function
    toolbox.register("evaluate", evaluate)


    # definition of an individual & a population
    toolbox.register("attr_sma1", random.randint, 1, 100)   #최적화할 파라미터 수치 범위 지정
    toolbox.register("attr_sma2", random.randint, 151, 251)  #최적화할 파라미터 수치 범위 지정
    toolbox.register(
      "individual",
      tools.initCycle,
      creator.Individual,
      (
        toolbox.attr_sma1,
        toolbox.attr_sma2,

      ),
    )

    toolbox.register("population", tools.initRepeat, list, toolbox.individual)

    mean = np.ndarray(NGEN)
    best = np.ndarray(NGEN)
    hall_of_fame = tools.HallOfFame(maxsize=3)

    t = time.perf_counter()
    pop = toolbox.population(n=NPOP)
    for g in trange(NGEN):
      # Select the next generation individuals
      offspring = toolbox.select(pop, len(pop))
      # Clone the selected individuals
      offspring = list(map(toolbox.clone, offspring))

      # Apply crossover on the offspring
      for child1, child2 in zip(offspring[::2], offspring[1::2]):
        if random.random() < CXPB:
          toolbox.mate(child1, child2)
          del child1.fitness.values
          del child2.fitness.values

      # Apply mutation on the offspring
      for mutant in offspring:
        if random.random() < MUTPB:
          toolbox.mutate(mutant)
          del mutant.fitness.values

      # Evaluate the individuals with an invalid fitness
      invalid_ind = [ind for ind in offspring if not ind.fitness.valid]
      fitnesses = toolbox.map(toolbox.evaluate, invalid_ind)
      for ind, fit in zip(invalid_ind, fitnesses):
        ind.fitness.values = fit

      # The population is entirely replaced by the offspring
      pop[:] = offspring
      hall_of_fame.update(pop)
      print(
        "\n HALL OF FAME:\n"
        + "\n".join(
          [
            f"  {_}: {ind}, Fitness: {ind.fitness.values[0]}"
            for _, ind in enumerate(hall_of_fame)
          ]
        )
      )

      fitnesses = [
        ind.fitness.values[0] for ind in pop if not np.isinf(ind.fitness.values[0])
      ]
      mean[g] = np.mean(fitnesses)
      best[g] = np.max(fitnesses)

    end_t = time.perf_counter()
    print(f"Time Elapsed: {end_t - t:,.2f}")
    
    # 최적의 파라미터 값 출력
    OPTIMISED_STRATEGY_PARAMS = {
      k: v for k, v in zip(PARAM_NAMES, hall_of_fame[0])}
    GDC_params = list(OPTIMISED_STRATEGY_PARAMS.values())
    print('**GDC 파라미터 값: ', GDC_params)
    print('\n')

  except:
    GDC_params = [50, 200]
```
<br><br>
## 6. -1,0,1로 이루어진 sell-buy signal로 변환

```python
  # 매도, 매수 전략 설정 후 GDC_sig 열 추가
  first_cross = 0 
  for i in range(0, len(read_df)):
    if read_df['pfast'][i] < read_df['pslow'][i] and first_cross == 0:
      # print('Death cross on day', df['TRD_DD'][i], ':expect the price to continue to fall (매도)')
      read_df['GDC_sig'][i] = 1
      first_cross=1
    elif read_df['pfast'][i] > read_df['pslow'][i] and first_cross ==1:
      # print('Golden cross on day', df['TRD_DD'][i], ':expect the price to continue to rise (매수)')
      first_cross=0
      read_df['GDC_sig'][i] = -1
    else:
      read_df['GDC_sig'][i] = 0
```