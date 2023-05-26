# Cloud Network Security

## Questions

### What are some of the key features of the VPC model?
    
Key features of the VPC model:

- Virtual Private Cloud (VPC): A VPC is a virtual network within a cloud environment that provides isolation and segmentation for resources deployed in the cloud. It allows you to create and control a logically isolated section of the cloud where you can define IP ranges, subnets, route tables, and network gateways.
- Subnets: Subnets are subdivisions of a VPC network where you can place resources such as virtual machines (VMs) or containers. They allow for further segmentation and control within the VPC.
- Security Groups: Security groups act as virtual firewalls that control inbound and outbound traffic to resources within the VPC. You can define rules to allow or deny specific types of traffic based on protocols, ports, and source/destination IP addresses.
- Network Access Control Lists (ACLs): ACLs are stateless firewall rules that operate at the subnet level. They provide an additional layer of security by filtering traffic between subnets within the VPC.
- Internet Gateway: An internet gateway allows resources within the VPC to communicate with the internet. It serves as a bridge between the VPC and the public internet, enabling inbound and outbound internet connectivity.
- Virtual Private Gateway: A virtual private gateway facilitates secure communication between the VPC and remote networks, such as an on-premises data center or another cloud environment, using encrypted VPN connections.
- Route Tables: Route tables define the paths for network traffic within the VPC. They determine how traffic is routed between subnets, gateways, and external networks.

### What are the three tiers that comprise the three-tier architecture model?
    
The three tiers of the three-tier architecture model are:

- Presentation Tier (or User Interface Tier): This tier represents the user interface or the front-end of the application. It is responsible for presenting the information to users and receiving user inputs. Typically, it includes components such as web browsers, mobile applications, or desktop applications.
- Application Tier (or Business Logic Tier): The application tier contains the business logic and processes that handle the core functionality of the application. It processes user requests from the presentation tier, performs calculations, interacts with databases or external services, and generates dynamic content. It is often implemented using application servers, web services, or APIs.
- Data Tier (or Database Tier): The data tier stores and manages the application's data. It includes databases or data storage systems that persistently store and retrieve data required by the application. This tier ensures data integrity, security, and efficient data access. Common examples include relational databases (e.g., MySQL, PostgreSQL) or NoSQL databases (e.g., MongoDB, Cassandra).    
    
### Describe the differences between a VPC and a VPN to someone you know from your previous job.

Differences between a VPC and a VPN:
VPC (Virtual Private Cloud):

- A VPC is a virtual network within a cloud environment (e.g., Amazon Web Services' AWS VPC or Microsoft Azure's Virtual Network) that provides isolation and control over network resources deployed in the cloud.
- It allows you to create and manage virtual networks, subnets, IP ranges, security groups, and network gateways to establish a private, isolated cloud environment.
- VPCs provide network-level segregation and control within the cloud environment, enabling organizations to securely deploy and connect their cloud resources.

VPN (Virtual Private Network):

- A VPN is a secure tunnel that extends a private network (e.g., an on-premises network) over a public network (e.g., the internet). It allows remote users or branch offices to securely access the private network over an encrypted connection.
- VPNs provide secure connectivity by encrypting traffic between the user's device and the private network, ensuring data confidentiality and integrity.
- VPNs are commonly used to establish secure connections between remote locations, such as connecting branch offices to a central corporate network, or enabling remote workers to access resources on the corporate network.