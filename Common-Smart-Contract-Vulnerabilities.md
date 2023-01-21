## Common Smart Contract vulnerabilities

#### In this article, I will attempt to explain in detail the numerous and, in some cases, quite convoluted attacks on smart contracts by malicious hackers. 

I will start by listing some of the most common vulnerabilities and attacks which have been prevalent from around 2015 up until now.

* Reentrancy: This occurs when a contract calls an external contract and the external contract calls back into the original contract before the original contract has completed executing. This can cause an infinite loop and can lead to the depletion of resources.

* Unchecked-Send: This occurs when a contract calls an external contract without checking if the call was successful. This can lead to loss of funds if the external contract call fails.

* Unbounded Loops: This occurs when a contract uses a loop without proper limits, which can cause the contract to run indefinitely, leading to resource depletion.

* Unsafe Mathematics: This occurs when a contract uses mathematical operations without proper checks, which can lead to arithmetic overflow or underflow.

* Unrestricted Access: This occurs when a contract allows unrestricted access to certain functions, which can allow unauthorized parties to execute critical functions or steal funds.

* Timestamp Dependence: This occurs when a contract uses the block timestamp to make decisions. These timestamps can be manipulated by miners, which can lead to unexpected behavior in the contract.

* Denial of Service: This occurs when a contract can be exploited by a malicious actor to consume all resources of a contract, making it unavailable to other users.

* Default Visibilities: Default Visibility becomes a problem when developers ignore visibility specifiers on functions that should be private (or only callable within the contract itself). It is good practice to always specify the visibility of all functions in a contract, even if they are designed to be public.

* Front Running: Front-running is a type of attack where a malicious actor intercepts a transaction on a public blockchain and executes their own transaction with the same data before the original transaction is confirmed by the network.

#### In the next section, I will explore each of the above in a bit more detail for you.