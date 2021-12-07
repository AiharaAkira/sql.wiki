# 절차지향(if, for)

# 객체지향
(나눠지기 시작 => 분업(정리, 유지보수))

​

새로운 패러다임

순서대로만 완성하던 시절 지나고

실생활을 반영한 OOP(객체지향)

​

사실OOP도 지났고

# AOP(Aspect Oriented P) 
 관점지향 프로그래밍

 객체지향을 조금 보완하는 정도

​

ex... 사람이 학원, 학교, ...에 가는데 (객체지향)

잠에서 깨고, 세수, 머리, 옷, 신발, 지하철, ...등등 학교 학원제외 같은 동작 반복 (관점지향)

So, 중복부분 빼자

​

## <Main>

```
public class AMain {

	public static void main(String[] args) {
		
	
		
		Human h = new Human();
		h.goAcademy();
		System.out.println("---------");
		h.goSchool();
	}
	
}

```

## <Human>


```
public class Human {
	public void ready() {
		System.out.println("잠에서 깨서");
		System.out.println("씻고 ");
		System.out.println("옷입고");
		System.out.println("신발신기");
		System.out.println("버스");
	}

	
	public void goAcademy() {
		ready();
		System.out.println("학원도착");
	}
	
	public void goSchool() {
		ready();
		System.out.println("학교도착");
	}
}

```


<< function : 함수& 기능을 반복할 때 사용 >>

​

중복인 부분을  메서드로 만들어서 (학교, 학원)메서스 안에서 돌아가게 만들면 됨