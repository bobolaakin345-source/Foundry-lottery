-include.env

.PHONY: all test deploy

build :; forge build

test :; forge test


install:; forge install Cyfrin/foundry-devops && forge install smartcontractkit/chainlink-brownie-contracts && forge install foundry-rs/forge-std &&forge install transmission11/solmate@v6 

deploy-sepolia :;
           @forge script scripts/DeployRaffle.s.sol:DeployRaffle --rpc-url $(SEPOLIA_RPC_URL) --account bobola --broadcast --verify

        deploy-anvil:
           