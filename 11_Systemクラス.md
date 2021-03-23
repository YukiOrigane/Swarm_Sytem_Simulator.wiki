Systemクラスは状態遷移するようなものやことをすべて内包する．  
とはいえ，まあロボット群が入ると思えばよい．  
ある程度共通な性質を持つマルチエージェント群は，1つのシステムとして記述される．  
Systemクラス群は src/system 内に宣言されていて，抽象度の低いものが高いものを継承している．  

## 目次
- System
  - Agents
    - LinearSystemAgents
      - LinearTwoIntegerSystemAgents

## System
Systemは，同等の要素を複数持ち，それらの状態が何らかのルールで時間発展するものをすべてを指す．  
基本的に以下の表現を用いる．  
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{dx}{dt}&space;=&space;f(x,u)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{dx}{dt}&space;=&space;f(x,u)" title="\frac{dx}{dt} = f(x,u)" /></a>
### Properties
| 名前 | 数学記号,定義 | 説明 |
| --- | --- | --- |
| N | <a href="https://www.codecogs.com/eqnedit.php?latex=N\in\mathbb{N}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N\in\mathbb{N}" title="N\in\mathbb{N}" /></a>| エージェント数，または要素数．群ロボットなら台数 |
| dim | <a href="https://www.codecogs.com/eqnedit.php?latex=d\in\mathbb{N}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?d\in\mathbb{N}" title="d\in\mathbb{N}" /></a>| 状態の次元．状態方程式の形式で記述する．例えば平面上の運動方程式に従うなら，x,yとそれぞれの1階時間微分で4となる．|
| Nt | <a href="https://www.codecogs.com/eqnedit.php?latex=N_t\in\mathbb{N}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_t\in\mathbb{N}" title="N_t\in\mathbb{N}" /></a> | シミュレーションのタイムステップの総数．500ステップ分シミュレーションするなら，500が入る． |
| dt | <a href="https://www.codecogs.com/eqnedit.php?latex=\Delta&space;t\in\mathbb{R}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Delta&space;t\in\mathbb{R}" title="\Delta t\in\mathbb{R}" /></a> | 刻み時間．周期1msで回すなら，dt = 0.001．|


## Agents

## LinearSystemAgents

## LinearTwoIntegerSystemAgents