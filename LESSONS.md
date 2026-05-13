# 배운 점

> 관찰자 시점. 유틸리티 레이어가 붙는 NFT 컬렉션에서 일반적으로 마주치는 함정.

## Naming 의 함정

### 정규화를 안 하면 "Alice" 와 "alice" 가 다른 이름
컨트랙트 레벨에서 `toLower` (또는 NFC unicode normalization) 없이 예약 검사하면, 같은 이름을 대소문자만 바꿔 우회 가능. 정규화는 **반드시 비교 직전**에 적용.

### 유니코드 / 이모지 정책 미리 결정
이름에 이모지를 허용할지, RTL 텍스트를 허용할지, zero-width character (U+200B 등) 를 허용할지 — 사후에 정책 추가는 깨진다. 처음부터 화이트리스트 권장.

### 가스 폭주
이름 저장은 `string` 컬럼. 매 변경마다 storage write → mint 가스의 수배. 이름 변경 빈도가 높으면 별도 컨트랙트로 분리하거나 off-chain + signature 검증 패턴이 권장됨.

### Censorship 정책
모욕적 / 부적절한 이름 차단 책임은 누구에게? 컨트랙트는 검열 못 함 → 운영 정책으로 hide 또는 `forceRename(tokenId, newName)` 같은 owner-only 함수가 필요할 수 있음.

## Level 의 함정

### 경험치 증가 권한이 너무 넓으면 폭주
"누구나 addExp 호출 가능" 으로 두면 자체 봇으로 무한 레벨업. → 반드시 `onlyMinter` 또는 trusted forwarder.

### 임계치 변경 시 기존 토큰 처리
초기 레벨 임계치를 100 으로 했다가 200 으로 올리고 싶으면, 이미 100 인 토큰을 "1 레벨" 처리할지 "초기 정책 기준 2 레벨" 처리할지 — **storage 에 레벨 자체를 저장**해 두면 안전. 매번 임계치 lookup 하는 방식은 위험.

## Currency 의 함정

### Internal balance 의 transferability
NFT 안의 internal currency 는 NFT 와 함께 이동? 아니면 별도? 같이 이동이면 NFT 거래 시 잔액도 함께 → 가치 평가가 복잡. 별도면 사용자가 명시적으로 withdraw 후 NFT 만 판매.

### 별도 ERC-20 의 경우 NFT 와 lifecycle 분리
NFT 가 burn 돼도 토큰은 남는다. 반대도 마찬가지. 두 lifecycle 의 비대칭이 부정합을 만든다 → 명확한 정책 + 문서화 필요.

## Hardhat / 배포의 함정

### `PRIVATE_KEY` 를 코드에 inline
```js
const PRIVATE_KEY_POLYGON = '';  // ← 빈 string. .env 권장
```

코드에 직접 적힌 private key 는 한 번이라도 commit 되면 영구 노출. **반드시 `.env` + `.gitignore` + dotenv**.

### Mumbai RPC 의 불안정
`rpc-mumbai.maticvigil.com` 같은 public RPC 는 자주 timeout / rate limit. → Alchemy / QuickNode / Infura 같은 유료 RPC 가 안정적. 학습 단계에서만 public RPC.

### `defaultNetwork: "development"` 의 의미
`development` 네트워크가 Hardhat 의 in-memory 가 아니라 `http://127.0.0.1:7545` (Ganache) 를 가리키도록 설정되어 있으면, 로컬에 Ganache 가 띄워져 있지 않으면 모든 명령 실패. 일반적으로 `hardhat`(in-memory) 를 default 로 두는 게 무난.

## operator-filter-registry 의 함정

### 2024 이후 OpenSea enforcement 완화
도입했다가 향후 마켓플레이스 정책 변경 시 다시 빼야 할 수 있다. 새 프로젝트에서는 도입 신중.

### `safeTransferFrom` 두 변종 모두 override 필요
한 변종만 override 하면 필터 우회 가능. **세 변종 (`transferFrom`, `safeTransferFrom(...)`, `safeTransferFrom(...)` with data) 모두**.

## 일반화 가능한 교훈

1. **유틸리티 레이어는 모듈 분리** — testability + 업그레이드 단위
2. **이름/경험치/잔액 같은 사용자 visible state 는 변경 권한을 좁게** — 폭주 방지
3. **`.env` 가드는 NFT 프로젝트에서 가장 빈번한 사고 원인** — 첫날부터 정착
4. **마켓플레이스 정책에 의존하는 코드는 fragility 가 높다** — operator-filter 가 대표

---

> TODO: 이 컬렉션의 실제 운영에서 마주친 사고/배운 점이 있다면 1인칭으로 추가.
