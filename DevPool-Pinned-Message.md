Must read
1. The [Ubiquity Bounty System](https://github.com/ubiquity/ubiquity-dollar/wiki/Bounty-System) overview

Our hiring process is entirely based on your performance as a bounty hunter.
If you want to be a part of the team then please show your skills solving bounties.

2. The communication policy
https://docs.google.com/document/d/1BBuT5EkZSrwSDqKvOH2B_q0Q2oeU_-naqMI0mNQVtnM/edit?usp=drivesdk

The guide to run the project

- You can always refer to the CI/CD scripts that install, build and run the project.
https://github.com/ubiquity/ubiquity-dollar/blob/development/.github/workflows/install-and-build-pr.yml

1. yarn
2  yarn build:all -- To do this, you need to install foundry on your os. Here is a install guide. https://book.getfoundry.sh/getting-started/installation
yarn build:all includes yarn workspace @ubiquity/dapp build as well. Please go through the package.json in the root directory
3. yarn workspace @ubiquity/dapp start

- We will update readme document how to build/run the app. 
The quick reference is GitHub ci/cd workflow file
https://github.com/ubiquity/ubiquity-dollar/blob/development/.github/workflows/install-and-build-pr.yml

The schema of test names before pushing your work
schema: 
function test_[CONTRACT_NAME]_[FUNCTION_NAME] (arguments) public {}

i.e. for sharesForLP of BondingFormulas.t.sol ===> 

function test_BondingFormulas_sharesForLP(…) public => {}

The reason why
- [ ] CONTRACT_NAME: added to run test functions mathing the specified regex pattern. for example, yarn workspace @ubiquity/contracts -m “BondingFormulas” -vvv
- [ ] FUNCTION_NAME: to identify which function we wanna test out

Please refer this if you wanna take Solidity tasks over.
We’d be always open to any suggestions/feedback about the schema.