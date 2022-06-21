

## VPC
- 가상 사설망
- 리전(region) 서비스

## 서브넷
- VPC를 더 좁은 범위의 네트워크로 나눈 것
- AZ 서비스
- 사용법
  - VPC 생성 후, VPC가 속한 리전의 AZ를 선택하여 생성
  - VPC의 CIDR(Classless Inter-Domain Routing) 범위 내에 속하도록 지정
- EC2 인스턴스는 반드시 서브넷에 연결됨
  - 별도로 지정하지 않으면 디폴트 VPC의 디폴트 서브넷에 연결됨
- 기본적으로는 VPC 생성시 자동 생성된 라우팅 테이블에 연결됨

---

## 인터넷 게이트 웨이(Internet Gateway)
- VPC와 인터넷을 연결함
- 사용법 : IGW 생성 후 VPC에 연결
- IGW를 VPC와 연결하지 않으면 VPC에서 인터넷을 할 수 없다.

---

## 라우팅 테이블
- 네트워크 트래픽 전달 규칙
- VPC에 연결
- 해당 VPC에서의 라우팅 규칙을 지정함

---

## public 서브넷
- IGW(외부망) 연결 규칙이 지정된 라우팅테이블에 연결된 서브넷. 인터넷에 열려있다. 

## private 서브넷
- IGW 규칙이 없는 서브넷. 인터넷에 열려있지 않다.

---

## EC2
- 보통 WebServer는 public 서브넷에 속하게 함
- WAS는 private 서브넷에 두는게 보안상 좋긴한데, 편의상 보통 public에 둠
- DB는 private 서브넷에 둠
- RDS로 DB를 구축하고, private 서브넷에 두는게 좋은데 이 프로젝트에서는 편의상 private 서브넷에 ec2를 두고 이곳에서 구축하기로 함