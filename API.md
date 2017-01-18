STARPOO의 좌표계는 극좌표입니다.  
![polar coordinate](https://upload.wikimedia.org/wikipedia/commons/thumb/1/13/Polar_graph_paper.svg/230px-Polar_graph_paper.svg.png)  

즉, x축 y축이 있고, x축의 양의 방향(오른쪽)이 0도이며, y축의 양의 방향(위쪽)이 90도이고
x축의 음의 방향(왼쪽)이 180도, y축의 음의 방향(아래쪽)이 270도 입니다.

## # global Constants (전역 상수값)
| variable         | description              | default value | ... |
| ---------------- |:-------------------------|:-----:|:------------|
| dt               | time of one frame        |   -   |      -      |
| shipMaxHp        | 한 함선이 가지는 HP 최대값 |   5   |      -      |
| shipMaxSpeed     | 함선의 최대 속도 | 15 | 즉 1초동안 15만큼 움직인다는 의미 |
| shipMaxRotSpeed  | 함선의 최대 회전 속도 | 360도 |      -      |
| chargingSpeed    | 차징 스피드 | 1.5f | 예, shoot(5)로 발사시, 차징부터 발사까지 걸리는 시간 = (5.0 / 1.5) 초 |
| shootingDelay    | 발사 대기시간 | 2 초 | 발사 이후 잠시동안 차징을 하지못하고 기다리는 시간 |
| maxChargingPower | 최대 차징 에너지 | - | 차징 값 만큼 상대 함선에 딜이 들어감 |
| groundRadius     | 게임에 둘러싸여있는 원형 벽의 반지름 | 50 |      -      |


제공하는 변수
1. enemyShips : array<ship>
2. myShips : array<myship>

변수 설명
enemyShips : array<ship>
	ship
	id				: 함선 id (적 함선과 내함선 상관없이 고유 식별 번호)
	hp				: 함선 현재 hp
	x				: 함선의 현재 위치 x 좌표값 
	y				: 함선의 현재 위치 y 좌표값
	rot				: 함선이 현재 향하고 있는 각도 (0 ~ 360)
	rad				: 함선이 현재 향하고 있는 각도 radian 버전 (-pi ~ pi)
	delay 			: 함선의 남은 딜레이 시간 (초)
	isCharging 		: 현재 함선이 차징중인 상태인지 (true, false)
	chargedPower	: 현재까지 함선이 차징한 에너지
	shootingRot		: 함선의 발사 각도
	shootingRad		: 함선의 발사 각도(라디안)
	shootingPower	: 발사 파워(에너지)


myShips : array<myship>
myship에선 ship (상대 함선 정보)에서 spd, rotSpd 값을 추가로 제공한다.
	myship
	id				: 함선 id (적 함선과 내함선 상관없이 고유 식별 번호)
	hp				: 함선 현재 hp
	x				: 함선의 현재 위치 x 좌표값 
	y				: 함선의 현재 위치 y 좌표값
	spd				: 현재 함선의 속도
	rotSpd			: 현재 함선의 회전 속도 (rotaion / second)
	rot				: 함선이 현재 향하고 있는 각도 (-180 ~ 180)
	rad				: 함선이 현재 향하고 있는 각도 radian 버전 (-pi ~ pi)
	delay 			: 함선의 남은 딜레이 시간 (초)
	isCharging 		: 현재 함선이 차징중인 상태인지 (true, false)
	chargedPower	: 현재까지 함선이 차징한 에너지
	shootingRot		: 함선의 발사 각도
	shootingRad		: 함선의 발사 각도(라디안)
	shootingPower	: 발사 파워(에너지)

제공하는 function
1. shoot() <- 레이져 발사, 현재 함선이 보고있는 방향(즉, 정면)으로 발사 각도가 고정된다.
2. setSpeed(number) : 배의 전진속력(0 ~ shipMaxSpeed)
3. setRotSpeed(number) : 회전속도(-shipMaxRotSpeed ~ shipMaxRotSpeed)
회전속도가 양수면 오른쪽으로 돌고, 음수면 왼쪽으로 돈다.
example : 만약 현재 함선을 90도 돌리고 싶다면
setRotSpeed 값을 maxRotSpeed로 설정하였다면,
걸리는 시간은 (90/MaxRotSpeed)/dt 이다.
즉 rotation speed는 1초동안 꺾을 수 있는 각도를 의미한다.

4. polarFrom(center,target) -> rot, r
: center(예를들면 현재 자기 자신 함선) 으로 부터 거리 및 각도를 반환해 주는 함수

5. polar(target) -> rot, r
: 경기장의 중심(0,0)으로 부터 거리 및 각도를 반환해주는 함수


추가적으로 제공하는 functions..
cos(double degree) : 
sin(double degree) : 
d2r(double degree) : degree to radian conversion
r2d(double radian) : radian to degree conversion
dist(ship1, ship2) : ship1 과 ship2 간의 거리를 
log(string log) : log 문자열 console에 print

