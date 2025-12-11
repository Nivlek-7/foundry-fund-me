# Foundry Fund Me

This is a section 2 of the Cyfrin Foundry Course.

## About

This project is a funding contract where users can deposit ETH, and the owner can withdraw the funds. It includes:
- **Price Feeds**: Uses Chainlink Data Feeds to ensure a minimum funding amount in USD (at least $5).
- **Optimization**: Includes a gas-efficient `cheaperWithdraw` function.
- **Testing**: Comprehensive tests covering unit and integration scenarios.

## Getting Started

### Requirements

- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
  - You'll know you did it right if you can run `git --version` and you see a response like `git version x.x.x`
- [foundry](https://getfoundry.sh/)
  - You'll know you did it right if you can run `forge --version` and you see a response like `forge 0.2.0 (816e00b 2023-03-16T00:05:26.396218Z)`

### Quickstart

```shell
git clone https://github.com/Nivlek-7/foundry-fund-me.git
cd foundry-fund-me
make install
make build
```

## Usage

### Deploy

To deploy to your local anvil chain:

```shell
make anvil
```

And in a separate terminal:

```shell
make deploy
```

### Testing

```shell
make test
```

### Interactions

**Fund**

Fund the contract with the default amount:
```shell
make fund
```

**Withdraw**

Withdraw funds (only owner):
```shell
make withdraw
```

## Scripts

This project uses a `Makefile` to simplify common commands:

- `make build`: Compile the project
- `make test`: Run tests
- `make clean`: Clean the build artifacts
- `make deploy`: Deploy the contract (requires running anvil or network args)
- `make fund`: Fund the most recently deployed contract
- `make withdraw`: Withdraw from the most recently deployed contract
