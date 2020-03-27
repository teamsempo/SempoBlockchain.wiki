_Work in Progress_
# Infrastructure and Stack
Excluding services accessed through external providers such as the SMS gateway, Sempo consists of four main components:
-	business-logic managed through a server
-	an administrator dashboard accessible through a web browser
-	an Android App for recipients and vendors
-	a smart contract hosted on the Ethereum Blockchain for transaction processing
## Front End
-	React
-	React Native for Android Phones
-	Redux and Sagas
-	Pusher for real-time updates
## Back End
-	Python 3
-	Python Flask
-	PostgreSQL on AWS RDS
-	Microservice Task Queue using Celery and Redis
-	uWSGI Web Server through an NGINX Reverse Proxy
-	Multicontainer docker hosted on AWS Elastic Beanstalk and deployed via Elastic Container Service
-	Encrypted S3 buckets for Secrets Storage
## Blockchain
-	Ethereum ERC20 Smart Contracts:
-	Infura Gateway
-	Web3.py
-	Pyethereum EVM
## Other
-	Programmable SMS gateway via Messagebird, Twilio, USSD Providers such as Africa's Talking
-	Contactless payment NFC cards/stickers using the Mifare Ultralight ev2 chip for offline scenarios

## Architecture
Server-side infrastructure is built to operate inside Docker containers, which means the platform can be launched on a variety of operating systems without significant modification, be it through providers such as Amazon Web Services (AWS), or local servers in the field. In general, we use the AWS platform because it provides an effective way of handling scaling. In such cases, each deployment of Sempo is launched inside its own Virtual Private Cloud (VPC), which has the effect of completely isolating Personal Identifiable Information (PII) and other critical access data. We are able to store data in specific geographies according to client requirements.

Inside the VPC, Sempo consists of a main server, and a set of workers that manage the scaling of asynchronous tasks such as synchronisation of transactions on the blockchain.

![sempo architecture diagram](https://i.imgur.com/s1QbKkX.png)

# Data Model
Sempo uses two forms of data persistence - a pair of private Postgresql databases and the public (“mainnet”) Ethereum blockchain.

The internal databases serve two main purposes:
-	The 'app' database acts as a location to store sensitive user data that could not safely be stored on a public blockchain.
-	The 'eth worker' database stores data required to reliably make custodial transactions on the ethereum blockchain, such as nonces, transaction records, and hosted-wallet private keys

## App Database

The data-model of the 'app' database currently uses 4 core objects: User, Transfer Account, and Credit Transfer:

### User
The User object represents an individual, and is used purely for identification and authorisation purposes. Users can be identified through a number of public and private facing identifiers such as phone number, email address or other unique serial number. Users make credit transfers via the associated transfer account.
**Key properties**
-	First Name
-	Last Name
-	Email
-	Phone Number
-	Public Serial Number
-	NFC Serial Number
-	Password (Hashed and Salted)
-	Authorisation Levels [Admin, Recipient, View Only…]
-	KYC Status
-	Custom Attributes
-	Transfer Account (relationship)

### Transfer Account
The Transfer Account object links transfers and balances to users and blockchain addresses. Transfer Accounts are seperate objects to Users, because several Users may have access to the same transfer account. For example, Vendors can have multiple users (cashiers) who all accept payments into the same account.
**Key properties**
-	Balance
-	Blockchain Address 
-	Blockchain Private Key (Secondarily Encrypted)
-	Credit Transfers  (relationship)
-	Users  (relationship)

### Credit Transfer
Credit Transfers are a record of transfers of funds or credits between different transfer accounts. While a transfer is primarily thought of as something that occurs between two Transfer Accounts, whenever a transfer is made, the individual users involved in the transfer are also recorded if possible.

**Key properties**
-	Created Datetime
-	Resolved Datetime
-	Transfer amount
-	Sender transfer account
-	Recipient transfer account
-	Sender user
-	Recipient user
-	Blockchain transactions (relationship)
-	Transfer metadata (modality, usage etc)

## Eth Worker Database

### Blockchain Transaction
A given credit transfer may be associated with multiple blockchain transactions; disbursements involve multiple initialisations transactions, and occasionally transactions fail and must be retried.
**Key properties**
-	Submitted Datetime
-	Added Datetime
-	Transaction Hash
-	Status


Ethereum Blockchain
The core component of Sempo’s blockchain infrastructure is an ERC20 token. This is used to record transfers of credits between anonymous addresses (reconciled with identities using the internal database). ERC20 is technical standard for smart contracts running on the Ethereum Blockchain, commonly used for tracking the ownership and transfer of tokens between parties.

In addition to providing a standardised way for blockchain applications to track token ownership, ERC20 guarantees consistent access to several functions such as:
-	transferFrom: transfer tokens from one address to another.
-	approve: approve a third-party address to transfer tokens from your address, up to a specified amount.

In order to meet deployment specific requirements, Sempo is able to swap its blockchain infrastructure to use any tokens conforming to the ERC20 standard. This includes the Dai Stablecoin, along with a token created by Sempo that is not a cryptocurrency, and so can be used in jurisdictions where cryptocurrencies are illegal.


