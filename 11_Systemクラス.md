Systemクラスは状態遷移するようなものやことをすべて内包する．  
とはいえ，まあロボット群が入ると思えばよい．  
ある程度共通な性質を持つマルチエージェント群は，1つのシステムとして記述される．  
Systemクラス群は src/system 内に宣言されていて，抽象度の低いものが高いものを継承している．  

## 目次
- System
  - Agents
    - LinearSystemAgents
      - LinearTwoIntegerSystemAgents

## Systemクラス
親クラス：なし | 子クラス：Agents

Systemは，同等の要素を複数持ち，それらの状態が何らかのルールで時間発展するものをすべてを指す．  
基本的に以下の表現を用いる．  
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{dx}{dt}&space;=&space;f(x,u)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{dx}{dt}&space;=&space;f(x,u)" title="\frac{dx}{dt} = f(x,u)" /></a>
### Properties
| 名前 | 数学記号,定義 | 説明 |
| --- | --- | --- |
| x | | 状態変数．```zeros(N,dim,Nt)```で初期化 |
| N | <a href="https://www.codecogs.com/eqnedit.php?latex=N\in\mathbb{N}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N\in\mathbb{N}" title="N\in\mathbb{N}" /></a>| エージェント数，または要素数．群ロボットなら台数 |
| dim | <a href="https://www.codecogs.com/eqnedit.php?latex=d\in\mathbb{N}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?d\in\mathbb{N}" title="d\in\mathbb{N}" /></a>| 状態の次元．状態方程式の形式で記述する．例えば平面上の運動方程式に従うなら，x,yとそれぞれの1階時間微分で4となる．|
| Nt | <a href="https://www.codecogs.com/eqnedit.php?latex=N_t\in\mathbb{N}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_t\in\mathbb{N}" title="N_t\in\mathbb{N}" /></a> | シミュレーションのタイムステップの総数．500ステップ分シミュレーションするなら，500が入る． |
| dt | <a href="https://www.codecogs.com/eqnedit.php?latex=\Delta&space;t\in\mathbb{R}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\Delta&space;t\in\mathbb{R}" title="\Delta t\in\mathbb{R}" /></a> | 刻み時間．周期1msで回すなら，dt = 0.001．|
| dim_name_list | | 各次元の名前を格納した配列．```{"position","phase"}```とか|
| t_vec | | 時間が格納された配列．```0:dt:Nt*dt```で初期化|
| u_history | | 入力時刻歴．```zeros(N,dim,Nt)```で初期化．|
| subsystems | |  サブシステムの配列 |

### Methods
#### コンストラクタ
```function obj = System(N,dim,Nt,dt)```<br>
Systemクラスの初期化
##### 引数リスト
- N : エージェント数
- dim : エージェント毎の状態次元
- Nt : シミュレーション時間長
- dt : 刻み時間

#### Observe
```function obj = observe(obj)```<br>
観測を行う関数．Systemクラスでは空で宣言されており，継承クラスでのオーバーライドを前提とする．
##### 引数リスト
- obj : Systemオブジェクト

#### update
```function obj = update(obj, t, u)```<br>
入力による状態量の更新を行う関数．Systemクラスではほぼ空で宣言されており，継承クラスでのオーバーライドを前提とする．
##### 引数リスト
- t : 時刻
- u : 入力

#### setInitialCondition
```function obj = setInitialCondition(obj,x0)```<br>
状態量の初期値を設定する関数．
##### 引数リスト
- x0 : 状態量の初期値を格納した多次元ベクトル

#### setDimName
```function obj = setDimName(obj,dim_name_list)```<br>
各状態次元の名称を指定する関数．
##### 引数リスト
- dim_name_list : 各状態次元の名称を格納した多次元ベクトル


## Agents

## LinearSystemAgents

## LinearTwoIntegerSystemAgents