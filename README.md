<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101827,45:FF9900,100:2563EB&height=220&section=header&text=AWS%20CLOUD%20SOLUTION&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=TOMORROW%20DAY%20%7C%20MULTI-TIER%20INFRASTRUCTURE%20%7C%20CLOUDFORMATION&descAlignY=62&descSize=14" width="100%" alt="AWS Tomorrow Day project banner"/>

# ☁️ AWS Cloud Solution for Tomorrow Day

### Academic Cloud Infrastructure & Infrastructure-as-Code Project

<p>
  <img src="https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Amazon-VPC-8C4FFF?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon VPC"/>
  <img src="https://img.shields.io/badge/Amazon-EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white" alt="Amazon EC2"/>
  <img src="https://img.shields.io/badge/Amazon-RDS-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white" alt="Amazon RDS"/>
  <img src="https://img.shields.io/badge/AWS-CloudFormation-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="CloudFormation"/>
  <img src="https://img.shields.io/badge/Status-Completed-198754?style=for-the-badge" alt="Completed"/>
</p>

**Designing, deploying, automating, and validating a segmented AWS web-and-database infrastructure for the Tomorrow Day case study.**

[Architecture](#-architecture) · [AWS Services](#-aws-services) · [Security](#-security-architecture) · [CloudFormation](#-infrastructure-as-code) · [Testing](#-testing--validation) · [Screenshots](#-implementation-evidence)

</div>

---

## 📌 Project Overview

This project presents an **AWS cloud infrastructure solution for the Tomorrow Day case study**, a global news and business information platform serving a large audience across Asia.

The case study explores migrating infrastructure away from a traditional physical data-centre environment to AWS. The proposed solution focuses on a practical, two-tier web and database architecture with network separation, security-group-based access control, managed database services, and repeatable infrastructure deployment through **AWS CloudFormation**.

### Project focus

| Focus area | Implementation |
|---|---|
| ☁️ Cloud networking | Amazon VPC, public/private subnets, Internet Gateway and route table |
| 🖥️ Web tier | Amazon EC2 running Amazon Linux 2023 and Apache HTTP Server |
| 🗄️ Database tier | Amazon RDS for MySQL in a private DB subnet group |
| 🔐 Network security | Separate web and database Security Groups |
| 🔄 Application connectivity | EC2-to-RDS communication over MySQL TCP/3306 |
| ⚙️ Infrastructure as Code | Parameterized AWS CloudFormation YAML template |
| 🧪 Validation | Web access, database connectivity, subnet placement and security checks |

> **Project context:** This is an academic case-study implementation. It is not an actual production environment of Tomorrow Day or News Corp, and it is not sized or validated for the case study's full global audience.

## 🎯 Case Study & Requirements

Tomorrow Day is described in the case study as a global provider of news and business information services.

The case-study context identifies an Asia-Pacific audience of approximately **12.8 million users**, generating around **90 million page views per month**. The existing infrastructure is described as operating from a physical data centre in China, with the data-centre lease approaching expiration.

The proposed AWS solution is intended to explore the following objectives:

- Reduce latency for users in Asia.
- Reduce dependence on physical data-centre infrastructure.
- Lower infrastructure maintenance overhead.
- Enable faster and more repeatable infrastructure deployment.
- Improve the ability to scale cloud resources.
- Explore availability and reliability considerations.
- Separate the web and database layers.
- Apply network-level access controls.
- Consider cloud resource costs.

The deployed project is a **foundational academic implementation** of the case study requirements. Production-scale capabilities such as load balancing, Auto Scaling and Multi-AZ database deployment are listed as future improvements, not as implemented features.

## 🏗️ Architecture

### High-level architecture

The solution uses a VPC with one public subnet for the EC2 web server and two private subnets associated with the RDS DB subnet group.

<div align="center">

![Tomorrow Day AWS Architecture](architecture/tomorrow-day-architecture.png)

<sub>Project architecture diagram — see the editable diagrams.net source in the <code>architecture/</code> directory.</sub>

</div>

### Architecture flow

```mermaid
flowchart LR
    U([Internet Users]) --> IGW[Internet Gateway]
    subgraph VPC["AWS VPC · 10.0.0.0/16"]
        subgraph PUB["Public Subnet · 10.0.1.0/24"]
            EC2["Amazon EC2<br/>Amazon Linux 2023<br/>Apache HTTP Server"]
            WEBSG["Web Security Group<br/>HTTP 80 · SSH 22 from My IP"]
        end
        subgraph PRIV["Private DB Subnet Group"]
            P1["Private Subnet<br/>10.0.2.0/24"]
            P2["Private Subnet 2<br/>10.0.3.0/24"]
            RDS[("Amazon RDS<br/>MySQL · No public access")]
            DBSG["Database Security Group<br/>MySQL 3306 from Web SG"]
        end
    end
    IGW --> EC2
    EC2 -->|"MySQL · TCP 3306"| RDS
    WEBSG -. controls .-> EC2
    DBSG -. controls .-> RDS
```

### Traffic flow

1. Internet users send HTTP requests towards the public web tier.
2. The VPC's Internet Gateway provides internet connectivity for the public subnet.
3. The public route table directs the default route (`0.0.0.0/0`) to the Internet Gateway.
4. The Amazon EC2 instance hosts the Apache web page.
5. The web server communicates with Amazon RDS over **MySQL TCP port 3306**.
6. The database Security Group permits this database traffic from the **Web Server Security Group**.
7. Amazon RDS is configured with **Public Access = No** and is associated with the private DB subnet group.

> The database does not receive direct internet traffic. The two private subnets are used by the RDS DB subnet group; their presence alone does not mean that an RDS Multi-AZ deployment was configured.

## ☁️ AWS Services

| AWS service / component | Role in this project |
|---|---|
| **Amazon VPC** | Provides the isolated cloud network |
| **Internet Gateway** | Provides internet connectivity for the public subnet |
| **Amazon EC2** | Hosts the web server |
| **Amazon RDS for MySQL** | Provides the managed relational database |
| **Security Groups** | Control network access to the web and database tiers |
| **Route Table** | Controls traffic routing for the public subnet |
| **RDS DB Subnet Group** | Associates RDS with private subnets |
| **AWS CloudFormation** | Defines and provisions infrastructure as code |
| **AWS IAM** | Supports identity and access configuration for AWS resources |

## 🌐 Network Architecture

### VPC configuration

| Property | Value |
|---|---|
| VPC name | `IT20263980_VPC` |
| CIDR block | `10.0.0.0/16` |
| Internet Gateway | `IT20263980_IGW` |
| Public route table | `IT20263980_PublicRT` |

The VPC provides an isolated network boundary for the Tomorrow Day application components.

### Subnet design

| Subnet | CIDR | Type | Intended resource |
|---|---|---|---|
| Public Subnet | `10.0.1.0/24` | Public | EC2 web server |
| Private Subnet | `10.0.2.0/24` | Private | RDS DB subnet group |
| Private Subnet 2 | `10.0.3.0/24` | Private | RDS DB subnet group |

### Internet Gateway & route table

| Component | Configuration |
|---|---|
| Internet Gateway name | `IT20263980_IGW` |
| Public route table | `IT20263980_PublicRT` |
| Destination | `0.0.0.0/0` |
| Target | Internet Gateway |

The public route table provides a default route through the Internet Gateway for the public subnet. The private database subnets are not intended to expose the database directly to the internet.

## 🔐 Security Architecture

Separate Security Groups are used for the web and database layers to control inbound access.

### Web Server Security Group

**Name:** `IT20263980_WebSG`

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| HTTP | `80` | `0.0.0.0/0` | Public web access |
| SSH | `22` | My IP | Administrator access |

The web server allows the required outbound communication.

### Database Security Group

**Name:** `IT20263980_DB-SG`

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| MySQL | `3306` | Web Server Security Group | Application-to-database communication |

The database Security Group does not allow MySQL access from the public internet.

### Security relationship

```text
Internet
   |
   | HTTP :80
   v
[ Web Security Group ]
   |
   v
[ EC2 Web Server ]
   |
   | MySQL :3306
   | Source = Web Security Group
   v
[ DB Security Group ]
   |
   v
[ RDS MySQL ]
```

This implements a basic **two-tier network security architecture**, separating public web access from private database connectivity.

## 💻 Amazon EC2 Web Server

| Property | Value |
|---|---|
| Resource name | `IT20263980_WebServer` |
| Operating system | Amazon Linux 2023 |
| Web service | Apache HTTP Server |
| Network placement | Public Subnet |
| Internet access | Enabled |
| HTTP port | `80` |
| SSH port | `22` |

The EC2 instance hosts a simple Apache web page representing the Tomorrow Day application layer.

### Deployed test page

The deployed page displays:

```text
Tomorrow Day - AWS Cloud Solution
Student ID: IT20263980
Web Server: Amazon EC2
```

The identifier shown on the test page is the same fictional/placeholder academic identifier used for AWS resource naming.

## 🗄️ Amazon RDS for MySQL

| Property | Value |
|---|---|
| Resource name | `IT20263980_Database` |
| Database engine | MySQL |
| Network placement | Private subnets |
| Public access | No |
| Database port | `3306` |
| DB subnet group | `IT20263980_DBSubnetGroup` |
| Security Group | `IT20263980_DB-SG` |

### Database security characteristics

- Public accessibility is disabled.
- The database is not intended to be directly reachable from the internet.
- MySQL traffic is allowed only from the web-server Security Group.
- The DB subnet group contains the two configured private subnets.

## ⚙️ Infrastructure as Code

### AWS CloudFormation

The infrastructure was also implemented using **AWS CloudFormation**. CloudFormation allows AWS resources to be described in a YAML template and provisioned as a stack, rather than creating each resource individually through the AWS Management Console.

**Template location:**

```text
cloudformation/
└── tomorrow-day-infrastructure.yaml
```

The CloudFormation template defines the following resource areas:

- VPC
- Internet Gateway
- Public subnet
- Private subnets
- Route table and route table associations
- Web Security Group
- Database Security Group
- EC2 web server
- RDS MySQL database
- RDS DB subnet group

### CloudFormation stack

| Property | Value |
|---|---|
| Stack name | `IT20263980_CloudFormation` |
| Template | `cloudformation/tomorrow-day-infrastructure.yaml` |
| Deployment status documented | `CREATE_COMPLETE` |

The stack was successfully deployed and verified through the AWS CloudFormation console, as documented in the project evidence.

## 🏷️ Resource Naming Convention

A consistent naming convention was used throughout the implementation.

| Resource | Name |
|---|---|
| VPC | `IT20263980_VPC` |
| Public Subnet | `IT20263980_PublicSubnet` |
| Private Subnet | `IT20263980_PrivateSubnet` |
| Private Subnet 2 | `IT20263980_PrivateSubnet_2` |
| Internet Gateway | `IT20263980_IGW` |
| Route Table | `IT20263980_PublicRT` |
| Web Security Group | `IT20263980_WebSG` |
| DB Security Group | `IT20263980_DB-SG` |
| EC2 | `IT20263980_WebServer` |
| RDS | `IT20263980_Database` |
| DB Subnet Group | `IT20263980_DBSubnetGroup` |
| CloudFormation Stack | `IT20263980_CloudFormation` |

### Academic identifier note

`IT20263980` is a **fictional/placeholder academic identifier** used for this case-study implementation. It is used only to keep resource names and documentation consistent and does not represent an actual student identification number.

### Resource tags

The following tags were used where applicable:

| Key | Value |
|---|---|
| `StudentID` | `IT20263980` |
| `Project` | `TomorrowDay` |
| `Environment` | `Assignment` |
| `Owner` | `D.Heshan.Lakshitha` |

The `StudentID` tag uses the same fictional identifier for consistency.

## 🧪 Testing & Validation

The deployed infrastructure was tested to verify the main functional and security requirements documented for the project.

<details>
<summary><b>1. Web server accessibility — Passed</b></summary>

The EC2 web server was accessed through its public IP address.

Expected test page:

```text
Tomorrow Day - AWS Cloud Solution
Student ID: IT20263980
Web Server: Amazon EC2
```

**Documented status:** ✅ Passed

</details>

<details>
<summary><b>2. EC2-to-RDS connectivity — Passed</b></summary>

Connectivity from the EC2 web server to the RDS MySQL database was tested using the MySQL client.

Example command:

```bash
mysql -h <RDS-ENDPOINT> -u admin -p
```

This validates that the web server can reach the database over TCP port `3306`, as permitted by the database Security Group.

**Documented status:** ✅ Passed

</details>

<details>
<summary><b>3. RDS public access — Passed</b></summary>

The RDS configuration was inspected to verify:

```text
Public Access = No
```

This confirms that the database is not directly exposed to the public internet.

**Documented status:** ✅ Passed

</details>

<details>
<summary><b>4. Security Group validation — Passed</b></summary>

The database Security Group was verified for:

```text
Protocol: MySQL
Port:     3306
Source:   Web Server Security Group
```

The web Security Group was verified for:

```text
Protocol: HTTP
Port:     80
Source:   0.0.0.0/0
```

Administrative SSH access was configured from the administrator's specified source (`My IP`).

**Documented status:** ✅ Passed

</details>

<details>
<summary><b>5. Subnet placement validation — Passed</b></summary>

The EC2 instance was verified in:

```text
Public Subnet
10.0.1.0/24
```

The RDS DB subnet group was verified with:

```text
Private Subnet
10.0.2.0/24

Private Subnet 2
10.0.3.0/24
```

**Documented status:** ✅ Passed

</details>

## 📸 Implementation Evidence

Screenshots documenting the implementation and testing are organized under the `screenshots/` directory.

### Task 3 — AWS implementation

**Location:** `screenshots/task-03-implementation/`

Evidence includes:

- VPC configuration
- Internet Gateway
- Web and database Security Groups
- EC2 configuration
- Web server browser test
- RDS configuration
- Public and private subnet configuration
- Database security configuration

<details>
<summary><b>View Task 3 screenshot files</b></summary>

| Evidence | Screenshot |
|---|---|
| VPC details | `01_VPC_Details.png` |
| VPC details — additional view 1 | `01_VPC_Details_01.png` |
| VPC details — additional view 2 | `01_VPC_Details_02.png` |
| Internet Gateway | `02_Internet_Gateway.png` |
| Web Security Group | `03_Web_Security_Group.png` |
| Web server browser test | `04_Web_Server_Browser.png` |
| EC2 details | `05_EC2_Details.png` |
| RDS details | `06_RDS_Details.png` |
| RDS Security Group | `07_RDS_Security_Group.png` |
| EC2 public subnet | `08_EC2_Public_Subnet.png` |
| Private subnet 2 | `09_Private_Subnet_2.png` |
| RDS private subnet | `09_RDS_Private_Subnet.png` |
| Database Security Group | `10_DB_Security_Group.png` |
| Web server creation | `Webserver_creation.png` |

</details>

### Task 4 — CloudFormation

**Location:** `screenshots/task-04-cloudformation/`

Evidence includes stack creation, parameters, `CREATE_COMPLETE` status, stack resources and outputs, EC2 and RDS resources, Security Group configuration, and EC2-to-RDS connectivity.

<details>
<summary><b>View Task 4 screenshot files</b></summary>

| Evidence | Screenshot |
|---|---|
| Create stack | `01_CloudFormation_Create_Stack.png` |
| Stack parameters | `02_CloudFormation_Parameters.png` |
| CREATE_COMPLETE status | `03_CloudFormation_CREATE_COMPLETE.png` |
| Stack creation complete | `04_CloudFormation_Stack_Create_Complete.png` |
| Stack resources | `05_CloudFormation_Resources.png` |
| Stack outputs | `06_CloudFormation_Outputs.png` |
| CloudFormation EC2 details | `07_CF_EC2_Details.png` |
| CloudFormation web server test | `08_CF_WebServer_Test.png` |
| CloudFormation RDS details | `09_CF_RDS_Details.png` |
| CloudFormation DB Security Group | `10_CF_DB_SecurityGroup.png` |
| EC2-to-RDS connectivity | `11_CF_EC2_RDS_Connectivity.png` |

</details>

### Task 5 — Testing

**Location:** `screenshots/task-05-testing/`

<details>
<summary><b>View Task 5 screenshot files</b></summary>

| Evidence | Screenshot |
|---|---|
| RDS no public access | `17_RDS_No_Public_Access.png` |
| Database Security Group rules | `18_DB_Security_Group_Rules.png` |
| Web Security Group rules | `19_Web_Security_Group_Rules.png` |
| EC2 public subnet verification | `20_EC2_Public_Subnet_Verification.png` |
| RDS private subnet verification | `21_RDS_Private_Subnet_Verification.png` |

</details>

## 📁 Repository Structure

```text
AWS-Tomorrow-Day-Cloud-Solution/
│
├── README.md
│
├── architecture/
│   ├── tomorrow-day-architecture.drawio
│   └── tomorrow-day-architecture.png
│
├── cloudformation/
│   └── tomorrow-day-infrastructure.yaml
│
├── documentation/
│   ├── AWS_Tomorrow_Day_Assignment_Brief.pdf
│   └── AWS_Tomorrow_Day_Cloud_Solution_Report.pdf
│
├── screenshots/
│   ├── task-01-requirements/
│   │   └── README.md
│   ├── task-02-architecture/
│   │   └── architecture-diagram.png
│   ├── task-03-implementation/
│   ├── task-04-cloudformation/
│   └── task-05-testing/
│
└── .gitignore
```

## 🧾 Assignment Mapping

| Assignment task | Repository location |
|---|---|
| Task 1 — Requirements | `README.md` and `screenshots/task-01-requirements/` |
| Task 2 — Architecture | `architecture/` and `screenshots/task-02-architecture/` |
| Task 3 — AWS implementation | `screenshots/task-03-implementation/` |
| Task 4 — CloudFormation | `cloudformation/` and `screenshots/task-04-cloudformation/` |
| Task 5 — Testing & validation | `screenshots/task-05-testing/` |
| Original assignment | `documentation/AWS_Tomorrow_Day_Assignment_Brief.pdf` |
| Final project report | `documentation/AWS_Tomorrow_Day_Cloud_Solution_Report.pdf` |

## 🔐 GitHub & Credential Security

The following sensitive information must **never be committed** to a public GitHub repository:

- AWS Access Keys and Secret Access Keys
- Private SSH keys and `.pem` files
- RDS passwords
- API keys and access tokens
- Other credentials and secrets

Use parameters, secure references, or an appropriate secrets-management service instead of hardcoding sensitive values in source files. A `.gitignore` file should help prevent accidental uploads of sensitive files.

## 💰 Cost Considerations

Potential AWS charges for this type of implementation include:

- EC2 instance usage
- RDS instance usage
- EBS storage
- Data transfer
- Public IPv4 usage
- Other associated AWS service charges

Because this is an academic project, resources should be stopped or deleted when they are no longer required, where appropriate, to avoid unnecessary costs. Always verify the resources remaining in your AWS account after testing.

## 🚀 Future Improvements

The following are **proposed enhancements**, not features claimed as implemented in this project.

| Area | Possible improvement |
|---|---|
| High availability | Application Load Balancer, multiple EC2 instances, Auto Scaling Groups, Multi-AZ RDS |
| Performance | Amazon CloudFront, Amazon ElastiCache, regional infrastructure optimization |
| Security | AWS WAF, least-privilege IAM policies, AWS Secrets Manager, Systems Manager, CloudTrail |
| Monitoring | Amazon CloudWatch, CloudWatch Alarms, AWS CloudTrail, AWS Backup |
| DevOps | GitHub Actions, AWS CodePipeline, automated CloudFormation deployment, CI/CD and infrastructure testing |
| Scalability | Horizontally scalable web tier and managed database availability options |

### Conceptual production-oriented evolution

```mermaid
flowchart TD
    USERS([Users]) --> CF[Amazon CloudFront]
    CF --> ALB[Application Load Balancer]
    ALB --> ASG[Auto Scaling EC2 Web Tier]
    ASG --> DB[(Amazon RDS · Multi-AZ)]
    style USERS fill:#e8f1ff,stroke:#2563eb,color:#102a43
    style CF fill:#fff1df,stroke:#ff9900,color:#663c00
    style ALB fill:#fff1df,stroke:#ff9900,color:#663c00
    style ASG fill:#fff1df,stroke:#ff9900,color:#663c00
    style DB fill:#e8f1ff,stroke:#2563eb,color:#102a43
```

This is a conceptual direction for future development, not the architecture currently deployed in the project.

## 🧠 Key Learning Outcomes

Through this project, I gained practical experience and strengthened my understanding of:

- Designing AWS VPC architectures.
- Creating public and private subnets.
- Configuring Internet Gateways and route tables.
- Deploying EC2 instances.
- Configuring Apache web servers on Amazon Linux.
- Deploying Amazon RDS for MySQL.
- Creating and configuring Security Groups.
- Restricting database access using Security Group references.
- Understanding public versus private AWS resources.
- Testing EC2-to-RDS connectivity.
- Using AWS CloudFormation for Infrastructure as Code.
- Applying resource naming conventions and tags.
- Validating AWS infrastructure through practical testing.
- Documenting cloud infrastructure for technical and academic purposes.

## 📊 Project Outcome

The completed academic implementation demonstrates a foundational AWS two-tier architecture with:

- A public EC2 web server.
- A private RDS MySQL database.
- Network separation using VPC subnets.
- Security Group-controlled application-to-database communication.
- Infrastructure provisioning through AWS CloudFormation.
- Documented testing and validation evidence.

**Project status: Completed ✅**

The AWS infrastructure implementation, CloudFormation deployment, testing, screenshots, assignment documentation, and final report have been completed for the academic case study.

## 📚 Project Documentation & Resources

| Resource | Location |
|---|---|
| Assignment brief | `documentation/AWS_Tomorrow_Day_Assignment_Brief.pdf` |
| Final technical report | `documentation/AWS_Tomorrow_Day_Cloud_Solution_Report.pdf` |
| CloudFormation template | `cloudformation/tomorrow-day-infrastructure.yaml` |
| Editable architecture | `architecture/tomorrow-day-architecture.drawio` |
| Architecture image | `architecture/tomorrow-day-architecture.png` |

Useful AWS references:

- [Amazon VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon EC2 documentation](https://docs.aws.amazon.com/ec2/)
- [Amazon RDS for MySQL documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_MySQL.html)
- [AWS CloudFormation documentation](https://docs.aws.amazon.com/cloudformation/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

## 👨‍💻 Author

<div align="center">

### D. Heshan Lakshitha

**BSc (Hons) Information Technology — Computer Systems & Network Engineering**

Cloud Computing · DevOps · Infrastructure as Code · Linux · Networking · Cybersecurity

[![GitHub](https://img.shields.io/badge/GitHub-dhlakshitha--001-181717?style=for-the-badge&logo=github)](https://github.com/dhlakshitha-001)

</div>

---

<div align="center">

### ⚠️ Disclaimer

This repository was created for **academic and portfolio purposes** based on the Tomorrow Day case study.

The architecture and infrastructure presented here are a student implementation. They should not be interpreted as the actual infrastructure, architecture, configuration, or deployment of Tomorrow Day or News Corp.

The identifier `IT20263980` is a fictional/placeholder identifier used for academic resource naming and documentation consistency.

<br/>

**AWS Cloud Infrastructure · Infrastructure as Code · Cloud Security · DevOps**

*Design. Deploy. Validate. Keep learning.*

</div>
