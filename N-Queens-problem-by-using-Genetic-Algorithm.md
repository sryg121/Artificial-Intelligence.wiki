Artificial Intelligence : Programming Assignment 3
=====================================
N-Queens problem by using Genetic Algorithm
------------------------------------------------

### 1. About N-Queens Problem
* N x N개의 체스판이 있다.
* N개의 Queen이 서로 공격하지 않아야 한다. (Queen은 가로, 세로, 대각선의 말들을 모두 공격할 수 있다.)
* N = 8일 때의 답 예시
> <img width="340" alt="Screen Shot 2020-04-16 at 22 25 34" src="https://user-images.githubusercontent.com/49283235/79462019-ed3a5f80-8031-11ea-9652-cbd19a507350.png">
<br/>



### 2. N-Queens Problem 해결
* Genetic Algorithm을 사용하여 해결한다.
* 한 세대에서 답이 존재하면 이를 0~(n-1)까지의 column에 있는 각 Queen의 row 위치를 한 줄에 출력한다.
* 입력 형식은 Argument로 주어진다. 첫 번째는 N을 입력받고 두 번째는 결과 출력 파일의 절대경로를 입력받는다.
> <img width="694" alt="Screen Shot 2020-04-16 at 22 25 48" src="https://user-images.githubusercontent.com/49283235/79462094-08a56a80-8032-11ea-8d7b-df9c388f8a99.png">
<br/>
* 출력 파일의 이름은 'resultN.txt'로 한다. 예를 들어 N=7일 때, 파일의 이름은 'result7.txt'이다. 모든 공백은 스페이스바 한 칸으로 한다.



### 3. 사용언어 / 환경
* Java
* Mac OS



### 4. Experimental Setup
* Population size : 100
* Parent Selection : Proportional Selection (Roulette Wheel)
* Crossover Rate : 80%
* Mutation Rate : 8%



## [Genetic Algorithm 설명]
1. 초기 염색체의 집합을 생성한다.
2. 초기 염색체들에 대한 적합도를 계산한다.
3. 현재 염색체들을 부모로 하여 자손(offspring)을 생성한다.
    * 초기 염색체 생성 연산: init()
    * 적합도 계산 연산 : countConflict()
    * 적합도를 기준으로 염색체를 선택하는 연산 : selectChromo()
    * 선택된 염색체들로부터 자손을 생성하는 연산 : crossover()
    * 돌연변이 연산 : mutation()
4. 생성된 자손들의 적합도를 계산한다.
5. 종료 조건을 판별한다.
6-1. 종료 조건이 참인 경우, 알고리즘을 종료한다.
6-2. 종료 조건이 거짓인 경우, 3. 으로 이동하여 반복한다.



## [실행 결과 및 분석]
<img width="446" alt="Screen Shot 2020-04-16 at 22 26 03" src="https://user-images.githubusercontent.com/49283235/79462155-1b1fa400-8032-11ea-9655-a35c7fd2d050.png">


Population이 너무 많으면 계산량이 많아져 maxScore의 증가속도가 느린 것을 확인할 수 있었다. 반대로 Population이 너무 적어도 maxScore로 올라가는 계산이 느렸는데, 이는 다양한 종류의 유전자가 없는 환경이기 때문이라고 생각한다. 몇 번의 실험 결과 100~500 사이의 값이 실험환경에서 가장 적합한 성능을 보였기 때문에 population size = 100으로 설정하였다.

Parent selection은 proportional selection인 roulette wheel 방법을 채택하였는데, 조금 더 우수한 유전자가 뽑힐 확률을 높이기 위해 점수를 계산할 때 n * n - {n * (공격 가능한 column의 수)}를 사용하였다.

Crossover는 Uniform crossover를 사용하여 임계확률을 0.5로 잡고 구현하였다. 원래는 PMC(Partially Mapped Crossover) 를 사용하려고 시도하였으나, 구현하는 과정에서 자꾸 에러가 발생하여 방법을 변경하였다.(ㅠㅠ) 다음에는 PMC 방법을 사용하여 구현해 봐야겠다.

----------------------------------------------------------------------

## [소스코드]

##### Chromosome.java
<pre><code> public class Chromosome {
	private int[] gene;
	private int index;
	
	public Chromosome(int n ) {
		gene = new int[n];
		index = n;
	}

	// Index, gene를 가져오는 메서드
	// @param:
	// @return: index
	public int getIndex() {
		return index;
	}	
	
	public int[] getState() {
		return gene;
	}

	// [Method] 현재 유전자의 Queen 배열을 설정하는 메서드.
	// @param: value of data
	// @param: new position of queen
	public void setGene(int value, int position) {
		if (index == 0 || position >= index)
			return;
		this.gene[position] = value;
	}
	
	// [Method] current 배열 순서를 임의로 섞는 메서드. 
	public void randomize() {
		for (int i = 0; i < index; i++) {
			int x = (int)(Math.random() * index);
			int y = (int)(Math.random() * index);
			int tmp = gene[x];
			gene[x] = gene[y];
			gene[y] = tmp;
		}
	}
	
	// [Method] 현재 배열을 겹치지 않게 정의한 후, 임의로 섞는 메서드. 
	public void init() {
		for (int i = 0; i < index; i++)
			gene[i] = i;
		
		randomize();
	}
	
	// [Method] 현재 유전자의 Queen 배열을 출력하는 메서드. 
	public void printState() {
		int i;
		if (gene.length == 0) {
			return;
		}
		for (i = 0; i < index; i++)
			System.out.print(gene[i] + " ");
		System.out.println();
	}

	// [Method] 현재 상태의 conflict를 계산하는 메서드.
	// count = 공격 가능한 column의 수.
	// Conflict가 발생하면 count가 올라가고, good gene/bad gene가 선택될 확률의 차이가 증가한다.
	public int countConflict() {
		int[] arr = new int[index];
		int count = 0;
		
		if(gene.length == 0)
			return -1;
		
		for (int i = 0; i < index; i++) {
			for (int j = i + 1; j < index; j++) {
				//  가로/세로 충돌 여부 비교 
			    if (gene[i] == gene[j])
			    	arr[i] = 1;
			    //  대각선 충돌 여부 비교 
			    else if (Math.abs(j - 1) == Math.abs(gene[j] - gene[i]))
			    	arr[i] = 1;
			}
		}
		for (int i = 0; i < index; i++) {
			if (arr[i] == 1)
				count++;
		}
		
		return index * index - count;
	}
} </code></pre>

* * *

##### Genetic.java
<pre><code> // Artificial Intelligence_Programming Assignment 03
// N-Queens : Genetic Algorithm
// 2019. 10. 16 윤세령 


import java.util.Random;


public class Genetic {
	public static int POPULATION_SIZE = 100;			// Population size
	public static double MUTATION_RATE = 0.08;			// 돌연변이 확률 
	public static double CROSSOVER_RATE = 0.8;      	// crossover 확률 (Range: 0.0 < CROSSOVER_RATE < 1.0) 

	int generation;										// 현재 generation
	Chromosome[] current;								// 현재 유전자의 배열 
	float[] proportional;								// Proportional selection에 쓰이는 변수 
	
	public Genetic() {
		generation = 0;
		current = new Chromosome[POPULATION_SIZE];
		proportional = new float[POPULATION_SIZE];
	}
	
	public Chromosome[] getCurrent() {
		return current;
	}
	
	public int getGeneration() {
		return generation;
	}
	
	// [Method] 현재 유전자 배열을 출력하는 메서드. 
	public void printCurrent() {
		for (int i = 0; i < POPULATION_SIZE; i++)
			current[i].printState();
		System.out.println();
	}
	
	// [Method] parents를 생성하는 메서드. 무작위로 population size만큼의 배열을 생성한 후, proportion select에 의해 선택된 배열을 가지고 wheel을 만듦. 
	public void init(int n) {
		for (int i = 0; i < POPULATION_SIZE; i++) {
			Chromosome chromo = new Chromosome(n);
			chromo.init();
			current[i] = chromo;
		}
		makeWheel();
	}
	
	// [Method] 선택된 parents로 wheel을 만드는 메서드.
	// score가 높으면 선택될 확률도 높아진다. 
	// n개의 유전자가 선택될 확률을 더하면 1이 된다.
	public void makeWheel() {
		int sum = 0;
		float score;
		for (int i = 0; i < POPULATION_SIZE; i++)
			sum += current[i].countConflict();
		
		for (int j = 0; j < POPULATION_SIZE; j++) {
			// score = 해당 유전자의 점수 / 총 유전자의 점수 
			score = (float)current[j].countConflict() / (float)sum;
			if (j == 0)
				proportional[j] = score;
			else
				proportional[j] = proportional[j - 1] + score;
		}
	}
	
	// [Method] proportional selection에서의 현재 wheel을 출력하는 메서드.
	public void printProportional() {
		for (int i = 0; i < POPULATION_SIZE; i++)
			System.out.print(proportional[i] + " ");
		System.out.println();
	}
	
	// [Method] 유전자를 선택하는 메서드. 
	// fixedPoint(0~1 사이의 임의의 수)로 Roulette Wheel에서 해당 범위의 유전자를 선택한다. 
	// Roulette Wheel은 해당 유전자가 선택될 확률을 담고 있다. 
	public int selectChromo() {
		float fixedPoint = (float)(Math.random());
		
		if ( fixedPoint < proportional[0] && fixedPoint >= 0)
			return 0;
		
		for (int i = 1; i < POPULATION_SIZE; i++) {
			if (i != POPULATION_SIZE - 1) {
				if (fixedPoint >= proportional[i] && fixedPoint < proportional[i + 1])
					return i;
			}
			else
				return i;
		}
		return -1;
	}


	// [Method] 선택된 두 염색체를 crossover하는 메서드. Uniform crossover를 채택하였다.
	// 각각의 유전자 위치에 대한 난수를 발생한 후, 임계확률(0.5)를 넘으면 parentA의 같은 위치로부터 유전자를 복사해오고,
	// 그렇지 않으면 parentB의 같은 위치로부터 복사를 한다.
	public void crossover(int n) {
		Chromosome[] tmpCurrent = new Chromosome[POPULATION_SIZE];
		Random random = new Random();
		int parentA = 0;
		int parentB = 0;
		
		for (int i = 0; i < POPULATION_SIZE; i++) {
			parentA = this.selectChromo();
			parentB = this.selectChromo();
			
			// 중복 제거
			while (parentB == parentA)
				parentB = this.selectChromo();
			
			// crossover rate을 넘으면 부모를 주고 그렇지 않으면 자식을 준다. 
			if (Math.random() > CROSSOVER_RATE) {
				if (Math.random() < 0.5)
					tmpCurrent[i] = current[parentA];
				else
					tmpCurrent[i] = current[parentB];
			}

			else {
				Chromosome offspring = new Chromosome(n);
				
				int[] equal = new int[n];
				int[] number = new int[n];
				
				// 같은 열을 찾아서 1로 새 배열에 저장한다. 
				for (int j = 0; j < n; j++) {
					if (current[parentA].getState()[j] == current[parentB].getState()[j])
						equal[j] = 1;
					else
						number[current[parentA].getState()[j]] = 1;
				}
				
				// 같은 값은 그대로 유지한다. 
				for (int j = 0; j < n; j++) {
					if (equal[j] == 1)
						offspring.setGene(j, current[parentA].getState()[j]);
				}
				
				// 다른 값은 다시 랜덤으로 생성한다. 
				for (int j = 0; j < n; j++) {
					if (equal[j] == 0) {
						while(true) {
							int k = random.nextInt(n);
							if (number[k] == 1) {
								offspring.setGene(j, k);
								number[k] = 0;
								break;
							}
						}
					}
				}
				
				mutation(offspring, n);
				tmpCurrent[i] = offspring;
				System.out.println("score : " + offspring.countConflict());
				offspring.printState();
			}
			}
		
		for (int i = 0; i < POPULATION_SIZE; i++)
			current[i] = tmpCurrent[i];
		makeWheel();
		generation += 1;
	}
	
	// [Method] 답을 찾는 메서드이다.
	// current 배열을 돌면서 maxScore에 해당하는 값이 있으면 반환한다.
	public Chromosome findSolution(int maxScore) {
		for (int i = 0; i < POPULATION_SIZE; i++) {
			if (current[i].countConflict() == maxScore)
				return current[i];
		}
		return null;
	}
	
	// [Method] 돌연변이를 발생시키는 메서드이다. (MUTATION_RATE = 0.08(%))
	// 임의의 두 column 값을 교환한다.
	public void mutation(Chromosome offspring, int n) {
		Random random = new Random();
		if (Math.random() < MUTATION_RATE) {
			// 임의의 두 column
			int x = random.nextInt(n);
			int y = random.nextInt(n);
			
			// 중복 제거 
			while (x == y)
				y = random.nextInt(n);
			
			// column 교환 
			int tmp = offspring.getState()[x];
			offspring.getState()[x] = offspring.getState()[y];
			offspring.getState()[y] = tmp;
		}
	}
} </code></pre>

* * *

##### main.java

<pre><code> import java.io.FileWriter;
import java.io.File;
import java.io.IOException;

public class main {
	public static void main(String[] args) throws IOException {
		// String형 숫자인 첫번째 인자를 int형으로 바꿔줌
		int n = Integer.parseInt(args[0]);
		String path = args[1];
	   
    	// 입력받는 두번째 파라미터(절대경로)와 첫번째 파라미터()을 이용하여 "resultN.txt" 파일을 생성
		File file = new File(args[1] + "/result" + Integer.toString(n) + ".txt");
	    FileWriter fw = null;
	    
	    try {
	    	fw = new FileWriter(file, false);

			// GA를 위한 클래스를 선언하고 초기화한다. 
			Genetic genetic = new Genetic();
			
			genetic.init(n);
			
			// maxScore = n * n
			int maxScore = n * n;
			
			// 위에서 정의한 findSolution을 통해 maxScore에 해당하는 유전자가 있으면 반환한다. 
			Chromosome current = genetic.findSolution(maxScore);
			
			long preFinding = System.currentTimeMillis();
			
			// 해당 유전자를 찾을 때까지 반복한다. 
			while (current == null) {
				// Uniform crossover를 통해 새로운 세대를 생성한다. 
				genetic.crossover(n);
				// 새로운 세대에서 maxScore를 가진 유전자가 있는지 확인한다.
				current = genetic.findSolution(maxScore);
			}
			
			long afterFinding = System.currentTimeMillis();
			
			// MaxScore에 해당하는 유전자를 출력한다.
			current.printState();
			System.out.println("Generation: " + genetic.getGeneration());
			
			double elapsedTime = (afterFinding - preFinding) / 1000.0;
			
			// buffer에 쓰기 작업 
			fw.write(String.format(">Genetic Algorithm\n"));
				for (int tmp: current.getState())
					fw.write(tmp + " ");
				fw.write("\n");
				fw.write("=> Total Elapsed Time: " + String.format("%.3f", elapsedTime) + "\n");
			fw.flush();
			} catch (IOException e) {
	        e.printStackTrace();
	        } finally {
	        if (fw != null)
	            fw.close();
	        }
	}
}
</code></pre>
