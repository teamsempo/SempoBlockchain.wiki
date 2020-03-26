## Create an S3 bucket to store secrets:
TODO

## Create Application and Worker:
1. Install the [AWS EB CLI](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html). Then, in the root directory, run `eb create`.
    - Suggested name is blockchain-app-[Deployment_name]
    - Enter DNS CNAME prefix - Default
    - Choose application load balancer

2. Confirm that the environment was created successfully (endpoint will not work yet).

3. Go to elastic beanstalk config > modify software and create an environment variable called `DEPLOYMENT_NAME` with value `[Deployment_name]`, for example `acme`.

4. In your config file set the APP_HOST to the url of the new instance, including http://

5. Navigate to the EC2 console, select the instance and note down the instance id

6. Note down the security group for the NON load balancer.

7. For the instance select modify, and choose ‘Attach/replace IAM role’. Apply `EC2_WITH_SECRETS_ACCESS`

8. In the EC2 sidebar, select load balancers, find the load balancer with the matching instance id

9. Under listeners, choose edit and then add an https listener with a `*.[your_domain]` ssl cert

10. Forward incoming traffic to the same target group used for http traffic.

11. Add the https port to the load balancer security group.

12. In route 53, point an A record alias to the new endpoint.

## Create SQL Database
1. In RDS, launch a postgres instance

2. Choose a medium for production (anything smaller will crash on bulk disbursements).

3. Set the instance identifier to sempo-[deployment]

4. Set a username to admin_[deployment]

5. Set a password. Make sure you choose something with plenty of entropy, and don't forget it!

6. Set the security group to the one noted in _Create Application and Worker_

7. Set the database to be publicly accessible (we use this temporarily for setup)

7. Launch

8. Once launched, record down the endpoint name.

## Set up Redis Message Broker
1. Navigate to elasticache

2. Select Create Cluster

3. Select Redis
4. Name sempo-[deployment]
5. Add the instance to the security group noted down in _Create Application and Worker_
5. Launch
6. Once launched, record the primary endpoint
				
## Set up security group

1. With the security group noted in _Create Application and Worker_, note the group id
2. Open up inbound ports for postgres (5432) redis (6379), http (80) with the source being the security group’s own id
3. Open up an an inbound port for postres (5432) pointing to your local IP

## Create database tables

1. Log into the RDS Server using your chosen credentials and preferred interface (such as PGADMIN or PSQL)
2. Create a database called `app`
3. Create a database called `eth_worker`

## Create config and secrets files:
### A Note on configs and secrets 
Sempo uses three types of .ini files to configure the platform and store secrets.
- `common secrets` files are used to store secrets that may be used across more than one deployment, such as keys for third-party services
- `specific secrets` files are used to store secrets that change on a per-deployment basis, such as database passwords, and third-party project IDs.
- `specific config` files are used to less sensitive settings that change on a per-deployment basis, such as contract blockchain addresses.

Templates for all three types of files can be found in `/config_files/templates`.
The common secrets file should be named `common_secrets.ini`, while specific secrets and configs files should follow the following patterns:
- Secrets: `[deployment_name]_secrets.ini` for example `acme_secrets.ini`.
- Config: `[deployment_name]_config.ini` for example `acme_config.ini`.

The platform will run with limited functionality with most of `common secrets` empty.
In order to quickly generate the necessary secrets to launch the platform, `/config_files/generate_dev_test_secrets.py` can be helpful, as it will create randomly seeded keys as required.

For reasonable general settings for `specific config` files, see `/config_files/public/local_config.ini`

### For deployment
1. For the `specific config` file, set:
   - `[APP] deployment_name` to the deployment name, for example `acme`
   - `[DATABASE] host` to the RDS endpoint name noted down
   - `



Upload the settings file to the s3 bucket “ctp-prod-secrets”
Set encryption to AWS-KMS master key production_secrets
Reboot or redeploy the app. It should now allow you to create an account
Assign twilio number to the platform:
Go to twilio and choose ‘Phone numbers’ under the supernetwork section in the sidebar
Create a number with sms access
Under that number’s settings, set the inbound message webhook to https://[deployment_name].sempo.ai/api/sms/
Deploy the smart contract:
Go to https://remix.ethereum.org/
Paste in the SmartContract.sol file found in the top level directory of the project
In the SempoCredit contract constructor, set the name to: SempoCredit_[Deployment_name]_[Deployment_location]_v[version]
Eg SempoCredit_acme_prod_v0
Deploy the smart contract to the relevant network
Add the chain id (3 for ropsten), contract address, owner address and owner private key to the config file.
Reupload the config file to s3
Hook up the org delegator
Open SempoMultiOrgDelegator
In app.py, edit the host list to include the host endpoint and deployment name
Run: chalice deploy --profile=eb-cli --stage prod

