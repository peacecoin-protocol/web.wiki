# Voucher System API Documentation

## 概要

PCECommunityTokenV9に追加されたVoucherシステムは、Merkle Treeを使用したバウチャーコード配布機能を提供します。発行者はバウチャーキャンペーンを作成し、ユーザーは有効なコードとMerkle Proofを使ってトークンをクレームできます。

## セキュリティ設計

- **バウチャーコード**: 発行者のみが知る秘密情報（ダウンロードファイルで配布）
- **Merkle Root**: コントラクトに登録される公開情報（keccak256(code)のMerkle Tree）
- **クレーム**: ユーザーはコード + Merkle Proofを提出して検証

## コントラクトメソッド

### 1. registerVoucherIssuance

バウチャーキャンペーンを登録します。

```solidity
function registerVoucherIssuance(
    string memory issuanceId,
    string memory _name,
    uint256 _claimAmountPerCode,
    uint256 _claimLimitPerUser,
    uint256 _initialFundsRawAmount,
    uint256 _startTime,
    uint256 _endTime,
    bytes32 _merkleRoot
) external
```

**パラメータ**:
- `issuanceId`: キャンペーンの一意識別子（例: `voucher_1234567890_abc123`）
- `_name`: キャンペーン名（例: `campaign-2025-10-27-01-55`）
- `_claimAmountPerCode`: 1コードあたりのクレーム金額（rawAmount単位）
- `_claimLimitPerUser`: 1ユーザーあたりのクレーム上限回数
- `_initialFundsRawAmount`: キャンペーンに預ける初期資金（rawAmount単位）
- `_startTime`: 開始時刻（Unixタイムスタンプ、0で即時開始）
- `_endTime`: 終了時刻（Unixタイムスタンプ、0で無期限）
- `_merkleRoot`: バウチャーコードのハッシュから生成されたMerkle Root

**使用例**:
```javascript
const codes = ["CODE-1234", "CODE-5678", "CODE-9012"];
const leaves = codes.map(code => ethers.keccak256(ethers.toUtf8Bytes(code)));
const merkleTree = buildMerkleTree(leaves);
const merkleRoot = merkleTree.root;

await communityToken.registerVoucherIssuance(
    "voucher_1234567890_abc",
    "Spring Campaign 2025",
    ethers.parseUnits("100", 18), // 100トークン/コード
    1, // 1人1回まで
    ethers.parseUnits("11000", 18), // 初期資金: 10コード × (100 + metaFee) × 1.1
    Math.floor(Date.now() / 1000), // 現在時刻
    Math.floor(Date.now() / 1000) + 30 * 24 * 60 * 60, // 30日後
    merkleRoot
);
```

**注意事項**:
- 発行者は`_initialFundsRawAmount`分のトークンを持っている必要があります
- トークンはコントラクトに転送され、キャンペーン用にロックされます
- `initialFundsRawAmount`の推奨計算式: `コード数 × (クレーム金額 + メタトランザクション手数料) × 1.1`

---

### 2. claimVoucher

バウチャーコードを使用してトークンをクレームします。

```solidity
function claimVoucher(
    string memory issuanceId,
    string memory code,
    bytes32[] memory proof
) external
```

**パラメータ**:
- `issuanceId`: キャンペーンID
- `code`: バウチャーコード（生の文字列）
- `proof`: Merkle Proof（keccak256(code)を証明するハッシュの配列）

**使用例**:
```javascript
const code = "CODE-1234";
const proof = generateMerkleProof(leaves, code);

await communityToken.claimVoucher(
    "voucher_1234567890_abc",
    code,
    proof
);
```

**検証ロジック**:
1. キャンペーンが有効か（`isActive == true`）
2. 現在時刻が開始〜終了時刻の範囲内か
3. Merkle Proofが正しいか（`MerkleProof.verify(proof, merkleRoot, keccak256(code))`）
4. コードが未使用か
5. ユーザーのクレーム回数が上限以下か
6. 残高が十分か

**イベント**:
```solidity
event VoucherClaimed(
    string indexed issuanceId,
    address indexed claimer,
    string code,
    uint256 amount
);
```

---

### 3. getVoucherIssuance

キャンペーン情報を取得します。

```solidity
function getVoucherIssuance(string memory issuanceId)
    external
    view
    returns (
        string memory issuanceId,
        address owner,
        string memory name,
        uint256 claimAmountPerCode,
        uint256 claimLimitPerUser,
        uint256 startTime,
        uint256 endTime,
        bytes32 merkleRoot,
        bool isActive
    )
```

**使用例**:
```javascript
const issuance = await communityToken.getVoucherIssuance("voucher_1234567890_abc");
console.log("Campaign name:", issuance.name);
console.log("Claim amount:", ethers.formatUnits(issuance.claimAmountPerCode, 18));
console.log("Merkle root:", issuance.merkleRoot);
console.log("Active:", issuance.isActive);
```

---

### 4. getVoucherIssuanceIds

すべてのキャンペーンIDを取得します。

```solidity
function getVoucherIssuanceIds() external view returns (string[] memory)
```

**使用例**:
```javascript
const ids = await communityToken.getVoucherIssuanceIds();
console.log("Total campaigns:", ids.length);

for (const id of ids) {
    const issuance = await communityToken.getVoucherIssuance(id);
    console.log(`${id}: ${issuance.name}`);
}
```

---

### 5. getVoucherFundsInfo

キャンペーンの資金情報を取得します。

```solidity
function getVoucherFundsInfo(string memory issuanceId)
    external
    view
    returns (uint256 remainingAmount, uint256 claimedAmount)
```

**戻り値**:
- `remainingAmount`: 残り資金（displayBalance単位、decimals適用済み）
- `claimedAmount`: クレーム済み金額（displayBalance単位）

**使用例**:
```javascript
const [remaining, claimed] = await communityToken.getVoucherFundsInfo("voucher_1234567890_abc");
console.log("Remaining:", remaining.toString());
console.log("Claimed:", claimed.toString());

// Initial funds = remaining + claimed
const initialFunds = remaining + claimed;
console.log("Initial funds:", initialFunds.toString());
```

**注意**: 戻り値は`rawBalance`から`displayBalance`に変換済みです（`rawBalanceToDisplayBalance()`を使用）

---

### 6. addVoucherFunds

キャンペーンに資金を追加します（オーナーのみ）。

```solidity
function addVoucherFunds(string memory issuanceId, uint256 rawAmount) external
```

**パラメータ**:
- `issuanceId`: キャンペーンID
- `rawAmount`: 追加する金額（rawAmount単位）

**使用例**:
```javascript
// 1000トークンを追加
const decimals = await communityToken.decimals();
const rawAmount = ethers.parseUnits("1000", decimals);

await communityToken.addVoucherFunds("voucher_1234567890_abc", rawAmount);
```

**イベント**:
```solidity
event VoucherFundsAdded(string indexed issuanceId, uint256 rawAmount);
```

---

### 7. withdrawVoucherFunds

キャンペーンから資金を引き出します（オーナーのみ）。

```solidity
function withdrawVoucherFunds(string memory issuanceId, uint256 rawAmount) external
```

**パラメータ**:
- `issuanceId`: キャンペーンID
- `rawAmount`: 引き出す金額（rawAmount単位）

**使用例**:
```javascript
// 500トークンを引き出し
const decimals = await communityToken.decimals();
const rawAmount = ethers.parseUnits("500", decimals);

await communityToken.withdrawVoucherFunds("voucher_1234567890_abc", rawAmount);
```

**制約**:
- 引き出し後も残高が0以上である必要があります

**イベント**:
```solidity
event VoucherFundsWithdrawn(string indexed issuanceId, uint256 rawAmount);
```

---

### 8. terminateVoucherIssuance

キャンペーンを終了します（オーナーのみ）。

```solidity
function terminateVoucherIssuance(string memory issuanceId) external
```

**使用例**:
```javascript
await communityToken.terminateVoucherIssuance("voucher_1234567890_abc");
```

**効果**:
- `isActive`が`false`になり、新規クレームができなくなります
- 既存の資金は残り、引き出し可能です

**イベント**:
```solidity
event VoucherIssuanceTerminated(string indexed issuanceId);
```

---

## Merkle Tree生成ガイド

### JavaScript実装例

```javascript
// 1. バウチャーコードを生成
const codes = [];
for (let i = 0; i < 100; i++) {
    codes.push(generateRandomCode()); // "ABCD-1234" 形式
}

// 2. コードをハッシュ化してleavesを作成
const leaves = codes.map(code => ethers.keccak256(ethers.toUtf8Bytes(code)));

// 3. Leavesをソート
const sortedLeaves = [...leaves].sort((a, b) => {
    return ethers.toBigInt(a) < ethers.toBigInt(b) ? -1 : 1;
});

// 4. Merkle Treeを構築
function buildMerkleTree(sortedLeaves) {
    let currentLevel = sortedLeaves;

    while (currentLevel.length > 1) {
        const nextLevel = [];
        for (let i = 0; i < currentLevel.length; i += 2) {
            if (i + 1 < currentLevel.length) {
                const left = currentLevel[i];
                const right = currentLevel[i + 1];
                const combined = ethers.toBigInt(left) < ethers.toBigInt(right)
                    ? ethers.solidityPackedKeccak256(['bytes32', 'bytes32'], [left, right])
                    : ethers.solidityPackedKeccak256(['bytes32', 'bytes32'], [right, left]);
                nextLevel.push(combined);
            } else {
                nextLevel.push(currentLevel[i]);
            }
        }
        currentLevel = nextLevel;
    }

    return { root: currentLevel[0] };
}

const merkleTree = buildMerkleTree(sortedLeaves);
const merkleRoot = merkleTree.root;

// 5. 各コードのProofを生成
function generateMerkleProof(leaves, code) {
    const hashedCode = ethers.keccak256(ethers.toUtf8Bytes(code));
    const sortedLeaves = [...leaves].sort((a, b) => {
        return ethers.toBigInt(a) < ethers.toBigInt(b) ? -1 : 1;
    });

    let index = sortedLeaves.indexOf(hashedCode);
    if (index === -1) return null;

    const proof = [];
    let currentLevel = sortedLeaves;

    while (currentLevel.length > 1) {
        const nextLevel = [];

        for (let i = 0; i < currentLevel.length; i += 2) {
            if (i === index) {
                if (i + 1 < currentLevel.length) {
                    proof.push(currentLevel[i + 1]);
                }
            } else if (i + 1 === index) {
                proof.push(currentLevel[i]);
            }

            if (i + 1 < currentLevel.length) {
                const left = currentLevel[i];
                const right = currentLevel[i + 1];
                const combined = ethers.toBigInt(left) < ethers.toBigInt(right)
                    ? ethers.solidityPackedKeccak256(['bytes32', 'bytes32'], [left, right])
                    : ethers.solidityPackedKeccak256(['bytes32', 'bytes32'], [right, left]);
                nextLevel.push(combined);
            } else {
                nextLevel.push(currentLevel[i]);
            }
        }

        currentLevel = nextLevel;
        index = Math.floor(index / 2);
    }

    return proof;
}

// 6. コードとProofをユーザーに配布
const codeWithProof = codes.map(code => ({
    code: code,
    proof: generateMerkleProof(leaves, code)
}));
```

---

## セキュリティのベストプラクティス

### 発行者側

1. **コードの保管**
   - 生のコードリストは安全な場所に保管（暗号化推奨）
   - LocalStorageには**ハッシュ化されたコード（leaves）のみ**を保存
   - バックアップを取得（ダウンロード機能を使用）

2. **初期資金の計算**
   ```javascript
   initialFunds = コード数 × (クレーム金額 + メタトランザクション手数料) × 1.1
   ```
   - 1.1倍の余裕を持たせることを推奨

3. **期間設定**
   - 適切な開始・終了時刻を設定
   - テストキャンペーンで動作確認後、本番実施

### ユーザー側

1. **コードの取り扱い**
   - バウチャーコードは1回のみ使用可能
   - 第三者に共有しない

2. **クレーム前の確認**
   - キャンペーンが有効か（`isActive == true`）
   - 現在時刻が有効期間内か
   - 自分のクレーム回数が上限以下か

---

## トラブルシューティング

### よくあるエラー

1. **"Issuance not found"**
   - 存在しないissuanceIdを指定している
   - `getVoucherIssuanceIds()`で有効なIDを確認

2. **"Invalid Merkle proof"**
   - コードが間違っている
   - Proofが正しく生成されていない
   - キャンペーンのMerkle Rootと一致していない

3. **"Code already used"**
   - そのコードは既に使用済み
   - 各コードは1回のみ使用可能

4. **"Claim limit exceeded"**
   - ユーザーのクレーム回数が上限に達している
   - `claimLimitPerUser`を確認

5. **"Insufficient remaining balance"**
   - キャンペーンの残高不足
   - `addVoucherFunds()`で資金を追加

6. **"Not started yet" / "Already ended"**
   - キャンペーンの有効期間外
   - `startTime`と`endTime`を確認

---

## イベント一覧

```solidity
event VoucherIssuanceRegistered(
    string issuanceId,
    address indexed owner,
    string name,
    uint256 claimAmountPerCode,
    uint256 claimLimitPerUser,
    uint256 initialFundsRawAmount,
    uint256 startTime,
    uint256 endTime,
    bytes32 merkleRoot
);

event VoucherClaimed(
    string indexed issuanceId,
    address indexed claimer,
    string code,
    uint256 amount
);

event VoucherFundsAdded(
    string indexed issuanceId,
    uint256 rawAmount
);

event VoucherFundsWithdrawn(
    string indexed issuanceId,
    uint256 rawAmount
);

event VoucherIssuanceTerminated(
    string indexed issuanceId
);
```

---

## まとめ

Voucherシステムを使用することで、以下が実現できます：

- ✅ 安全なバウチャーコード配布（Merkle Proof）
- ✅ オンチェーンでの検証（コントラクトでMerkle Rootを検証）
- ✅ 柔軟なキャンペーン管理（資金追加・引き出し・終了）
- ✅ ユーザー毎のクレーム制限
- ✅ 期間限定キャンペーン

発行者は生のコードを安全に管理し、ユーザーにはコードのみを配布します。オンチェーンではMerkle Proofで検証するため、すべてのコードをコントラクトに保存する必要がなく、ガス効率が良い設計となっています。
