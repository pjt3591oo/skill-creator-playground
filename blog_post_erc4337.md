# 이더리움 계정 추상화(Account Abstraction) ERC-4337 완벽 가이드: 블록체인 UX 혁명의 시작

블록체인을 처음 사용하려면 지갑을 만들고, 시드 구문(Seed Phrase, 12~24개 단어로 구성된 복구 키)을 백업하고, 가스비를 위해 ETH를 미리 구매해야 합니다. 이 복잡한 과정은 수많은 잠재 사용자를 블록체인 밖으로 밀어냈습니다. **계정 추상화(Account Abstraction)**는 바로 이 문제를 해결하기 위해 등장한 이더리움의 핵심 업그레이드입니다.

ERC-4337은 2023년 이더리움 메인넷에 도입된 이후 빠르게 성장하여, 2026년 현재 **4,000만 개 이상의 스마트 계정**이 배포되고 **1억 7,000만 건 이상의 UserOperation**이 처리되었습니다. 이 글에서는 ERC-4337의 핵심 개념부터 아키텍처, 실제 활용 사례, 그리고 최신 동향인 EIP-7702까지 폭넓게 다루겠습니다.

## 계정 추상화란 무엇인가?

이더리움에는 두 가지 종류의 계정이 있습니다:

- **EOA(Externally Owned Account, 외부 소유 계정)**: 개인키(Private Key)로 제어되는 일반 지갑. MetaMask 같은 지갑이 이에 해당합니다
- **CA(Contract Account, 컨트랙트 계정)**: 스마트 컨트랙트 코드로 제어되는 계정. 프로그래밍된 로직에 따라 동작합니다

기존 이더리움에서는 모든 트랜잭션이 반드시 EOA에서 시작되어야 했습니다. 이는 곧 "개인키 하나를 잃으면 모든 자산을 잃는다"는 치명적인 한계를 의미합니다.

**계정 추상화(Account Abstraction)**는 이 두 계정 유형의 경계를 허물어, 스마트 컨트랙트 자체가 트랜잭션을 시작하고 검증할 수 있도록 만드는 기술입니다. 쉽게 말해, 지갑 자체를 "프로그래밍 가능한 스마트 지갑"으로 업그레이드하는 것입니다.

## ERC-4337 아키텍처: 어떻게 작동하는가?

ERC-4337의 가장 큰 특징은 **이더리움 합의 계층(Consensus Layer)을 변경하지 않고** 계정 추상화를 구현한다는 점입니다. 이를 가능하게 하는 핵심 구성 요소를 살펴보겠습니다.

### UserOperation (사용자 작업)

UserOperation은 기존 트랜잭션을 대체하는 **의사 트랜잭션(Pseudo-Transaction) 객체**입니다. 사용자의 의도(어떤 컨트랙트를 호출할지, 어떤 데이터를 보낼지)를 담고 있으며, 기존 트랜잭션과 달리 프로그래밍 가능한 인증 방식을 사용합니다.

### Bundler (번들러)

번들러는 여러 개의 UserOperation을 수집하여 **하나의 트랜잭션으로 묶어** 블록체인에 제출하는 노드입니다. 기존의 채굴자/검증자 역할과 유사하지만, UserOperation 전용 대체 멤풀(Alt Mempool)을 모니터링한다는 점이 다릅니다.

### EntryPoint (진입점 컨트랙트)

EntryPoint는 ERC-4337의 핵심이 되는 **싱글톤 스마트 컨트랙트(Singleton Smart Contract, 블록체인에 단 하나만 존재하는 컨트랙트)**입니다. 번들러로부터 받은 UserOperation을 검증하고 실행하며, 가스비를 정산하는 역할을 합니다.

### Paymaster (페이마스터)

페이마스터는 **가스비를 대납**해주는 선택적 컨트랙트입니다. 덕분에 사용자는 ETH 없이도 트랜잭션을 실행하거나, USDC·USDT 같은 ERC-20 토큰으로 가스비를 지불할 수 있습니다.

### 전체 동작 흐름

```
사용자 → UserOperation 생성
         ↓
    Alt Mempool (대체 멤풀)
         ↓
    Bundler (번들러)
    - 여러 UserOperation을 하나로 묶음
         ↓
    EntryPoint 컨트랙트
    - UserOperation 검증
    - Paymaster 확인 (선택)
    - 스마트 계정으로 실행 전달
         ↓
    Smart Contract Wallet (스마트 지갑)
    - 실제 트랜잭션 실행
```

## ERC-4337이 가져오는 핵심 변화

계정 추상화는 단순한 기술 개선이 아니라, 블록체인 사용자 경험의 **패러다임 전환**을 의미합니다.

### 1. 가스비 없는 트랜잭션 (Gasless Transaction)

페이마스터를 통해 DApp이 사용자의 가스비를 대신 지불할 수 있습니다. 사용자는 ETH를 보유하지 않아도 서비스를 이용할 수 있으며, 이는 Web2 수준의 온보딩 경험을 가능하게 합니다.

```
[기존 방식]
서비스 가입 → ETH 구매 → 지갑 전송 → 가스비 지불 → 서비스 이용

[ERC-4337 방식]
서비스 가입 → 바로 서비스 이용 (가스비는 DApp이 대납)
```

### 2. 배치 트랜잭션 (Batch Transaction)

여러 작업을 **하나의 트랜잭션으로 묶어** 실행할 수 있습니다. 예를 들어 DEX(탈중앙화 거래소)에서 토큰을 스왑할 때, 기존에는 "승인(Approve)" → "스왑(Swap)" 두 번의 트랜잭션이 필요했지만, 배치 트랜잭션으로 한 번에 처리할 수 있습니다.

### 3. 소셜 리커버리 (Social Recovery)

시드 구문을 잃어버려도 자산을 복구할 수 있습니다. 미리 지정한 신뢰할 수 있는 연락처(가디언)를 통해 계정을 복구하는 메커니즘을 스마트 컨트랙트 수준에서 구현할 수 있습니다.

### 4. 다중 서명 및 지출 한도 설정

단일 개인키 방식을 넘어 **다중 서명(Multi-Sig)**, **일일 지출 한도**, **시간 잠금(Time-Lock)** 등 다양한 보안 정책을 지갑 수준에서 프로그래밍할 수 있습니다. 은행 계좌처럼 세밀한 보안 제어가 가능해지는 것입니다.

## EIP-7702: Pectra 업그레이드와 계정 추상화의 진화

2025년 5월 7일, 이더리움 Pectra 업그레이드와 함께 도입된 **EIP-7702**는 계정 추상화를 한 단계 더 발전시켰습니다.

### EIP-7702의 핵심

EIP-7702는 기존 EOA가 **스마트 컨트랙트 코드를 임시로 위임받아 실행**할 수 있도록 하는 새로운 트랜잭션 타입을 도입합니다. 핵심 차이점은 다음과 같습니다:

| 비교 항목 | ERC-4337 | EIP-7702 |
|-----------|----------|----------|
| **구현 방식** | 별도 스마트 계정 배포 필요 | 기존 EOA 주소 그대로 사용 |
| **주소 변경** | 새 스마트 계정 주소 생성 | 기존 주소 유지 |
| **프로토콜 변경** | 불필요 (애플리케이션 레벨) | 필요 (프로토콜 레벨) |
| **활용 범위** | 독립적인 스마트 지갑 시스템 | EOA에 스마트 기능 부여 |

### ERC-4337과 EIP-7702는 대체가 아닌 보완 관계

EIP-7702는 ERC-4337을 대체하는 것이 아니라 **보완하는 관계**입니다. EIP-7702로 EOA에 스마트 기능을 부여하면서도, ERC-4337의 번들러·페이마스터 인프라를 그대로 활용할 수 있습니다. Circle은 이미 EIP-7702를 활용한 **가스비 없는 USDC 전송** 기능을 구현했습니다.

## 프로젝트에 ERC-4337 구축하기: 개발 실전 가이드

계정 추상화를 실제 프로젝트에 도입하려면 어떤 것들을 준비해야 할까요? 구축에 필요한 핵심 구성 요소와 개발 방법을 단계별로 살펴보겠습니다.

### Step 1: 스마트 계정 컨트랙트 개발

ERC-4337의 출발점은 **스마트 계정(Smart Account) 컨트랙트**입니다. 이더리움 재단에서 제공하는 레퍼런스 구현체인 `SimpleAccount.sol`을 기반으로 시작할 수 있습니다.

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity ^0.8.23;

import "@account-abstraction/contracts/core/BaseAccount.sol";
import "@openzeppelin/contracts/proxy/utils/UUPSUpgradeable.sol";

contract MySmartAccount is BaseAccount, UUPSUpgradeable {
    address public owner;
    IEntryPoint private immutable _entryPoint;

    constructor(IEntryPoint entryPoint_) {
        _entryPoint = entryPoint_;
    }

    // EntryPoint가 호출하는 검증 함수
    function _validateSignature(
        PackedUserOperation calldata userOp,
        bytes32 userOpHash
    ) internal view override returns (uint256 validationData) {
        // 서명 검증 로직 구현
        bytes32 hash = MessageHashUtils.toEthSignedMessageHash(userOpHash);
        if (owner != ECDSA.recover(hash, userOp.signature))
            return SIG_VALIDATION_FAILED;
        return SIG_VALIDATION_SUCCESS;
    }

    // 트랜잭션 실행 함수
    function execute(
        address dest, uint256 value, bytes calldata data
    ) external {
        _requireFromEntryPoint();
        (bool success, ) = dest.call{value: value}(data);
        require(success, "execution failed");
    }
}
```

핵심 구현 포인트:
- `_validateSignature()`: EntryPoint가 UserOperation 검증 시 호출하는 함수로, 서명이 유효한지 확인합니다
- `execute()`: 검증 통과 후 실제 트랜잭션을 실행하는 함수입니다
- `AccountFactory` 컨트랙트도 함께 배포하여 새 스마트 계정을 생성하는 팩토리 패턴을 구현합니다

### Step 2: 번들러(Bundler) 인프라 구성

번들러는 UserOperation을 수집하여 EntryPoint에 전달하는 핵심 인프라입니다. **직접 운영**하거나 **서비스 제공자**를 활용할 수 있습니다.

**서비스 제공자 활용 (권장):**

| 제공자 | 특징 | 적합한 경우 |
|--------|------|-------------|
| **Alchemy** | Account Kit 통합, 안정적인 인프라 | 대규모 프로덕션 환경 |
| **ZeroDev** | ERC-4337 + EIP-7702 모두 지원, 멀티 프로바이더 샤딩 | 유연한 인프라 구성 |
| **Biconomy** | 모듈식 SDK, 비수탁(Non-Custodial) 방식 | 빠른 프로토타이핑 |
| **Stackup** | Userop.js 라이브러리, 경량 통합 | TypeScript 기반 프로젝트 |

```typescript
// ZeroDev SDK 예시: 스마트 계정 생성 및 UserOperation 전송
import { createKernelAccount, createKernelAccountClient } from "@zerodev/sdk";
import { createPublicClient, http } from "viem";
import { sepolia } from "viem/chains";

// 1. Public Client 생성
const publicClient = createPublicClient({
  chain: sepolia,
  transport: http("YOUR_RPC_URL"),
});

// 2. 스마트 계정 생성
const account = await createKernelAccount(publicClient, {
  plugins: { sudo: ecdsaValidator },
  entryPoint,
});

// 3. Account Client 생성 (번들러 연결)
const kernelClient = createKernelAccountClient({
  account,
  chain: sepolia,
  bundlerTransport: http("YOUR_BUNDLER_URL"),
});

// 4. UserOperation 전송
const txHash = await kernelClient.sendTransaction({
  to: "0x...",
  value: 0n,
  data: "0x...",
});
```

### Step 3: 페이마스터(Paymaster) 설정

가스비 대납 기능을 구현하려면 페이마스터를 설정해야 합니다. 두 가지 방식이 있습니다:

**1. Verifying Paymaster (검증형)**: 서비스 제공자가 가스비를 스폰서합니다. DApp 운영자가 사용자의 가스비를 대납하고 싶을 때 사용합니다.

**2. ERC-20 Paymaster (토큰 결제형)**: 사용자가 ETH 대신 USDC, USDT 등의 ERC-20 토큰으로 가스비를 지불합니다.

```typescript
// Biconomy SDK: 페이마스터를 통한 가스비 스폰서링
import { createSmartAccountClient } from "@biconomy/account";

const smartAccount = await createSmartAccountClient({
  signer: walletSigner,
  bundlerUrl: "YOUR_BUNDLER_URL",
  paymasterUrl: "YOUR_PAYMASTER_URL", // 페이마스터 엔드포인트
});

// 가스비 스폰서된 트랜잭션 전송
const tx = await smartAccount.sendTransaction({
  to: contractAddress,
  data: encodedFunctionData,
}, {
  paymasterServiceData: { mode: "SPONSORED" }, // DApp이 가스비 대납
});
```

### Step 4: 프론트엔드 통합

최종적으로 프론트엔드에서 스마트 지갑을 사용자에게 제공합니다. 전체 통합 아키텍처는 다음과 같습니다:

```
[프론트엔드 (React/Next.js)]
    │
    ├── SDK 연동 (ZeroDev / Biconomy / Alchemy Account Kit)
    │     ├── 스마트 계정 생성 및 관리
    │     ├── UserOperation 생성
    │     └── 소셜 로그인 연동 (선택)
    │
    ├── 번들러 (Bundler RPC)
    │     └── UserOperation 제출 및 상태 조회
    │
    └── 페이마스터 (Paymaster RPC)
          └── 가스비 스폰서링 / ERC-20 결제
              │
              ▼
    [EntryPoint 컨트랙트 (온체인)]
              │
              ▼
    [스마트 계정 컨트랙트 (온체인)]
```

### 구축 시 체크리스트

프로젝트에 ERC-4337을 도입할 때 확인해야 할 항목을 정리합니다:

- [ ] **스마트 계정 컨트랙트**: 커스텀 개발 또는 검증된 구현체(Safe, Kernel 등) 채택
- [ ] **EntryPoint 주소 확인**: 배포 대상 체인의 공식 EntryPoint 컨트랙트 주소 확인 (v0.7 권장)
- [ ] **번들러 인프라**: 자체 운영 또는 서비스 제공자(Alchemy, ZeroDev 등) 선택
- [ ] **페이마스터 설정**: 가스비 정책 결정 (스폰서링 / ERC-20 결제 / 미사용)
- [ ] **SDK 선택**: 프로젝트 기술 스택에 맞는 SDK 선정
- [ ] **테스트넷 검증**: Sepolia 등 테스트넷에서 전체 플로우 검증
- [ ] **보안 감사(Audit)**: 커스텀 스마트 계정 컨트랙트의 보안 감사 수행
- [ ] **지원 체인 확인**: 배포 대상 L2(Arbitrum, Optimism, Base 등)의 ERC-4337 지원 여부 확인

## 앞으로의 전망: 네이티브 계정 추상화

이더리움 개발자 커뮤니티는 2026년 하반기 예정된 **Hegota 업그레이드**에서 **EIP-8141(Frame Transactions)**을 통한 **네이티브 계정 추상화**를 목표로 하고 있습니다. 이는 계정 추상화를 프로토콜 수준에서 완전히 통합하는 것으로, ERC-4337 → EIP-7702 → 네이티브 AA로 이어지는 점진적 발전의 최종 단계입니다.

업계에서는 ERC-4337과 EIP-7702의 결합으로 2025년 말까지 **2억 개 이상의 스마트 계정** 생성을 전망하고 있으며, 이는 블록체인 대중화의 결정적인 전환점이 될 것으로 보입니다.

## 마무리

ERC-4337 계정 추상화는 "블록체인은 어렵다"는 고정관념을 깨는 핵심 기술입니다. 가스비 대납, 배치 트랜잭션, 소셜 리커버리, 다중 서명 등의 기능은 Web2 수준의 사용자 경험을 블록체인 위에서 구현할 수 있게 해줍니다.

ERC-4337이 인프라를 구축했고, EIP-7702가 기존 지갑으로의 확장을 열었으며, 네이티브 AA가 최종 완성을 향해 나아가고 있습니다. 블록체인 개발자라면 계정 추상화는 더 이상 선택이 아닌 필수로 자리잡아가고 있으니, 지금부터 관련 기술 스택을 학습하시기를 권합니다.

## 자주 묻는 질문

### Q. ERC-4337을 사용하면 기존 MetaMask 지갑을 바꿔야 하나요?

아닙니다. ERC-4337은 기존 EOA 지갑을 대체하는 것이 아니라, 새로운 스마트 계정 옵션을 추가하는 것입니다. 기존 MetaMask 지갑은 그대로 사용할 수 있으며, EIP-7702를 통해 기존 EOA에도 스마트 계정 기능을 부여할 수 있습니다. Safe, Biconomy, ZeroDev 등의 프로젝트에서 ERC-4337 기반 스마트 지갑을 제공하고 있습니다.

### Q. 계정 추상화가 보안에 미치는 영향은 무엇인가요?

계정 추상화는 보안을 **강화**하는 방향으로 작용합니다. 기존 EOA는 하나의 개인키에 모든 것이 의존되어 키 분실 시 자산을 영구히 잃게 되지만, 스마트 계정은 다중 서명, 소셜 리커버리, 지출 한도 설정 등 프로그래밍 가능한 보안 정책을 적용할 수 있습니다. 다만 스마트 컨트랙트 취약점이 새로운 공격 벡터가 될 수 있으므로, 감사(Audit)를 받은 검증된 구현체를 사용하는 것이 중요합니다.

### Q. ERC-4337 기반 DApp을 개발하려면 어디서 시작해야 하나요?

공식 문서(docs.erc4337.io)에서 기본 개념과 아키텍처를 먼저 학습한 후, Alchemy의 Account Kit, Biconomy SDK, ZeroDev SDK 등의 개발 도구를 활용하면 비교적 빠르게 시작할 수 있습니다. Stackup과 QuickNode에서도 번들러 인프라와 함께 상세한 튜토리얼을 제공하고 있으니 참고하시기 바랍니다.

---

**태그:** #이더리움 #계정추상화 #ERC4337 #AccountAbstraction #스마트지갑 #EIP7702 #블록체인UX #가스비대납 #스마트컨트랙트개발 #Web3

> **참고 자료**
> - [Account Abstraction - Ethereum.org](https://ethereum.org/roadmap/account-abstraction/)
> - [ERC-4337 공식 문서](https://docs.erc4337.io/)
> - [Account Abstraction on Ethereum: From ERC-4337 to EIP-7702](https://www.turnkey.com/blog/account-abstraction-erc-4337-eip-7702)
> - [ERC-4337 Architecture - erc4337.io](https://www.erc4337.io/docs/understanding-ERC-4337/architecture)
> - [Pectra Upgrade & EIP-7702 - Circle](https://www.circle.com/blog/how-the-pectra-upgrade-is-unlocking-gasless-usdc-transactions-with-eip-7702)
> - [Native Account Abstraction: EIP-8141 - CCN](https://www.ccn.com/education/crypto/ethereum-eip8141-native-account-abstraction-frame-transactions/)
> - [eth-infinitism/account-abstraction - GitHub (공식 레퍼런스 구현)](https://github.com/eth-infinitism/account-abstraction)
> - [Top ERC-4337 Account Abstraction SDKs Guide](https://goldrush.dev/guides/the-ultimate-guide-to-top-erc-4337-account-abstraction-sdks/)
> - [ERC-4337 Smart Account Tutorial - QuickNode](https://www.quicknode.com/guides/ethereum-development/wallets/account-abstraction-and-erc-4337-pt-2)
