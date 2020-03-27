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

# Architecture
Server-side infrastructure is built to operate inside Docker containers, which means the platform can be launched on a variety of operating systems without significant modification, be it through providers such as Amazon Web Services (AWS), or local servers in the field. In general, we use the AWS platform because it provides an effective way of handling scaling. In such cases, each deployment of Sempo is launched inside its own Virtual Private Cloud (VPC), which has the effect of completely isolating Personal Identifiable Information (PII) and other critical access data. We are able to store data in specific geographies according to client requirements.

Inside the VPC, Sempo consists of a main server, and a set of workers that manage the scaling of asynchronous tasks such as synchronisation of transactions on the blockchain.




