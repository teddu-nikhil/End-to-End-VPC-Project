# End-to-End-VPC-Project
VPC Project with Networking
Skip to content
Navigation Menu
Products
Developers
Businesses
Resources
Pricing
devopsmate7
End-End-VPC-project
Repository navigation
Code
Issues
Pull requests
Actions
Projects
Security and quality
Insights
devopsmate7
End-End-VPC-project
Public
Go to file
devopsmate7
devopsmate7
Fix Mermaid class syntax
a0014cb
 · 
6 months ago
Name		
README.md
Fix Mermaid class syntax
6 months ago
deploy-ec2-apache.sh
Add VPC complete networking project
6 months ago
index.html
Add VPC complete networking project
6 months ago
styles.css
Add VPC complete networking project
6 months ago
Repository files navigation
README
AWS VPC Networking Banner

AWS VPC Subnets Route Tables NAT Gateway

Project 02 (AWS): VPC Complete Networking + EC2 Deployment
Welcome to the VPC hands-on project. In this project, you will create your own AWS network with public/private subnets, route tables, Internet Gateway, NAT Gateway, and an EC2 server running inside your custom VPC.

Goal: Understand the real traffic flow: VPC → subnets → route tables → IGW/NAT → EC2 deployment.

Project Snapshot
Area	Details
Cloud	AWS
Service	VPC + EC2
Network	2 Public subnets + 2 Private subnets
Internet Access	IGW for public, NAT Gateway for private outbound
App Server	Ubuntu EC2 in public subnet
Final Output	Web app running inside your own custom VPC
Agenda (What we will build)
Build a VPC with:
Internet Gateway (IGW)
2 Public subnets + Public Route Table
2 Private subnets + Private Route Table
NAT Gateway for private outbound internet access
Launch an EC2 instance inside the Public subnet of our custom VPC.
Deploy a simple web page (DevOps workflow) by running:
./deploy-ec2-apache.sh
Verify:
Browser can access via EC2 Public IP
Private subnet has no public inbound, but can reach the internet outbound (via NAT)
End of Project (What you achieve)
You understand how traffic flows in a real VPC:
Public subnets: inbound HTTP/SSH reaches EC2 through IGW route table
Private subnets: outbound internet uses NAT, but direct inbound is blocked
You can deploy a real website on EC2 (Ubuntu + Apache2) and serve content from:
/var/www/html
Final result: your server runs inside the network you created.
Architecture
1) VPC Networking Flow (2 Public + 2 Private Subnets)

2) EC2 Deployment Flow (DevOps engineer installs Apache + deploys app)

SECTION 1: Create VPC (Networking)
Step 1.1 Create VPC
AWS Console → search VPC → open VPC service
Go to Your VPCs → Create VPC
Create only VPC:
Name: project02-vpc
IPv4 CIDR: 10.0.0.0/16
Step 1.2 Create 2 Public and 2 Private Subnets
Create 4 subnets inside project02-vpc:

Subnet name	CIDR	Type
public-subnet-1	10.0.1.0/24	Public
public-subnet-2	10.0.2.0/24	Public
private-subnet-1	10.0.3.0/24	Private
private-subnet-2	10.0.4.0/24	Private
Use different Availability Zones if possible.

Step 1.3 Create Internet Gateway (IGW)
VPC → Internet Gateways → Create internet gateway
Name: project02-igw
Attach it to project02-vpc
Step 1.4 Create 2 Route Tables
Create two route tables inside project02-vpc:

Public Route Table

Name: public-rt
Add route:
Destination: 0.0.0.0/0
Target: project02-igw
Associate:
public-subnet-1
public-subnet-2
Private Route Table

Name: private-rt
Associate:
private-subnet-1
private-subnet-2
At this point:

Public subnets are public because they use route 0.0.0.0/0 -> IGW
Private subnets are private because there is no direct IGW route
Step 1.5 Create NAT Gateway (for private subnet outbound)
Allocate an Elastic IP
Create NAT Gateway in public-subnet-1
Go to private-rt
Add route:
Destination: 0.0.0.0/0
Target: NAT Gateway
Now private subnets can access internet outbound, but public internet cannot directly enter private subnet.

SECTION 2: Security Group (allow web access)
Create a Security Group for EC2 in Public subnet:

Inbound:
SSH (22) → My IP (recommended)
HTTP (80) → Anywhere (for students to see the page)
SECTION 3: Launch EC2 in Public subnet
EC2 → Launch Instance
Choose Ubuntu 22.04 LTS
Network settings:
VPC: project02-vpc
Subnet: public-subnet-1
Auto-assign Public IP: Enable
Attach the Security Group (allow 22/80)
Wait for instance status checks to pass
SECTION 4: Deploy web page (run one script)
Step 4.1 Connect to EC2
Use Option A (MobaXterm) or Option B (Console Connect).

Step 4.2 Clone this VPC repo and deploy
After you connect, run:

mkdir -p ec2appdeployment
cd ec2appdeployment

git clone https://github.com/devopsmate7/End-End-VPC-project.git .
chmod +x ./deploy-ec2-apache.sh
./deploy-ec2-apache.sh
Step 4.3 Verify
Open in browser:

http://<EC2_PUBLIC_IP>
Final output: the application is running on an EC2 server inside the custom VPC network you created.

Cleanup (avoid charges)
Terminate EC2 first, then delete:

NAT Gateway
Subnets
Route tables
VPC
About
No description, website, or topics provided.
Resources
Readme
Activity
Stars
0 stars
Watchers
0 watching
Forks
0 forks
Report repository
Releases
No releases published
Contributors
1
 (1)
@devopsmate7
devopsmate7Balu
Languages
CSS
46.6%
HTML
27.3%
Shell
26.1%
Footer
© 2026 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
Community
Docs
Contact
Manage cookies
Do not share my personal information
