<h1>Assignment 2_ N-Queens with Hill Climbing</h1>

*소프트웨어전공 2016024902 윤세령*<br/><br/>



    
**알고리즘 설명                  **<br/>

*  Hill Climbing이란 local search 알고리즘 중 하나의 방법으로, 문제에 대한 임의의 해결책에서 하나씩 바꿔가면서 최적의 해답을 찾아가는 알고리즘이다.
변경된 해결책이 현재의 답보다 더 나은 답이라면, 더 이상의 개선책을 찾지 않고 변경된 해결책을 goal state로 설정 후 종료한다.          

                    

*  Hill Climbing 알고리즘은 local maxima에 갇힐 위험이 있다. Local maxima란 정상이 아니지만 주변에 더 높은 곳이 없을 때 탐색을 멈추는 현상으로, walk down이나 random restart로 해결할 수 있다. 이 과제에서는 local maxima의 해결책으로 random restart를 택하였다.<br/>    <br/>                
 



** 클래스 설명<br/>              **

*  HillClimbing.java: hill-climbing 알고리즘과 메인 메서드를 실행하는 메인 클래스이다.
    *  Main(): 입력받은 파라미터를 통해 출력파일인 "resultN.txt"를 생성하는 메서드이다. 체스보드를 랜덤하게 생성한 후 hill climbing을 실시한다.
    *  generateBoard(): 체스보드를 새로 생성한 후 랜덤으로 N-Queens를 채워넣는 메서드이다.
    *  printState(NQueens[] State): 현재 체스보드의 상태를 출력해주는 메서드이다.
    *  findHeuristic(NQueens[] State): 현재 체스보드에서 queens끼리의 충돌이 몇 번 발생하는지를 count해주는 메서드이다.
    *  nextBoard(NQueens[] presentBoard): 더 나은 체스보드가 존재한다면 찾아서 이동하는 메서드이다.<br/>                   



*  NQueens.java : N-Queen의 state를 나타내는 클래스이다.
    *  row: Queen의 현재 row값
    *  column: Queen의 현재 column값
    *  ifConflict(NQueen q): 현재의 Queen에서 충돌이 발생하는지 여부를 True/False로 반환하여 알려주는 메서드이다.
    *  move(): Queen의 row를 증가시켜 queen을 아래로 한 칸 이동시켜주는 메서드이다.<br/>    <br/>                    
 



**실행 화면          **<br/>
<img width="841" alt="Screen Shot 2020-04-16 at 22 25 00" src="https://user-images.githubusercontent.com/49283235/79461720-8321ba80-8031-11ea-87a8-5ae9cdb2ed8a.png">
<br/>                    


** 결과 분석          **<br/>
 평균적으로 random restart를 몇 번 하는지 알아보기 위해, HillClimbing 클래스에 randomRestarts 변수를 선언하고 평균적인 횟수를 측정해 보았다.
아래는 프로그램을 20번 실행하여 도출된 random Restarts 횟수를 정리한 표이다.
<img width="844" alt="Screen Shot 2020-04-16 at 22 25 11" src="https://user-images.githubusercontent.com/49283235/79461949-d267eb00-8031-11ea-9d2f-7f40b2d68395.png"> <br/> 

실행 결과, 평균적으로 약 5.8 번의 random Restarts를 한 후 정답이 나오는 것을 확인할 수 있었다.