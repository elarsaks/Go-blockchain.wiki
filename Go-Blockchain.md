# Go Blockchain
# 🚧 UNDER DEVELOPMENT 🚧
## Table of Contents

1. [Introduction](#introduction)
2. [Blockchain Basics](#blockchain-basics)
3. [Blockchain Structure](#blockchain-structure)
4. [Consensus Mechanisms](#consensus-mechanisms)
5. [Blockchain Security](#blockchain-security)
6. [Blockchain Use Cases](#blockchain-use-cases)
7. [Blockchain in the Project](#blockchain-in-the-project)
8. [Getting Started with the Project](#getting-started-with-the-project)
9. [FAQs](#faqs)
10. [Resources and Further Reading](#resources-and-further-reading)

## Introduction

Welcome to our comprehensive guide on blockchain technology. Blockchain is a revolutionary technology that has the potential to fundamentally change the way we handle data and conduct transactions. It is the underlying technology of cryptocurrencies like Bitcoin, but its applications go far beyond that.

Blockchain is a distributed, decentralized, public ledger system. It allows multiple parties to participate in a secure and transparent data transaction network, where everyone can verify and approve the new blocks. The beauty of blockchain lies in its robustness and security - once data is recorded in a block, it is nearly impossible to alter it.

In this guide, we will delve into the intricacies of blockchain technology, its structure, security aspects, and various use cases. We will also discuss how we have implemented blockchain in our project, providing a practical perspective on this technology.

Whether you're a seasoned developer, a student, or just a technology enthusiast, we hope this guide will enhance your understanding of blockchain technology and its potential applications.


## Blockchain Basics

Blockchain, as the name suggests, is a chain of blocks. But instead of a physical chain, it's a digital one, and the blocks are made up of digital pieces of information. Each block records multiple transactions and every time a new transaction occurs on the blockchain, a record of that transaction is added to every participant's ledger. Let's break down the key terms and concepts:

- **Transaction**: In the context of blockchain, a [transaction](https://github.com/elarsaks/Go-blockchain/blob/main/block/transaction.go) represents any action taken within the system. For example, in a cryptocurrency blockchain, a transaction typically involves the transfer of currency between two parties.   
```go
type Transaction struct {
	senderBlockchainAddress    string
	recipientBlockchainAddress string
	value                      float32
}
```
<br>

- **Block**: Each [block](https://github.com/elarsaks/Go-blockchain/blob/main/block/block.go) contains: timestamp, nonce, previousHash and a array of transactions. Once a [block](https://github.com/elarsaks/Go-blockchain/blob/main/block/block.go) is completed with transactions, it's added to the [chain](https://github.com/elarsaks/Go-blockchain/blob/main/block/blockchain.go).  

  - **timestamp**: It represents the time at which the block is created or added to the blockchain. It is typically represented as a Unix timestamp, which is the number of seconds elapsed since January 1, 1970.

  - **nonce**: It is an arbitrary number that is used in the process of mining a block. Mining is the computational process of finding a solution to a mathematical problem that validates the block and adds it to the blockchain. The nonce is part of the solution and is incremented until a valid solution is found.

  - **previousHash**: It is a hash value that represents the cryptographic link to the previous block in the blockchain. Each block contains the hash of the previous block, which creates a chain-like structure. This property ensures the integrity and immutability of the blockchain since modifying the data in one block would require recalculating the hash values for all subsequent blocks.

  - **transactions**: It is a list of Transactions. The transactions array holds all the transactions included in the current block.

```go
type Block struct {
	timestamp    int64
	nonce        int
	previousHash [32]byte
	transactions []*Transaction
}
```
<br>

- **Chain**: The chain is the public database where all the blocks of transactions are chained together and stored.

- **Node**: Each participant in the blockchain network is a node. Each node has a full copy of the entire blockchain.

- **Mining**: Mining is the process of validating and adding new transactions to a block. Miners use powerful computers to solve complex mathematical problems that validate transactions. The first miner to solve the problem gets to add the new block to the chain and is rewarded with cryptocurrency.

- **Consensus**: Consensus mechanisms are the rules that blockchain participants follow to agree on the state of the blockchain. The most common consensus mechanisms are Proof of Work (PoW) and Proof of Stake (PoS).

Understanding these basic terms and concepts is the first step in understanding how blockchain works. In the following sections, we'll delve deeper into the structure and security of blockchain, as well as its various use cases.

## Consensus Mechanisms

In a blockchain network, consensus mechanisms are the protocols that ensure all nodes are synchronized with each other and agree on which blocks are valid and can be added to the blockchain. They are crucial for maintaining the integrity and security of a blockchain network.

Consensus mechanisms solve the problem of trust in a decentralized network where there is no central authority. They ensure that all transactions are confirmed and validated by a majority of nodes in the network. This makes it nearly impossible for a single entity to take control of the network or to manipulate the data recorded on the blockchain.

There are several types of consensus mechanisms used in blockchain networks, but the most common ones are Proof of Work (PoW) and Proof of Stake (PoS).

- **Proof of Work (PoW)**: This is the consensus algorithm used by Bitcoin and many other cryptocurrencies. In PoW, miners compete to solve a complex mathematical problem, and the first one to solve it gets to add a new block to the blockchain. The downside of PoW is that it requires a lot of computational power and energy. **Our project uses the Proof of Work consensus mechanism.**

- **Proof of Stake (PoS)**: In PoS, the creator of a new block is chosen based on their stake, or ownership, of the cryptocurrency. This method is more energy-efficient than PoW, but it can lead to centralization, as those with more coins have more power.

Understanding consensus mechanisms is key to understanding how blockchain networks operate and maintain their security and integrity.


## Blockchain Security

One of the key advantages of blockchain technology is its inherent security. Blockchain uses advanced cryptographic techniques to ensure the security and integrity of data. Let's delve into how it achieves this:

- **Immutable Ledger**: Once a block has been added to the blockchain, it is extremely difficult to alter or delete. This is because each block contains a cryptographic hash of the previous block, creating a chain of blocks. If a single block is altered, it would require altering every subsequent block in the chain, which is practically impossible in large blockchain networks.

- **Decentralization**: In a blockchain network, there is no central authority that can be compromised. Instead, the network is maintained by multiple nodes, each of which has a copy of the entire blockchain. This means that even if one node is compromised, the rest of the network can continue to operate normally.

- **Cryptography**: Blockchain uses cryptographic hash functions to secure data. A hash function takes an input and produces a fixed-size string of characters, which is typically a hash code. The same input will always produce the same hash code, but even a small change in the input will produce a completely different code. This makes it easy to check if data has been altered.

- **Consensus Mechanisms**: As we discussed in the previous section, consensus mechanisms like Proof of Work and Proof of Stake ensure that all nodes agree on the validity of blocks. This prevents fraudulent transactions and blocks from being added to the blockchain.

In our project, we use the SHA-256 cryptographic hash function, which is a common choice for blockchain applications due to its strong security properties. We also use the Proof of Work consensus mechanism, which further enhances the security of our blockchain.

## Blockchain Use Cases

Blockchain technology has a wide range of applications beyond just cryptocurrencies. Its ability to provide a secure, transparent, and decentralized ledger makes it useful in many different fields. Here are some notable use cases:

- **Financial Services**: Blockchain can streamline and secure financial transactions, reduce fraud, and bring transparency to financial operations. It can also enable peer-to-peer transactions without the need for a trusted third party, such as a bank.

- **Supply Chain Management**: Blockchain can provide a transparent and unchangeable record of a product's journey from manufacture to sale. This can help prevent fraud and counterfeiting, improve traceability, and enhance customer trust.

- **Healthcare**: Blockchain can secure patient data, improve interoperability, and enable better data sharing across healthcare providers.

- **Voting Systems**: Blockchain can provide a secure and transparent platform for voting, reducing the risk of fraud and making the process more efficient.

- **Real Estate**: Blockchain can simplify the process of buying and selling property by reducing the need for paper-based records and improving transparency.

- **Decentralized Autonomous Organizations (DAOs)**: These are organizations that are run by smart contracts on the blockchain, with decisions made by members of the organization rather than a central authority.

In our project, we use blockchain technology to create a secure and transparent system for managing transactions. This is just one of the many potential applications of blockchain, demonstrating its versatility and potential for innovation.

## Blockchain in the Project

In our project, we use blockchain technology to create a secure and transparent system for managing transactions. The blockchain is implemented using Golang and is composed of multiple miner nodes that perform mining operations and maintain the integrity of the blockchain.

The blockchain is accessed and interacted with through a React-based client UI, which provides a visual dashboard for users. The client UI communicates with the blockchain through an API gateway, which is a Golang web server that handles requests and forwards them to the appropriate blockchain APIs.

We use Docker to ensure easy deployment and scalability of the blockchain application.

## Getting Started with the Project

You can follow the instructions for installing and running the project in Docker on the project's GitHub page: [https://github.com/elarsaks/Go-blockchain](https://github.com/elarsaks/Go-blockchain).

You can also view a live example of the project here: [https://elarsaks.github.io/Go-blockchain/](https://elarsaks.github.io/Go-blockchain/)

## FAQs

We understand that blockchain can be a complex topic, and you may have questions about it or about our project. While we don't have any frequently asked questions yet, we encourage you to reach out with any questions or concerns you may have. We're always here to help and we'll update this section as common questions arise.

## Resources and Further Reading

The blockchain part of our project was built based on the Udemy course: [Golang: How to build a blockchain in Go](https://www.udemy.com/course/golang-how-to-build-a-blockchain-in-go/). This course provides a practical guide to building a blockchain using Go.

We would like to give credit to the course instructors, [Jun Sakai](https://www.udemy.com/user/jun-sakai/) and [Yuko Sakai](https://www.udemy.com/user/yuko-sakai/), for the valuable knowledge and insights shared in the course. 

- **Jun Sakai** is a senior software engineer at Splunk, Inc., a gold medalist soccer player at the East Asian Games, and a personal investor. He has a wealth of experience in the tech industry, from starting his own company in Hawaii to working at a start-up in the US.

- **Yuko Sakai** is the founder of Pegasus Root LLC/RK Creations, specializing in tax/business incorporation. She is also passionate about teaching IT and linguistics. Yuko is bilingual and bicultural in English and Japanese and has a deep understanding of business practices in both Japan and the US.

We highly recommend this course for anyone interested in learning more about implementing blockchain in Go.

