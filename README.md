# SwapAndBridgeOptimismRouter - Uniswap V4 Router with Optimism Bridge Integration

## Overview

A Uniswap V4 router contract that combines token swapping with Optimism bridge functionality in a single transaction. This router enables users to swap tokens on Ethereum mainnet (or layer 1) and automatically bridge the output tokens to Optimism (or other OP Stack chains) in one atomic operation.

## Features

- **Atomic Swap & Bridge**: Perform Uniswap V4 swaps and bridge tokens to Optimism in a single transaction
- **Support for ETH and ERC20**: Bridge both ETH and ERC20 tokens to Optimism
- **Gas Efficient**: Reduces gas costs by combining operations
- **Flexible Recipient Addressing**: Specify different recipient addresses on L2
- **Uniswap V4 Integration**: Leverages the latest Uniswap V4 features and architecture

## Contract Architecture

### Key Components

1. **SwapAndBridgeOptimismRouter**: Main router contract
2. **IPoolManager**: Uniswap V4 pool manager interface
3. **IL1StandardBridge**: Optimism standard bridge interface
4. **Currency Library**: Uniswap V4 currency handling utilities

### Core Functions

- `swap()`: Main entry point for swap operations with optional bridging
- `unlockCallback()`: Uniswap V4 callback for handling swap execution
- `_take()`: Internal function for token transfer/bridging logic
- `addL1ToL2TokenAddress()`: Owner function to map L1 to L2 token addresses

## Setup & Deployment

### Prerequisites

- Foundry (forge)
- Access to Ethereum Sepolia and Optimism Sepolia testnets

### Installation

1. Clone the repository
2. Install dependencies:
```bash
forge install
```

3. Set up environment variables (optional for local testing)

### Deployment

Deploy the router contract:
```solidity
// Example deployment script
IPoolManager manager = IPoolManager(0x...);
IL1StandardBridge bridge = IL1StandardBridge(0x...);
SwapAndBridgeOptimismRouter router = new SwapAndBridgeOptimismRouter(manager, bridge);
```

### Configuration

After deployment, the owner must configure token mappings:
```solidity
// Map L1 token to L2 token address
router.addL1ToL2TokenAddress(l1TokenAddress, l2TokenAddress);
```

## Usage Examples

### Swap ETH for ERC20 and Bridge to Optimism

```solidity
// Swap ETH for OUTb and bridge to Optimism
router.swap{value: 0.001 ether}(
    poolKey,
    SwapParams({
        zeroForOne: true,
        amountSpecified: -0.001 ether,
        sqrtPriceLimitX96: TickMath.MIN_SQRT_PRICE + 1
    }),
    SwapSettings({
        bridgeTokens: true,
        recipientAddress: l2RecipientAddress
    }),
    hookData
);
```

### Swap ERC20 for ETH and Bridge ETH to Optimism

```solidity
// Swap OUTb for ETH and bridge ETH to Optimism
router.swap(
    poolKey,
    SwapParams({
        zeroForOne: false,
        amountSpecified: -0.001 ether,
        sqrtPriceLimitX96: TickMath.MAX_SQRT_PRICE - 1
    }),
    SwapSettings({
        bridgeTokens: true,
        recipientAddress: l2RecipientAddress
    }),
    hookData
);
```

### Swap Without Bridging

```solidity
// Standard swap without bridging
router.swap{value: 0.001 ether}(
    poolKey,
    SwapParams({
        zeroForOne: true,
        amountSpecified: -0.001 ether,
        sqrtPriceLimitX96: TickMath.MIN_SQRT_PRICE + 1
    }),
    SwapSettings({
        bridgeTokens: false,
        recipientAddress: msg.sender
    }),
    hookData
);
```

## Testing

### Test Environment

The test suite uses:
- Foundry for testing framework
- Sepolia testnet fork for realistic environment
- Mock ERC20 tokens with faucet functionality
- Optimism bridge contracts on Sepolia

### Running Tests

```bash
# Run all tests
forge test

# Run with verbosity
forge test -vvv
```

### Test Coverage

The test suite covers:
- Swaps with bridging to Optimism (both ETH and ERC20)
- Swaps without bridging
- Different recipient scenarios
- Event emission verification
- Token balance changes

## Security Considerations

### Important Notes

1. **Token Approvals**: Users must approve the router to spend their ERC20 tokens
2. **Owner Privileges**: Only the owner can add L1-to-L2 token mappings
3. **Bridge Validation**: The router validates token bridgeability before executing swaps
4. **Callback Security**: Uses `msg.sender` validation in `unlockCallback`

### Known Limitations

1. **Optimism-Specific**: Currently only supports Optimism bridge architecture
2. **Token Mapping Required**: Each L1 token must be manually mapped to its L2 counterpart
3. **Fork Testing**: Full bridge verification requires actual testnet deployment

## Network Configuration

### Supported Networks

- **Testnet**: Ethereum Sepolia + Optimism Sepolia
- **Mainnet**: Ethereum Mainnet + Optimism Mainnet (with proper configuration)

### Contract Addresses (Testnet)

- **L1 Standard Bridge**: `0xFBb0621E0B23b5478B630BD55a5f21f67730B0F1` (Sepolia)
- **L2 Cross Domain Messenger**: `0x4200000000000000000000000000000000000010` (Optimism Sepolia)

## Development

### Project Structure

```
src/
├── SwapAndBridgeOptimismRouter.sol     # Main router contract
test/
├── TestSwapAndBridgeOptimismRouter.sol # Test suite
```

### Dependencies

- Uniswap V4 Core
- OpenZeppelin Contracts
- Solmate
- Forge Std

## Contributing

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Disclaimer

This software is experimental and has not been audited. Use at your own risk. The authors assume no responsibility for any loss of funds or other damages resulting from the use of this software.