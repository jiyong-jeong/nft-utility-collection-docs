# 스택

## 컨트랙트 측

- **Solidity 0.8.17** — 오버플로 체크 내장 버전. 이전 SafeMath 패턴 불필요
- **Hardhat 2.x** — 컴파일 / 테스트 / 배포
- **OpenZeppelin Contracts 4.6.x** — `ERC721`, `Ownable`, `AccessControl` 등 표준
- **operator-filter-registry 1.4.x** — OpenSea royalty 강제 (선택, 2024+ 신규에서는 신중)
- **truffle-assertions** — 테스트 assert helper (Hardhat 의 chai matcher 와 병행)

## 테스트 / 배포 도구

- **`@nomicfoundation/hardhat-toolbox`** — chai matcher + ethers + waffle 등 묶음
- **Hardhat in-memory chain** (`hardhat` network) — 단위 테스트
- **Ganache** (`http://127.0.0.1:7545`) — 일부 워크플로에서 사용. 신규 프로젝트는 굳이 도입할 필요 없음

## 네트워크

| 네트워크 | RPC 예시 | 용도 |
|---|---|---|
| `hardhat` (in-memory) | — | 단위 테스트 |
| `localhost` | `http://127.0.0.1:8545` | Hardhat node |
| `mumbai` | `https://rpc-mumbai.maticvigil.com` | Polygon testnet |
| `polygon` | Alchemy/Infura/QuickNode | mainnet |

**중요:** mainnet 배포에 사용할 private key 는 `.env` + dotenv 로 로드, **절대 hardhat.config.js 에 inline 금지**.

## .env 권장 골격

```
PRIVATE_KEY_POLYGON=
ALCHEMY_API_KEY_POLYGON=
ETHERSCAN_API_KEY=
POLYGONSCAN_API_KEY=
```

## 의존성 트리에서 주의

- `openzeppelin-solidity` (구 패키지명) 와 `@openzeppelin/contracts` (현재 표준) 가 혼재할 수 있음. 신규 프로젝트는 `@openzeppelin/contracts` 만 사용 권장
- `truffle-assertions` 는 Hardhat 환경에서도 동작하지만, 최신 흐름은 chai matcher (`expect(tx).to.be.revertedWith(...)`) 로 통일

## 모니터링 / 운영

- **Tenderly / Hardhat Network Tracker** — 운영 트랜잭션 디버깅
- **Polygonscan** — 컨트랙트 verify, 이벤트 추적
- **Dune** — 분석 대시보드

## 대안 스택

| 도구 | 강점 |
|---|---|
| Foundry | Solidity 로 테스트 작성, 빠른 테스트 루프 |
| Brownie | Python 기반 (Solidity 가 아닌 다른 언어 선호 시) |
| Remix | 학습/프로토타입. 운영용 아님 |

신규 프로젝트는 Foundry 가 점점 표준화되는 흐름이지만, OpenZeppelin / 마켓플레이스 SDK 호환성 측면에서 Hardhat 의 ecosystem 이 여전히 가장 풍부.
