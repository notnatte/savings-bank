# 🏦 SavingsBank — Foundry Smart Contract

A simple Ethereum savings bank smart contract built with [Foundry](https://book.getfoundry.sh/).

## ✨ Features

| Feature | Details |
|---|---|
| Deposit ETH | Users deposit ETH, tracked per address |
| Withdraw ETH | Users withdraw their own funds only |
| Balance Query | `getBalance(address)` per user |
| Total Balance | `getTotalBalance()` for entire contract |
| Events | `Deposit` and `Withdrawal` events emitted |
| **Bonus** Minimum Deposit | 0.001 ETH minimum per deposit |
| **Bonus** Withdrawal Cooldown | 60-second cooldown between withdrawals |
| **Bonus** Emergency Withdraw | Owner-only escape hatch |

---

## 📁 Project Structure

```
savings-bank/
├── src/
│   └── SavingsBank.sol        # Main contract
├── test/
│   └── SavingsBank.t.sol      # Full test suite (unit + fuzz)
├── script/
│   └── DeploySavingsBank.s.sol # Deployment script
├── foundry.toml               # Foundry configuration
└── README.md
```

---

## 🚀 Quick Start

### 1. Install Foundry

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### 2. Clone & Install Dependencies

```bash
git clone <your-repo-url>
cd savings-bank
forge install
```

### 3. Run Tests

```bash
forge test -v
```

Expected output:
```
[PASS] test_DepositUpdatesBalance()
[PASS] test_DepositEmitsEvent()
[PASS] test_MultipleDepositsAccumulate()
[PASS] test_DepositBelowMinimumReverts()
[PASS] test_ZeroDepositReverts()
[PASS] test_DepositAtMinimumSucceeds()
[PASS] test_WithdrawUpdatesBalance()
[PASS] test_WithdrawEmitsEvent()
[PASS] test_WithdrawMoreThanBalanceReverts()
[PASS] test_WithdrawWithNoBalanceReverts()
[PASS] test_WithdrawZeroReverts()
[PASS] test_FullWithdrawalLeavesZeroBalance()
[PASS] test_WithdrawCooldownPreventsSecondWithdraw()
[PASS] test_WithdrawSucceedsAfterCooldown()
[PASS] test_CooldownRemainingIsAccurate()
[PASS] test_NewUserHasNoCooldown()
[PASS] test_TotalBalanceReflectsDeposits()
[PASS] test_TotalBalanceDecreasesAfterWithdrawal()
[PASS] test_TotalBalanceStartsAtZero()
[PASS] test_MultipleUsersIndependentBalances()
[PASS] test_WithdrawDoesNotAffectOtherUsers()
[PASS] test_MultipleUsersDepositAndWithdraw()
[PASS] test_OwnerEmergencyWithdraw()
[PASS] test_NonOwnerCannotEmergencyWithdraw()
[PASS] test_EmergencyWithdrawOnEmptyContractReverts()
[PASS] test_GetBalanceReturnsZeroForNewUser()
[PASS] test_OwnerSetCorrectly()
[PASS] testFuzz_DepositTracksAmount(uint256)
[PASS] testFuzz_PartialWithdrawCorrectBalance(uint256,uint256)
```

### 4. Run Tests with Gas Report

```bash
forge test --gas-report
```

### 5. Start Local Blockchain (Anvil)

```bash
anvil
```

Anvil will start on `http://127.0.0.1:8545` and provide 10 funded test accounts.

### 6. Deploy to Local Blockchain

In a new terminal (while Anvil is running):

```bash
forge script script/DeploySavingsBank.s.sol \
  --rpc-url http://127.0.0.1:8545 \
  --broadcast \
  -vvvv
```

You should see output like:
```
=========================================
  Deploying SavingsBank
=========================================
  Deployer  : 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
  Chain ID  : 31337
  Balance   : 10000 ETH
=========================================
  Deployment Successful!
  Contract  : 0x5FbDB2315678afecb367f032d93F642f64180aa3
  Owner     : 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
  Min Dep.  : 1000000000000000 wei (0.001 ETH)
  Cooldown  : 60 seconds
=========================================
```

---

## 🧪 Test Coverage

```bash
forge coverage
```

---

## 🔐 Contract Interface

```solidity
// Deposit ETH (min 0.001 ETH)
function deposit() external payable;

// Withdraw your ETH (60s cooldown between withdrawals)
function withdraw(uint256 amount) external;

// Check any user's balance
function getBalance(address user) external view returns (uint256);

// Total ETH in the contract
function getTotalBalance() external view returns (uint256);

// Seconds until user can withdraw again (0 = no cooldown)
function getCooldownRemaining(address user) external view returns (uint256);

// Owner only: drain entire contract in emergency
function emergencyWithdraw() external;
```

---

## 📡 Events

```solidity
event Deposit(address indexed user, uint256 amount);
event Withdrawal(address indexed user, uint256 amount);
event EmergencyWithdraw(address indexed owner, uint256 amount);
```

---

## 🛡️ Security Considerations

- **CEI Pattern**: State changes happen before external calls (prevents reentrancy)
- **Custom Errors**: Gas-efficient error handling
- **Cooldown**: Prevents withdrawal spam / flash loan patterns
- **Minimum Deposit**: Prevents dust attacks

---

## 📄 License

MIT
