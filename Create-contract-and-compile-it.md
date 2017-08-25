The constructor of the contract is invoked once and only once when you deploy the contract to the blockchain. Unlike in the web world where every deploy of your code overwrites the old code, deployed code in the blockchain is immutable. i.e, If you update your contract and deploy again, the old contract will still be in the blockchain untouched along with all the data stored in it, the new deployment will create a new instance of the contract.

Smart Contract tutorial and references:  
http://solidity.readthedocs.io/en/latest/introduction-to-smart-contracts.html#simple-smart-contract 

web3js is a library which lets you interact with the blockchain through RPC. We will use that library to deploy our application and interact with it.

Open web3 console:   
> node  
> web3 = require('web3')  
> web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));

To check accounts:  
> web3.eth.accounts

To compile the contract:  
> code = fs.readFileSync('Voting.sol').toString()
> solc = require('solc')
> compiledCode = solc.compile(code)

there are two important fields you will notice which are important to understand:  
compiledCode.contracts[‘:Voting’].bytecode: This is the bytecode you get when the source code in Voting.sol is compiled. This is the code which will be deployed to the blockchain.
compiledCode.contracts[‘:Voting’].interface: This is an interface or template of the contract (called abi) which tells the contract user what methods are available in the contract. Whenever you have to interact with the contract in the future, you will need this abi definition. You can read more details about ABI here

Questions: 
- What happens if deploy 2 times the same contract?