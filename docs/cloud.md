# AWS, Azure and Google Cloud

**Where this stands:** the programs are tested end to end in containers. The three Terraform setups are valid and pass their own tests against stand-ins for the clouds. None of them has run in a live account yet, so expect some adjustment the first time.

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Hub | ECS Fargate, 2 tasks | Container Apps, 2 to 4 | Cloud Run, 2 to 4 |
| Database | RDS for PostgreSQL, two zones | PostgreSQL Flexible Server, two zones | Cloud SQL, two zones |
| Keys | Secrets Manager | Key Vault | Secret Manager |
| Logs and alarms | CloudWatch, 4 alarms | Azure Monitor, 4 alerts | Cloud Monitoring, 4 alerts |
| Who gets in | the address ranges of the sites | the address ranges of the sites | the private network. Over the internet it needs Cloud Armor in front |

The part at the site is the same for all three.

## Rules in every setup

The AWS tests check every one of these. The tests for Azure and Google Cloud check the entry, the secrets and what is different there.

- There is no public entry unless you ask for one. Where the setup keeps a list of sites, "the whole internet" is not accepted as one.
- The image is pinned by its digest. A tag can move, a digest can't.
- The hub can read its own secrets and no others.
- The database is encrypted, runs in two zones, and no password is in plain sight.
- A dead hub must not look healthy.

The hub also checks the certificate and the name of the database, so it can't be sent to a false one.

## AWS

![The hub on AWS](diagrams/deploy-aws.svg)

Interactive version: [docs/interactive/deploy-aws.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/deploy-aws.html)

**Follow one message.** It comes from a site over VPN to the internal load balancer, which only lets the address ranges of the sites in. One of two Fargate tasks checks the signature and writes to RDS. Only then the site gets its answer and deletes its copy. The task itself has no rights in the account. A separate role starts it and reads its three secrets. The log lines become numbers in CloudWatch, and four alarms watch them.

## Azure

![The hub on Azure](diagrams/deploy-azure.svg)

Interactive version: [docs/interactive/deploy-azure.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/deploy-azure.html)

The hub runs as a Container App in your virtual network, with two to four copies. Access to Key Vault is given for each secret, not for the whole vault. The database has no public address.

## Google Cloud

![The hub on Google Cloud](diagrams/deploy-gcp.svg)

Interactive version: [docs/interactive/deploy-gcp.html](https://shramanpadhalni-web.github.io/undertone/docs/interactive/deploy-gcp.html)

The hub runs on Cloud Run and only takes traffic from your network. Cloud SQL has a private address. The hub connects to that address and still checks the name in the certificate.

## How much is needed

One hub with half a processor and 1 GB of memory took about 870 uploads a second on my computer. None failed, and 99 of 100 were answered within 47 ms. A site sends one every ten seconds, so speed is not what ends first. What ends first is something else: the keys of all sites are one setting of the hub today, and clouds limit its size. That is enough for about 1,500 sites on AWS and Google Cloud and about 600 on Azure. More sites need the keys in a table. The database ran on the same machine, so expect less in a cloud. Two copies run because one can fail, not because the load needs it.
