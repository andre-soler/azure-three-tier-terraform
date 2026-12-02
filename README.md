# Azure Three-Tier Architecture with Terraform

> **Status: work in progress.** This README describes the target design. Each section
> is updated as the phases below are completed.

A production-style three-tier application on Microsoft Azure, built entirely as code
with Terraform. Each tier lives in its own subnet and can only talk to its neighbour,
so a compromise of the public-facing tier does not give direct access to the data.

## Architecture

```mermaid
flowchart TB
    user([User]) -->|HTTP/HTTPS| plb[Public Load Balancer]

    subgraph vnet["Virtual Network"]
        subgraph web["Web subnet"]
            nginx[Nginx<br/>VM Scale Set]
        end
        subgraph app["App subnet"]
            ilb[Internal Load Balancer] --> api[API<br/>VM Scale Set]
        end
        subgraph data["Data subnet"]
            db[(Azure Database<br/>for MySQL<br/>Flexible Server)]
        end
    end

    plb --> nginx
    nginx -->|reverse proxy| ilb
    api -->|MySQL 3306| db
```

| Tier | Azure services | Reachable from |
|---|---|---|
| Web | Public Load Balancer, VM Scale Set running Nginx | Internet (HTTP/HTTPS only) |
| Application | Internal Load Balancer, VM Scale Set running the API | Web subnet only |
| Data | Azure Database for MySQL Flexible Server, private access only | App subnet only |

## Security design

- **Network isolation:** one subnet per tier, each with a Network Security Group that
  allows only the traffic from the tier in front of it and denies the rest.
- **No public IPs** on application servers or the database. The only public entry point
  is the load balancer.
- **Private database:** MySQL is reachable only inside the virtual network, through a
  private DNS zone.
- **No secrets in code:** credentials are generated at deploy time and never committed;
  Terraform state and plan files are excluded from Git.

## Roadmap

- [ ] Phase 0: repository and Terraform setup
- [ ] Phase 1: network (virtual network, subnets, network security groups)
- [ ] Phase 2: data tier (private MySQL Flexible Server)
- [ ] Phase 3: application tier (API on a VM Scale Set behind an internal load balancer)
- [ ] Phase 4: web tier (Nginx on a VM Scale Set behind a public load balancer)
- [ ] Phase 5: isolation tests (web cannot reach the database directly)
- [ ] Phase 6: documentation, evidence and teardown

## Tech stack

`Terraform` · `Microsoft Azure` · `Azure Virtual Network` · `Network Security Groups` ·
`Azure Load Balancer` · `Virtual Machine Scale Sets` · `Azure Database for MySQL` · `Nginx` · `cloud-init`

## How to run

_To be completed in Phase 6._

## Cost note

The lab runs on an Azure for Students subscription. Every resource is created with
`terraform apply` for a work session and removed with `terraform destroy` at the end of it.

## Author

**André Soler** · [GitHub](https://github.com/andre-soler) · [LinkedIn](https://linkedin.com/in/andresolereng)
