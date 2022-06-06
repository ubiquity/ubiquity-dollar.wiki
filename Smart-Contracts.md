# Smart Contracts

Below you will find a brief descriptive overview for each of the primary smart contracts in Ubiquity's algorithmic dollar protocol, along with hyperlinks to their source code on Github.

## Proxy Yield Aggregator Beta

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/YieldProxy.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/YieldProxy.sol)] [[[etherscan](https://etherscan.io/address/0x580f30316562448f4642bd33fb44f2ca1bc0cc1e)](https://etherscan.io/address/0x580f30316562448f4642bd33fb44f2ca1bc0cc1e)]**

Our initial deployment of the [[Proxy Yield Aggregator](https://www.notion.so/Introducing-the-Ubiquity-Proxy-Yield-Aggregator-9fd7b76de1cb4b3c9244b4188adc57ca)](https://www.notion.so/Introducing-the-Ubiquity-Proxy-Yield-Aggregator-9fd7b76de1cb4b3c9244b4188adc57ca), which does not understand the concept of the global system debt clock (the current rate of depreciation for uAR tokens) and does not tokenize the user's position upon deposit.

## Ubiquity Dollar Core Contracts

### **ABDKTest.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/ABDKTest.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/ABDKTest.sol)]**

Imports the ABDKMathQuad library, a Solidity library of mathematical functions which utilize IEEE 754 quadruple-precision binary floating-point numbers (created by [[ABDK](https://abdk.consulting/)](https://abdk.consulting/)), to define max() and add() functions.

### **Bonding.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/Bonding.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/Bonding.sol)] [[[etherscan](https://etherscan.io/address/0x831e3674Abc73d7A3e9d8a9400AF2301c32cEF0C)](https://etherscan.io/address/0x831e3674Abc73d7A3e9d8a9400AF2301c32cEF0C)]**

Deprecated contract for bonding deposits, withdrawals and minting. See BondingV2.sol for the upgraded contract.

### **BondingV2.sol**

[[Bonding v2 Upgrade](https://www.notion.so/Bonding-v2-Upgrade-e128091627584820a0051da1114b7667)](https://www.notion.so/Bonding-v2-Upgrade-e128091627584820a0051da1114b7667)

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingV2.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingV2.sol)] [[[etherscan](https://etherscan.io/address/0xc251ecd9f1bd5230823f9a0f99a44a87ddd4ca38)](https://etherscan.io/address/0xc251ecd9f1bd5230823f9a0f99a44a87ddd4ca38)]**

Ubiquity Dollar's Bonding contract, which handles staking deposits, withdrawals, and minting. Also allows the BondingManager to take emergency action in raising or lowering the price of uAD by removing uAD or 3CRV LP tokens from the pool, respectively (see functions `addLiquidity` and `removeLiquidity`). 

The BondingManager has unilateral access to the bonding contract's minting and pool adjustment functions. This permissioned wallet is currently operated by the development team, as per the initial DAO governance operations period outlined [[here](https://dao.ubq.fi/governance-module)](https://dao.ubq.fi/governance-module). This will be changed following the DAO's continued governance rollout, and manual utilization of these functions using the manager address will only take play via governance votes.

Also contains disabled functions used for the migration from the bonding v1 contract to the v2 contract (see [[Bonding v2 Upgrade](https://www.notion.so/Bonding-v2-Upgrade-e128091627584820a0051da1114b7667)](https://www.notion.so/Bonding-v2-Upgrade-e128091627584820a0051da1114b7667) for more).

### BondingFormulas.sol

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingFormulas.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingFormulas.sol)] [[[etherscan](https://etherscan.io/address/0x190474f062d05fba6d46a4d358c4d031075df2b4)](https://etherscan.io/address/0x190474f062d05fba6d46a4d358c4d031075df2b4)]**

Contains formulas which are used to determine allotted LP shares and proportional token ownership for a given bonding contract. In particular, the functions `sharesForLP` calculates the proportional ownership of bonded LP tokens for UBQ rewards, and correctedAmountToWithdraw calculates the number of LP tokens to withdrawal based on a bonding contract's proportional ownership of the pool.

### **BondingShare.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingShare.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingShare.sol)] [[[etherscan](https://etherscan.io/address/0x0013B6033dd999676Dc547CEeCEA29f781D8Db17)](https://etherscan.io/address/0x0013B6033dd999676Dc547CEeCEA29f781D8Db17)]**

Constructs the ERC1155Ubiquity contract.

### **BondingShareV2.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingShareV2.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/BondingShareV2.sol)] [[[etherscan](https://etherscan.io/address/0x2da07859613c14f6f05c97efe37b9b4f212b5ef5)](https://etherscan.io/address/0x2da07859613c14f6f05c97efe37b9b4f212b5ef5)]**

The upgraded contract for handling a user's persistent bonding share NFT, which stores the user's history of interactions with the bonding contract. 

### **CouponsForDollarsCalculator.sol**

**[[[github](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/CouponsForDollarsCalculator.sol)](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/CouponsForDollarsCalculator.sol)] [[[etherscan](https://etherscan.io/address/0x4F3dF4c1e22209d623ab55923109112f1E2B17DE)](https://etherscan.io/address/0x4F3dF4c1e22209d623ab55923109112f1E2B17DE)]**

Calculates the premium at which uDEBT coupons are to be issued for a given amount of uAD to burn.

### **CurveUADIncentive.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/CurveUADIncentive.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/CurveUADIncentive.sol)] [[[etherscan](https://etherscan.io/address/0x86965cdB680350C5de2Fd8D28055DecDDD52745E)](https://etherscan.io/address/0x86965cdB680350C5de2Fd8D28055DecDDD52745E)]**

Contains functions which implement price stability mechanisms through the Curve LP token pool. Specifically, the contract incentivizes arbitrage that brings the uAD price closer to peg via UBQ rewards.

### **DEBTCoupon.sol**

**[[[github](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/DebtCoupon.sol)](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/DebtCoupon.sol)] [[[etherscan](https://etherscan.io/address/0xcEFAF85110536eC6F78B0B71624BfA584B6fABa1)](https://etherscan.io/address/0xcEFAF85110536eC6F78B0B71624BfA584B6fABa1)]**

The ERC-1155 compliant uDEBT coupon contract. Contains functions that calculate the total debt in the system and update the debt in the system on every debt-related state change.

‌

### **DEBTCouponManager.sol**

**[[[github](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/DebtCouponManager.sol)](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/DebtCouponManager.sol)] [[[etherscan](https://etherscan.io/address/0x432120Ad63779897A424f7905BA000dF38A74554)](https://etherscan.io/address/0x432120Ad63779897A424f7905BA000dF38A74554)]**

The ERC-1155 Receiver compliant debt issuance and redemption contract. Implements the protocol's debt issuing and redemption mechanism for coupon holders.

This is the contract end users interact with, directly. It allows users to burn their uAD in exchange for coupons redeemable in the future. It allows users to redeem individual debt coupons or batch redeem coupons on a first-come, first-serve basis.

### **DollarMintingCalculator.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/DollarMintingCalculator.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/DollarMintingCalculator.sol)] [[[etherscan](https://etherscan.io/address/0xab840faA6A5eF68D8D32370EBC297f4DdC9F870F)](https://etherscan.io/address/0xab840faA6A5eF68D8D32370EBC297f4DdC9F870F)]**

Calculates the total amount of uAD to be minted, given the TWAP at that moment, in the case of a supply expansion.

### **ERC1155Ubiquity.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/ERC1155Ubiquity.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/ERC1155Ubiquity.sol)]** 

The preset contract that implements the [[ERC-1155](https://eips.ethereum.org/EIPS/eip-1155)](https://eips.ethereum.org/EIPS/eip-1155) standard for NFTs. The contract also defines the minting, burning and pausing permissions for uDEBT non-fungible tokens.

### **ERC20Ubiquity.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/ERC20Ubiquity.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/ERC20Ubiquity.sol)]**

The preset contract for ERC20-standard tokens of the protocol (uAD, UBQ, and uAR). The contract also defines the transfer function and the minting, burning and pausing permissions for these tokens.

### **ExcessDollarsDistributor.sol**

**[[[github](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/ExcessDollarsDistributor.sol)](https://github.com/ubiquity/stabilitas-debt/blob/master/contracts/ExcessDollarsDistributor.sol)] [[[etherscan](https://etherscan.io/address/0x25d2b980E406bE97237A06Bca636AeD607661Dfa)](https://etherscan.io/address/0x25d2b980E406bE97237A06Bca636AeD607661Dfa)]**

An excess dollar distributor that sends excess uAD minted during a supply expansion to Treasury, LP rewards, and supply expansion rewards. Here, "excess uAD minted" refers to any leftover uAD in the DEBT redemption contract (i.e., DEBTCouponManager.sol), not required to pay off the debt being redeemed in the concerned transaction.

### **MasterChef.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/MasterChef.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/MasterChef.sol)] [[[etherscan](https://etherscan.io/address/0x8fFCf9899738e4633A721904609ffCa0a2C44f3D)](https://etherscan.io/address/0x8fFCf9899738e4633A721904609ffCa0a2C44f3D)]**

Deprecated contract used for UBQ rewards. See MasterChefV2.1.sol for the upgraded contract.

### **MasterChefV2.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/MasterChefV2.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/MasterChefV2.sol)] [[[etherscan](https://etherscan.io/address/0xb8ec70d24306ecef9d4aaf9986dcb1da5736a997)](https://etherscan.io/address/0xb8ec70d24306ecef9d4aaf9986dcb1da5736a997)]**

Contains an error which miscalculates the pending rewards. Its use has been deprecated.

### **MasterChefV2.1.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/MasterChefV2.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/MasterChefV2.sol)] [[[etherscan](https://etherscan.io/address/0xdae807071b5ac7b6a2a343bead19929426dbc998#code)](https://etherscan.io/address/0xdae807071b5ac7b6a2a343bead19929426dbc998#code)]**

Calculates and distributes UBQ rewards to LP token pool stakers based on a deposit time length-based multiplier. The upgraded contract contains logic which handles the persistent bonding share NFT 

### **SushiSwapPool.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/SushiSwapPool.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/SushiSwapPool.sol)] [[[etherscan](https://etherscan.io/address/0x534ac94F198F1fef0aDC45227A2185C7cE8d75dC)](https://etherscan.io/address/0x534ac94F198F1fef0aDC45227A2185C7cE8d75dC)]**

Implements pairs for uAD and UBQ on [[SushiSwap](https://app.sushi.com/swap)](https://app.sushi.com/swap).

### **TWAPOracle.sol**

[[[**github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/TWAPOracle.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/TWAPOracle.sol)] [[[etherscan](https://etherscan.io/address/0x7944d5b8f9668AfB1e648a61e54DEa8DE734c1d1)](https://etherscan.io/address/0x7944d5b8f9668AfB1e648a61e54DEa8DE734c1d1)]**

This contract is the oracle which retrieves and calculates the Time Weighted Average Price (TWAP) for both uAD and 3CRV, taken directly from Curve's API.

### **UARForDollarsCalculator.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UARForDollarsCalculator.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UARForDollarsCalculator.sol)] [[[etherscan](https://etherscan.io/address/0x75d6F33BcF784504dA74e4aD60c677CD1fD3e2d5)](https://etherscan.io/address/0x75d6F33BcF784504dA74e4aD60c677CD1fD3e2d5)]**

Calculates the amount of uAD to be burned in order to 'auto-redeem' and pay out to existing uAD debt tokens.

### **UbiquityAlgorithmicDollarManager.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityAlgorithmicDollarManager.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityAlgorithmicDollarManager.sol)] [[[etherscan](https://etherscan.io/address/0x4DA97a8b831C345dBe6d16FF7432DF2b7b776d98)](https://etherscan.io/address/0x4DA97a8b831C345dBe6d16FF7432DF2b7b776d98)]**

A central config for the uAD system. Also acts as a central access control manager. For storing constants, storing variables, and allowing them to be changed by the admin (see the [[Governance Module](https://dao.ubq.fi/governance-module)](https://dao.ubq.fi/governance-module) to learn more).

‌

### **UbiquityAlgorithmicDollar.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityAlgorithmicDollar.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityAlgorithmicDollar.sol)] [[[etherscan](https://etherscan.io/address/0x0F644658510c95CB46955e55D7BA9DDa9E9fBEc6)](https://etherscan.io/address/0x0F644658510c95CB46955e55D7BA9DDa9E9fBEc6)]**

The [[ERC-20](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/)](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/) compliant contract for the uAD token.

‌

### **UbiquityAutoRedeem.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityAutoRedeem.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityAutoRedeem.sol)] [[[etherscan](https://etherscan.io/address/0x5894cFEbFdEdBe61d01F20140f41c5c49AedAe97)](https://etherscan.io/address/0x5894cFEbFdEdBe61d01F20140f41c5c49AedAe97)]**

Defines the RaiseCapital function to be used by the contracts manager to mint uAD for the treasury. See the [[Treasury Module](https://dao.ubq.fi/treasury-module)](https://dao.ubq.fi/treasury-module) documentation page to learn more.

### **UbiquityFormulas.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityFormulas.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityFormulas.sol)] [[[etherscan](https://etherscan.io/address/0x54F528979A50FA8Fe99E0118EbbEE5fC8Ea802F7)](https://etherscan.io/address/0x54F528979A50FA8Fe99E0118EbbEE5fC8Ea802F7)]**

This contract uses mathematical functions in order to calculate the staking-length based rewards multipliers, as well as the the calculations for uDEBT issuance, price, and redemption.

### **UbiquityGovernance.sol**

**[[[github](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityGovernance.sol)](https://github.com/ubiquity/uad-contracts/blob/main/contracts/UbiquityGovernance.sol)]  [[[etherscan](https://etherscan.io/address/0x4e38D89362f7e5db0096CE44ebD021c3962aA9a0)](https://etherscan.io/address/0x4e38D89362f7e5db0096CE44ebD021c3962aA9a0)]**

The [[ERC-20](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/)](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/) compliant contract for the protocol's native governance token, UBQ.

## Ubiquity Dollar Dependencies

### **Curve Metapool**

**[[[etherscan](https://etherscan.io/address/0x20955CB69Ae1515962177D164dfC9522feef567E)](https://etherscan.io/address/0x20955CB69Ae1515962177D164dfC9522feef567E)]**

### Curve 3pool Token

**[[[etherscan](https://etherscan.io/address/0x6c3F90f043a72FA612cbac8115EE7e52BDe6E490)](https://etherscan.io/address/0x6c3F90f043a72FA612cbac8115EE7e52BDe6E490)]**

### Treasury

**[[[etherscan](https://etherscan.io/address/0xefC0e701A824943b469a694aC564Aa1efF7Ab7dd)](https://etherscan.io/address/0xefC0e701A824943b469a694aC564Aa1efF7Ab7dd)]**