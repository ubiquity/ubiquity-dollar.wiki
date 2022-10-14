# <img src="https://user-images.githubusercontent.com/4975670/194764290-d68b865b-a646-4426-b357-33437d40f34f.png" height="30" valign="middle" /> Welcome to the Ubiquity DevPool

✅ All your questions to get started [are here](https://github.com/ubiquity/ubiquity-dollar/wiki/Bounty-System).

✅ The Bounty Program is a paid technical interview. Based on your performance, you can be [offered a salaried position](https://github.com/ubiquity/ubiquity-dollar/wiki/Bounty-Tips#getting-hired-salary) as a core developer. 

✅ The Ubiquity DevPool chat exists for general engineering discussion. 

✅ We aspire to create a high quality R&D discussion environment similar to [LobsterDAO Chat](https://t.me/lobsters_chat).

✅ Some discussion will be around specific bounties. Other bounty hunters are generally happy to offer an opinion. 

❌ It is banned to ask questions about the Bounty System in the DevPool chat. The [communication policy (draft)](https://docs.google.com/document/d/1BBuT5EkZSrwSDqKvOH2B_q0Q2oeU_-naqMI0mNQVtnM/edit?usp=drivesdk)

## How to run the Ubiquity Dollar code

This is a temporary section because we will include the steps, once finalized, in the README.md but we're actively converting the entire project from Hardhat to Foundry now.

### 1. Install Foundry
https://book.getfoundry.sh/getting-started/installation

### 2. Yarn Workspaces

```sh
yarn
yarn build:all # To do this, you need to install Foundry first. 
yarn workspace @ubiquity/dapp start
```

If you ever come across an issue with the build, please refer to the latest passing build in the [CI/CD scripts that install, build and run the project](https://github.com/ubiquity/ubiquity-dollar/blob/development/.github/workflows/install-and-build-pr.yml).

<img src="https://user-images.githubusercontent.com/4975670/195524805-fb5d7067-b4f0-440c-ad21-89876dc2b8b2.jpg" /> 