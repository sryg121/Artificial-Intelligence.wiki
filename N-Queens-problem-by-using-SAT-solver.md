Artificial Intelligence : Programming Assignment 4
=====================================
N-Queens problem by using SAT solver
------------------------------------------------

### 1. About N-Queens Problem
* N x N개의 체스판이 있다.
* N개의 Queen이 서로 공격하지 않아야 한다. (Queen은 가로, 세로, 대각선의 말들을 모두 공격할 수 있다.)


### 2. N-Queens Problem 해결
* SAT solver z3를 활용하여 N-Queens를 효율적으로 풀어본다.
* N = 20 기준으로, N-Queens Native보다 X배 빠른만큼 구현 점수에 X점을 부여한다.
* 예를 들어, 30배 빨라지면 구현점수 30점을 받을 수 있고, 100배 이상 빨라지면 구현 점수를 모두 받을 수 있다.
* 입력 형식은 다음과 같이 받을 수 있도록 한다.
><img width="567" alt="Screen Shot 2020-04-16 at 22 26 43" src="https://user-images.githubusercontent.com/49283235/79462289-3b4f6300-8032-11ea-8f8a-a00dc0ff496c.png">

* 출력 형식은 다음과 같이 1차원 배열로 queen의 위치를 표기하고, queen의 위치는 1부터 N으로 한다. 마지막에는 elapsed time을 적어준다.
><img width="820" alt="Screen Shot 2020-04-16 at 22 26 52" src="https://user-images.githubusercontent.com/49283235/79462378-5d48e580-8032-11ea-9369-2672bf67181b.png">




### 3. 사용언어 / 환경
* Python3
* Mac OS




## [실행 결과 및 분석]
< nQueensNaive.py >
<img width="848" alt="Screen Shot 2020-04-16 at 22 27 07" src="https://user-images.githubusercontent.com/49283235/79462418-69cd3e00-8032-11ea-8620-2d7628614784.png">


< nQueensOpt.py >
<img width="848" alt="Screen Shot 2020-04-16 at 22 27 18" src="https://user-images.githubusercontent.com/49283235/79462453-7487d300-8032-11ea-9c1c-43f3931b5d4e.png">


# Optimization method
기존 nQueensNaive의 코드는 2차원 배열을 이용하였는데, 실행시간을 줄이기 위해서는 이를 1차원 배열로 바꿔야겠다고 판단했다.
1차원 배열로 바꾸는 대신, 두 가지 constraint를 두어 n-Queens의 규칙을 만족시키면서 1부터 N까지의 수만 나타날 수 있게 코드를 구성했다. 첫 번째 constraint에서는 1 <= X[i] <= N을 Solver에 추가하여 나타날 수 있는 수의 범위를, 두 번째에는 같은 행이나 같은 열에는 하나의 queen만 올 수 있다는 조건과 대각선상에 queens이 위치하지 못하도록 대각선 차이가 다르게 조건을 두어 제약을 주었다.

# N의 크기에 따른 성능 증가
nQueensNaive.py 와 비교하였을 때, N이 작은수일 때는 성능의 차이가 크게 나지 않았지만 N이 증가함에 따라 native는 성능이 급감하는 모습을 볼 수 있었던 반면에 새로 구현한 코드는 성능의 차이가 비교적 일정하였다. N=20일 때는 약 600배의 시간이 단축되었으며 N=100의 경우에도 약 33초 정도의 시간이 걸리는 결과를 확인할 수 있었다.

----------------------------------------------------------------------

## [소스코드]

##### nQueensOpt.py
<pre><code> # SAT solver
# N-Queens
from z3 import *
import time

# Number of Queens
print("N: ")
N = int(input())

start = time.time()
# 변수의 절댓값을 z3 type로 반환
#def abs_z3(a):
    #return If(a >= 0, a, -a)

# columns = [x0,...,xn], lines = [y0,...,yn]
#X = IntVector("x", N)
X = [Int('x_%s' % (i)) for i in range(N)]
s = Solver()

# [constraint] 1 ~ N-1 외의 숫자는 나타나지 않도록 범위 제한
s.add([And(X[i] >= 1, X[i] <= N) for i in range(N)])
 
# [constraint] 같은 열/행에는 하나의 queen만 올 수 있고, 대각선상에는 올 수 없는 n-queens의 규칙 제한
s.add([And(X[i] != X[j], X[i]+i != X[j]+j, X[i]-i != X[j]-j) for i in range(N) for j in range(i)])
 
if s.check() == sat:
    m = s.model()
    r = [m.evaluate(X[i]) for i in range(N)]
    print(r)

print("elapsed time: ", time.time() - start, " sec")
</code></pre>
