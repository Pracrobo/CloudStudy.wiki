Welcome to the CloudStudy wiki!



***
1주차 
Cloud


[용어]
* 클라우드 컴퓨팅: IT Resource를 빌려쓰되 쓴만큼만 비용을 지불하는 방식이다.
* 클라우드 컴퓨팅을 통해 Storage, Networking, Security, Database resource를 사용한다.

* 물리적/논리적 
 - 물리적 : 눈에 보이는 개념.
 - 논리적 : 추상화 개념. '가상'. ex 가상의 CPU 등

물리적 데이터 센터를 Region이라 한다.
ex) ap(asia) -northeast - 2(seoul)

물리적 가용 영역(Availability Zone, AZ)을 Subnet이라 한다.

논리적 데이터 센터를 VPC라 한다.
좀더 상세 설명 
>> https://crossjin.tistory.com/entry/AWS-%EB%A6%AC%EC%A0%84Region-%EA%B3%BC-%EA%B0%80%EC%9A%A9-%EC%98%81%EC%97%ADAvailability-Zone-AZ-%EA%B7%B8%EB%A6%AC%EA%B3%A0-%EC%97%90%EC%A7%80-%EB%A1%9C%EC%BC%80%EC%9D%B4%EC%85%98Edge-Location

AWS는 1개의 region에 최소 2개 Zone, 서울엔 4개 Zone(a,b,c,d)가 존재한다.



* 가상화(Virtualization)
* VM(가상머신) : 가상의 OS를 구동할 수 있는 것

* 하이퍼 바이저 : 가상 머신 모니터(VMM), VM의 생성과 관리를 지원하는 SW.
각종 리소스를 처리하는 풀이다.
가상화를 위한 하이퍼 바이저는 OS 없이 물리 서버를 그대로 제공하는 것을 말한다.
따라서 하이퍼 바이저는 하드웨어에 대한 직접 제어 및 OS 설정까지 가능하다.

* Bare Metal Server : 단계를 줄인 것으로 하이퍼 바이저가 핸들링할 수 있는 서버로 대부분 Linux를 사용한다.
가상화를 위한 하이퍼바이저는 OS 없이 물리 서버를 그대로 제공하는 것을 말한다. 따라서 하드웨어에 대한 직접 제어 및 OS 설정까지 가능하다.

- Host : 물리 하드 웨어(하이퍼바이저)
- Guest : 리소스를 사용하는 여러 VM

![image](https://github.com/Pracrobo/CloudStudy/assets/86291683/6ffa0010-56a3-473b-91da-b4f7bcbd1966)



[Cloud Computing] : 인터넷 어딘가에 가상 서버가 있다.
클라우드가 되기 위한 조건 
1. Serverless : 유저가 요청할 때 서버가 만들어지는 것으로 가상 서버이기에 가능한 것
2. Auto Scaling : scale-in과 out이 자동으로 되게 하는 것

이 두가지 조건이 On-Premiss와 다른 점이다. 


[4차 산업혁명]
* ICBM란 ?
- IoT
- Cloud Computing
- Big Data
- Machine Learning(AI)
클라우드가 없으면 4차 산업혁명은 이뤄질 수 없다.
