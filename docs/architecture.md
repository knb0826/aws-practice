# 참조 아키텍처 도식 (Amazon EKS 적용)

Amazon EKS 기반 컨테이너 오케스트레이션 구조입니다. ALB는 AWS Load Balancer Controller가 Kubernetes Ingress 리소스를 감지해 구성하며, 트래픽은 Service를 거쳐 웹 애플리케이션 Pod로 전달됩니다.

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
            ALB[Application Load Balancer]
        end

        subgraph PrivateSubnet[프라이빗 서브넷]
            direction TB

            subgraph EKS[EKS 클러스터]
                direction LR
                Ingress[Kubernetes Ingress]
                Service[ClusterIP Service]

                subgraph NodeGroup[관리형 노드 그룹]
                    direction TB
                    PodA[웹 애플리케이션 Pod A]
                    PodB[웹 애플리케이션 Pod B]
                end

                Controller[AWS Load Balancer Controller]
                Ingress -->|트래픽 라우팅 규칙| Service
                Service -->|부하 분산| PodA
                Service -->|부하 분산| PodB
                Controller -.->|Ingress 감지 및 ALB 구성| ALB
            end
        end

        subgraph DBSubnet[데이터베이스 프라이빗 서브넷]
            direction TB
            Primary[(RDS 주 DB)]
            Standby[(RDS 대기 DB)]
        end

        ALB -->|HTTPS 요청 전달| Service
        PodA -->|읽기·쓰기| Primary
        PodB -->|읽기·쓰기| Primary
        Primary -.->|동기 복제| Standby
    end

    User -->|HTTPS 요청| ALB
```
