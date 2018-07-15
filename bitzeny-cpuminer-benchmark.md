## BitZeny CPUMINER BENCHMARK
먼저 이 벤치마크는 편향되어 있음을 밝힌다! 필자는 `cpuminer-kawaii`의 개발자이다.

## CPUMINER LIST
1. cpuminer-bitzeny-2.4-official
https://github.com/bitzeny/cpuminer
2. cpuminer-macchky-2.6
https://github.com/macchky/cpuminer
3. cpuminer-opt
https://github.com/JayDDee/cpuminer-opt
4. cpuminer-kawaii
https://github.com/cryptozeny/cpuminer-kawaii

### cpu: i5-6300U @2.4gHz 4cpus / amd64 ubuntu 16.04
#### benchmark on zny.semi-pool.com (100 accepted)
 * bitzeny-2.4-official:	`1.2 kH/s`
 * macchky-2.6:		`1.2 kH/s`
 * opt(yescryptr8):	`1.05 kH/s`
 * kawaii:			`1.2 kH/s`

#### benchmark only
 * bitzeny-2.4-official:	`1.2 kH/s`
 * macchky-2.6:		`1.2 kH/s`
 * opt(yescryptr8):	`1.09 kH/s`
 * kawaii:			`1.2 kH/s`

### cpu: ARM RaspberryPi aarch64 @1.4gHz 8cpus / amd64 16.04
#### benchmark on zny.semi-pool.com (50 accepted)
 * bitzeny-2.4-official:	`0.46 kH/s`
 * macchky-2.6:		`0.51 kH/s`
 * opt(yescryptr8):	`ARM Unsupported`
 * kawaii:			`0.51 kH/s`

#### benchmark only
 * bitzeny-2.4-official:	`0.46 kH/s`
 * macchky-2.6:		`0.5 kH/s`
 * opt(yescryptr8):	`ARM Unsupported` 
 * kawaii:			`0.506 kH/s`

## 결론

성능
1. macchky-2.6 & kawaii (공동 1위)
2. bitzeny-2.4-official
3. opt(yescryptr8) >> optimized 되었다고 했음에도 불구하고 별다른 성능향상이 없으며 오히려 기존것 보다 살짝 떨어진다.

편의성
1. kawaii >> 칼라 텍스트로 표시되며 정보를 더 많이 보여준다. 하지만 아직 윈도우용 빌드가 없다.
2. opt(yescryptr8) >> 무려 CPU 온도가 표시된다. 하지만 성능이 조금 떨어지며 ARM 및 스마트폰에서 불가능하다는 단점이 있다. 
3. macchky-2.6 & bitzeny-2.4-official (공동 3위) >> 무난하지만 보여지는 정보가 조금 부족하고 칼라 텍스트를 지원하지 않는다.

## 추천
사용전반
* kawaii의 편의성은 뛰어나지만 아직 개발중인 단계이기 때문에 편의성은 조금 떨어지지만 속도가 가장 빠른 `cpuminer-macchky`를 추천한다.

온도체크
* CPU의 온도가 표시되는 막강한 기능이 지원되는 `cpuminer-opt`를 사용하길 추천한다. 단 ARM은 지원되지 않으며 `yescryptr8` 플래그를 사용해야한다. 온도측정 기능은 매우 좋지만 속도는 10% 가량 떨어진다.