# 쇼핑몰 주문 웹 서비스 단계별 설계

- 리전: AWS 서울 리전 `ap-northeast-2`
- 대상: 주문 조회와 주문 생성 요청을 처리하는 웹 서비스
- 비교 기준: 사용자 1명 단계에서 시작해 동시 사용자가 약 1,000명인 단계로 확장

## 사용자 1명 단계

### 1. 병목과 장애 범위(단일 장애점)

- EC2 웹 서버 1대가 요청 처리, 배포, 장애 복구를 모두 맡는다. 인스턴스·해당 가용 영역·인스턴스의 스토리지 장애는 곧 서비스 전체 중단이다.
- RDS Single-AZ 주 DB 1대가 주문 데이터를 보관한다. DB 인스턴스 또는 해당 가용 영역 장애 시 주문 읽기·쓰기 모두 중단되고 복구에 시간이 든다.
- 수직 확장만 가능하므로 CPU, 메모리, DB 연결 수가 포화되면 주문 요청의 지연과 실패가 전체 사용자에게 전파된다.

### 2. AWS 구성

- VPC 하나에 `ap-northeast-2a` 한 가용 영역을 사용한다. 퍼블릭 서브넷의 EC2 웹 서버 1대가 HTTPS 요청을 받고, DB 프라이빗 서브넷의 RDS Single-AZ 주 DB에 주문 읽기·쓰기를 수행한다.
- 보안 그룹은 인터넷에서 EC2의 HTTPS만 허용하고, RDS는 EC2 보안 그룹에서 오는 DB 포트만 허용한다.

### 3. 좋아지는 Well-Architected 기둥과 늘어나는 비용·운영 부담

- **개선되는 기둥:** 작은 구성으로 빠르게 배포·관찰할 수 있어 운영 우수성(Operational Excellence)의 출발점이 된다. 관리형 RDS 사용으로 DB 백업·패치의 운영 부담도 일부 낮아진다.
- **비용·운영 부담:** EC2 1대와 RDS 1대 비용은 가장 낮고 운영 대상도 적다. 대신 장애 대응, 배포 중단, 용량 예측을 사람이 직접 처리해야 하며 가용성·내결함성은 낮다.

### 4. Mermaid 흐름도

```mermaid
flowchart LR
    User[사용자]

    subgraph VPC[VPC]
        direction LR

        subgraph AZA[가용 영역: ap-northeast-2a]
            direction LR

            subgraph PublicSubnet[퍼블릭 서브넷]
                Web[EC2 웹 서버]
            end

            subgraph DBSubnet[DB 프라이빗 서브넷]
                Primary[(RDS Single-AZ 주 DB)]
            end
        end
    end

    User -->|HTTPS 주문 요청| Web
    Web -->|주문 읽기·쓰기| Primary
```

### 5. draw.io AWS 공식 아이콘 도식 고도화

- 경계: **AWS 리전(ap-northeast-2) → VPC → 가용 영역(ap-northeast-2a) → 퍼블릭 서브넷·DB 프라이빗 서브넷**; 구성요소: 사용자, Internet Gateway, EC2, Security Group, RDS Single-AZ 주 DB.

## 사용자 1,000명 단계

### 1. 병목과 장애 범위(단일 장애점)

- 단일 EC2와 단일 가용 영역 장애 범위는 제거한다. 한 EC2 또는 한 가용 영역이 실패해도 ALB가 정상 인스턴스로 요청을 보낸다.
- ALB와 EC2는 다중 가용 영역으로 구성하지만, RDS Multi-AZ의 대기 DB는 장애 조치용이며 읽기 확장용 복제본이 아니다. 읽기·쓰기 트래픽은 항상 주 DB에만 연결한다.
- 여전히 주 DB의 사양·연결 수·쿼리 효율은 병목이 될 수 있고, 단일 리전 장애와 애플리케이션·주문 스키마의 논리적 오류는 이 구성만으로 해결되지 않는다.

### 2. AWS 구성

- ALB를 두 개의 퍼블릭 서브넷에 연결하고, 서로 다른 두 가용 영역(`ap-northeast-2a`, `ap-northeast-2c`)의 프라이빗 서브넷에 EC2 웹 서버를 각각 1대 이상 배치한다. 대상 그룹의 헬스 체크를 통과한 서버로만 요청을 분산한다.
- RDS Multi-AZ를 사용해 주 DB는 `ap-northeast-2a`, 대기 DB는 `ap-northeast-2c`에 둔다. 애플리케이션은 주 DB 엔드포인트에만 읽기·쓰기 요청을 보내며, 주 DB에서 대기 DB로만 동기 복제가 일어난다.
- 실제 운영에서는 Auto Scaling, CloudWatch 경보, 비공개 DB 보안 그룹 및 정기 복구 연습을 함께 적용한다.

### 3. 좋아지는 Well-Architected 기둥과 늘어나는 비용·운영 부담

- **개선되는 기둥:** 신뢰성(Reliability)은 다중 가용 영역, ALB 헬스 체크, RDS 자동 장애 조치로 높아진다. 성능 효율성(Performance Efficiency)은 ALB 분산과 웹 계층의 수평 확장으로 개선된다. 보안(Security)은 웹·DB 계층을 분리한 프라이빗 서브넷과 보안 그룹 규칙으로 강화된다.
- **비용·운영 부담:** ALB 시간·처리 용량 비용, 최소 두 대의 EC2, RDS Multi-AZ의 대기 인스턴스·스토리지 비용이 추가된다. 대상 그룹/오토 스케일링/헬스 체크/장애 조치/배포 절차를 운영하고, 지표와 알림을 지속적으로 조정해야 한다.

### 4. Mermaid 흐름도

```mermaid
flowchart LR
    User[사용자]

    subgraph VPC[VPC]
        direction LR

        ALB[Application Load Balancer<br/>두 퍼블릭 서브넷에 연결]

        subgraph AZA[가용 영역: ap-northeast-2a]
            direction TB

            subgraph AppSubnetA[애플리케이션 프라이빗 서브넷]
                WebA[EC2 웹 서버 A]
            end

            subgraph DBSubnetA[DB 프라이빗 서브넷]
                Primary[(RDS Multi-AZ 주 DB)]
            end
        end

        subgraph AZC[가용 영역: ap-northeast-2c]
            direction TB

            subgraph AppSubnetC[애플리케이션 프라이빗 서브넷]
                WebC[EC2 웹 서버 C]
            end

            subgraph DBSubnetC[DB 프라이빗 서브넷]
                Standby[(RDS Multi-AZ 대기 DB)]
            end
        end
    end

    User -->|HTTPS 주문 요청| ALB
    ALB -->|헬스 체크 통과 요청| WebA
    ALB -->|헬스 체크 통과 요청| WebC
    WebA -->|주문 읽기·쓰기| Primary
    WebC -->|주문 읽기·쓰기| Primary
    Primary -.->|동기 복제| Standby
```

> 대기 DB에는 애플리케이션의 읽기 요청을 보내지 않는다. 대기 DB로 향하는 연결은 위 도식의 주 DB에서 대기 DB로 가는 점선 동기 복제뿐이다.

### 5. draw.io AWS 공식 아이콘 도식 고도화

- 경계: **AWS 리전(ap-northeast-2) → VPC → 가용 영역(ap-northeast-2a·ap-northeast-2c) → 각 가용 영역의 퍼블릭 서브넷·애플리케이션 프라이빗 서브넷·DB 프라이빗 서브넷**; 구성요소: 사용자, Internet Gateway, ALB, Target Group, EC2 웹 서버 2대 이상, Auto Scaling, Security Group, RDS Multi-AZ 주 DB·대기 DB, CloudWatch.
