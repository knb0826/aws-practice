# 참조 아키텍처 도식

```mermaid
flowchart LR
    User[사용자]
    R53[Route 53]
    CF[CloudFront]
    S3[(S3 버킷)]

    User -->|DNS 조회| R53
    User -->|정적 파일 요청| CF
    CF -->|정적 파일 조회| S3

    subgraph VPC[VPC]
        direction LR

        subgraph PublicSubnet[퍼블릭 서브넷]
            ALB[ALB]
        end

        subgraph PrivateSubnet[프라이빗 서브넷]
            direction TB
            WebA[EC2 웹 서버 A]
            WebB[EC2 웹 서버 B]
        end

        subgraph DBSubnet[데이터베이스 서브넷]
            direction TB
            Primary[(RDS 주 DB)]
            Standby[(RDS 대기 DB)]
        end

        ALB -->|HTTPS 요청 전달| WebA
        ALB -->|HTTPS 요청 전달| WebB
        WebA -->|읽기·쓰기| Primary
        WebB -->|읽기·쓰기| Primary
        Primary -.->|동기 복제| Standby
    end

    User -->|HTTPS 요청| ALB
```
