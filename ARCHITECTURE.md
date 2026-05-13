# 아키텍처

## 모듈 분해

이 카테고리의 컬렉션은 단일 contract 가 모든 책임을 갖지 않는다. 별도 책임 단위로 분리:

```
┌─────────────────────────────────────┐
│   <Collection> (ERC-721 main)       │
│   - mint, transfer, ownerOf         │
│   - operator-filter-registry 통합     │
└─────────────────────────────────────┘
        │ inherits / composes
        ├──► Naming      이름 부여 + 예약
        ├──► Level       레벨업/경험치
        ├──► Currency    토큰 내장 currency (자체 ERC-20 또는 internal balance)
        └──► <Item>      아이템 메타데이터 (예: 운동 기구류)
```

각 모듈은 **독립된 storage 와 logic** 을 갖고, main contract 에서 inherit 또는 composition.

## Naming 모듈의 핵심 패턴

```solidity
mapping (uint256 => string) private _tokenName;     // tokenId → 이름
mapping (string => bool)  private _nameReserved;    // 정규화된 이름 → 예약 상태

function toLower(string memory) internal pure;       // 정규화 헬퍼

function changeName(uint256 tokenId, string memory newName) public {
    // 1. newName 이 유효한지 (길이, 허용 문자)
    // 2. 정규화(`toLower`) 후 이미 예약돼 있는지 검사
    // 3. 이전 이름 unreserve, 새 이름 reserve
    // 4. _tokenName[tokenId] = newName;
    // 5. NameChange 이벤트 emit
}
```

**핵심 결정 포인트:**
- 이름은 **정규화된 형태**로 예약 비교 (`toLower`)
- raw 표시는 사용자가 입력한 그대로 저장 (대문자/특수문자 보존)
- 유니코드 / 이모지를 허용할지 = 별도 정책 결정

## Level 모듈의 핵심 패턴

- 경험치(`exp`) 또는 레벨(`level`) 을 tokenId 별 mapping
- 경험치 증가 권한이 누구에게 있는지가 **가장 큰 설계 결정**:
  - mint 시점에 0
  - 게임/이벤트 컨트랙트만 증가 가능 (`onlyMinterRole` 또는 trusted forwarder)
  - 사용자가 직접 증가시킬 수 없도록 strict access control

## Currency 모듈의 두 가지 방식

1. **별도 ERC-20** — 자체 토큰을 별도 contract 로. NFT 가 그 토큰을 spend
2. **internal balance** — NFT 안에 `mapping (uint256 => uint256) balance` 형태로 ledger

후자가 단순하지만 외부 시장과 분리됨. 전자는 외부 유동성 가능하지만 복잡도 + 컴플라이언스 부담.

## operator-filter-registry 통합

```solidity
import "operator-filter-registry/src/DefaultOperatorFilterer.sol";

contract Collection is ERC721, DefaultOperatorFilterer, ... {
    function transferFrom(address from, address to, uint256 tokenId)
        public override onlyAllowedOperator(from) {
        super.transferFrom(from, to, tokenId);
    }
    // safeTransferFrom 두 변종도 동일 패턴
}
```

OpenSea 등의 marketplace 가 royalty 정책을 강제할 때 사용. **2022~2023 NFT 컬렉션의 사실상 표준**이었으나, OpenSea 가 이후 enforcement 를 완화 → 현재는 deprecated 추세.

## 데이터 흐름 (사용자 mint → naming → level up)

```
사용자 (mint) ──► Collection.mint() ──► ERC-721 tokenId 생성
                                            │
                                            └─► Level: tokenId 의 exp/level 초기화

사용자 (이름 변경) ──► Collection.changeName(tokenId, "...")
                          │
                          └─► Naming: 정규화 + 예약 검사 → 이름 저장 → emit NameChange

게임 컨트랙트 (배틀 결과) ──► Collection.addExp(tokenId, delta)
                                  │
                                  └─► Level: exp += delta, 레벨 임계치 시 levelUp
```

## 배포 환경

- **Mumbai (Polygon testnet)** — `rpc-mumbai.maticvigil.com` 같은 public RPC 가 학습/검증용
- **Polygon mainnet** — 운영. private key 는 `.env` + `dotenv` 로드 (절대 hardhat.config.js 에 inline 금지)

## 설계 결정 요약

| 결정 | 일반적 권장 |
|---|---|
| 모듈 분리 vs 단일 contract | 모듈 분리. testability + 업그레이드 단위 |
| Naming 정규화 정책 | 소문자 + 길이/문자 화이트리스트 |
| Currency 방식 | 컬렉션이 작으면 internal, 외부 유동성 필요 시 ERC-20 |
| operator filter | 2024 이후 신규 프로젝트는 도입 안 함도 한 선택지 |
