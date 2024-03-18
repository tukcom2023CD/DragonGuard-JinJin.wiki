# 블록체인 기반 깃 랭크 시스템

## 기술 이슈
* [Redis Sorted Set으로 기존 DB 페이징 기반 랭킹 시스템 개선](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Redis-Sorted-Set%EC%9C%BC%EB%A1%9C-%EA%B8%B0%EC%A1%B4-DB-%ED%8E%98%EC%9D%B4%EC%A7%95-%EA%B8%B0%EB%B0%98-%EB%9E%AD%ED%82%B9-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B0%9C%EC%84%A0)
* [Latency 개선을 위한 Kafka 비동기 처리와 dlt 처리](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC%EB%A5%BC-%EC%9C%84%ED%95%9C-Kafka-%EB%8F%84%EC%9E%85%EA%B3%BC-dlt-%EC%B2%98%EB%A6%AC)
* [Github API의 느린 응답 이슈 개선을 위한 스케줄링을 통한 DB 업데이트](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Github-API%EC%9D%98-%EB%8A%90%EB%A6%B0-%EC%9D%91%EB%8B%B5-%EC%9D%B4%EC%8A%88-%EA%B0%9C%EC%84%A0%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81%EC%9D%84-%ED%86%B5%ED%95%9C-DB-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)

## 시스템
* [시스템 기능 요구사항 명세](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B8%B0%EB%8A%A5-%EB%AA%85%EC%84%B8)
* [API 명세](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#api-%EB%AA%85%EC%84%B8)
* [Kafka Topics](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#kafka-topics)
* [Database ERD](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#database-erd)
* [Entity Diagram](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#entity-diagram)
* [시스템 구성도](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%84%B1%EB%8F%84)
* [Cloud Architecture](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#cloud-architecture)
* [CI/CD Flow](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#cicd-flow)
* [Jenkins](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#jenkins)
* [ArgoCD](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#argocd)
* [Grafana Prometheus](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#grafana-prometheus)
* [Test Coverage](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/System#test-coverage)

## Project 컨벤션
* [Git 커밋 메시지 규칙](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Project-%EC%BB%A8%EB%B2%A4%EC%85%98#git-commit-%EA%B7%9C%EC%B9%99)
* [Pull Request 규칙](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Project-%EC%BB%A8%EB%B2%A4%EC%85%98#pr-%EA%B7%9C%EC%B9%99)
* [Branch 규칙](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Project-%EC%BB%A8%EB%B2%A4%EC%85%98#branch-%EA%B7%9C%EC%B9%99)
* [백엔드 code 규칙](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Project-%EC%BB%A8%EB%B2%A4%EC%85%98#%EB%B0%B1%EC%97%94%EB%93%9C-code-%EA%B7%9C%EC%B9%99)
* [iOS code 규칙](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Project-%EC%BB%A8%EB%B2%A4%EC%85%98#ios-code-%EA%B7%9C%EC%B9%99)
* [Android code 규칙](https://github.com/tukcom2023CD/DragonGuard-JinJin/wiki/Project-%EC%BB%A8%EB%B2%A4%EC%85%98#android-code-%EA%B7%9C%EC%B9%99)