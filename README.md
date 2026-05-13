# NFT 유틸리티 컬렉션 (게이미피케이션 테마) — 컨트랙트 노트

> Polygon (mainnet + Mumbai 테스트넷) 위에 배포되는 ERC-721 기반 NFT 컬렉션의 일반 패턴 정리. 단순 collectible 이 아니라 **이름 부여, 레벨, 토큰 내장 currency, 아이템 메타데이터** 같은 유틸리티 레이어를 함께 가지는 형태에서 도출되는 관찰자 시점 문서.

**카테고리:** 게이미피케이션 요소가 있는 NFT 유틸리티 컬렉션
**스택:** Solidity 0.8.17, Hardhat, OpenZeppelin, operator-filter-registry
**눈여겨볼 지점:**
- 단일 ERC-721 컨트랙트가 아닌 **여러 모듈** (`Naming`, `Level`, `Currency`, 아이템) 합성
- 이름 예약(name reservation) 패턴 — 동일 이름 중복 방지를 컨트랙트 레벨에서 강제
- `operator-filter-registry` 사용 — OpenSea 의 royalty 강제 정책에 대응하는 일반화된 패턴

## 목차

- [아키텍처](./ARCHITECTURE.md) — 모듈 분해와 합성 방식
- [배운 점](./LESSONS.md) — 유틸리티 NFT 에서 일반적으로 마주치는 함정
- [스택](./STACK.md) — Solidity / Hardhat / Polygon 셋업
