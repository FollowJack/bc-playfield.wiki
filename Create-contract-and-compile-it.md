The constructor of the contract is invoked once and only once when you deploy the contract to the blockchain. Unlike in the web world where every deploy of your code overwrites the old code, deployed code in the blockchain is immutable. i.e, If you update your contract and deploy again, the old contract will still be in the blockchain untouched along with all the data stored in it, the new deployment will create a new instance of the contract.

Smart Contract tutorial and references:
http://solidity.readthedocs.io/en/latest/introduction-to-smart-contracts.html#simple-smart-contract 

Open web3 console:   
> node  
> web3 = require('web3')  
> web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));

To check accounts:  
> web3.eth.accounts

To compile the contract:  
