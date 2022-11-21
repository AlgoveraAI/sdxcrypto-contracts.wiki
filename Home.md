# Welcome to the sdxcrypto-contracts wiki!

Here's some high-level information about the contract's we're using.

## Community.sol
An ERC-721 contract to mint art that users generate through the platform.
* All mints are free
* To prevent spam mints made outside the platform, a serverless function generates a unique signature for a user every time they mint.
* This uses a burner wallet, whose only purpose is to create signatures for this contract.

### To deploy the contract, run:

`npx hardhat deploy --network goerli --write true --tags community`

### Necessary post-deployment scripts:

1. **Permit users to mint using signatures created by the 'burner wallet':**

`npx hardhat run scripts/community/addSigner.ts --network goerli`

2. **Set the tokenURI where metadata can be found (firestore, for now)**

`npx hardhat run scripts/community/setBaseURI.ts --network goerli`

3. **Turn minting on (at deployment, it is off)**

`npx hardhat run scripts/community/toggleMintingActive.ts --network goerli`

## Creator.sol
An ERC-1155 contract to mint Creator Passes, which provides a credit subscription and other utility to holders.
* All tokens are non-transferable. They cannot be sold or transferred freely to another wallet.
* As an ERC-1155, multiple wallets can hold the same tokenId. So each token we release is like a new subscription tier or promo tool.
* Each tokenId has it's own price, tokenURI (where the metadata is stored), and mintingActive state.
* This provides flexibility on the price of future (e.g. more or less 'premium') tokens, and disable minting on specific tokens.
* By default, mint prices are 0. The price of each token must be set using the `setTokenPrice` script (see below).
* Mints can either be made with or without a signature.
* Mints made with a signature have custom prices, hence they can be used to giveaway free Creator Pass mints.
* Signatures can be generated and uploaded to firestore from the repo, where users can retrieve them (via the frontend) in order to make their free claim.
* Mints made without a signature use the default price set for that token (see `setTokenPrice` step below)

### To deploy the contract, run:

`npx hardhat deploy --network goerli --write true --tags creator`

### Necessary post-deployment scripts:

1. **Permit users to mint using signatures created by our wallet:**

`npx hardhat run scripts/creator/addSigner.ts --network goerli`

2. **Set the price of a tokenId:**

`npx hardhat run scripts/creator/setTokenPrice.ts --network goerli`

3. **Set the URI for a particular tokenId**

`npx hardhat run scripts/creator/setTokenURI.ts --network goerli`

4. **Turn minting on for a particular tokenId (at deployment, it is off)**

`npx hardhat run scripts/creator/toggleMintingActive.ts --network goerli`
