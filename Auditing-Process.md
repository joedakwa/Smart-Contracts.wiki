
# Auditing process

In this section I will dive into best practices and auditing processes for Smart Contracts. If you are a developer comprising smart contracts, it is imperative that you have an audit conducted. Millions and millions of dollars worth of investor capital and contract liquidity have been drained over the past 6 years due to excessive vulnerabilities in various protocols. (I have another page dedicated to some of the most common and infamous attacks to date)

Below, I will highlight the necessary steps and measures to take in the duration of a Smart Contract audit and the amount of time that should be allocated.

### Time & Depth

It is important to ascertain the time and number of individuals necessary for an audit. Its best practice to work with more than one auditor of course. This is dependent on the complexity of the codebase, as protocols or contracts that have multiple instances of inheritance, use cases etc may need a larger team of auditors. You may come across some contracts that can appear to be convoluted, employing mathematical concepts. 

Covering the codebase is equally important from an understanding perspective and this is important to feature in the audit process. Large codebases like a DEX or Lending Protocols would require several weeks of analysis, whereas perhaps basic ERC20 contracts may only need 2/3 days maximum.

### Research

This is a very important step; understanding the codebase. Read the documentation, if there is any. If not, ask for it! It will help you decipher what is going on with the contract/s. Perhaps align with other protocols who have a similar set up e.g a DEX or Staking protocols. Going through previous audit on these contracts is key as well. Additionally, become acquainted with the common vulnerabilities associated with these models.

### Manual Analysis

So you have the contracts in front of you and you have done the above. Its time to manually walk through the different functionalities. As you do this, you'll come across elements of the code you may not understand. This is fine. Add an @audit tag with your thoughts and revisit it at a later point. If you think at initial analysis there are some potential areas of vulnerability, add an @audit tag or even add your thoughts, some questions perhaps. Its also useful to highlight any gas optimization areas.

### Automated/Semi-Automated Analysis

At this point, you need to be familiar with some useful security tools which are going to aid your audit. Here is a link to some of the most useful tools recommended by the Consensus team. Please have a read through, but they incorporate methodology to statically analyze your smart contracts in real time. 

[Security Tools](https://consensys.github.io/smart-contract-best-practices/security-tools/).

Additionally, there are tools available to conduct Fuzzing on your Smart Contracts, where you will send random inputs of data via a function call. This will stress test your Smart Contract functionality and see if the function will return something it is not expected to return.

Please have a detailed read through via the link above, as this is, in my opinion, a prerequisite to conduct technical analysis of your Smart Contracts.

