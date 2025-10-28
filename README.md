Recently worked on deploying AWS EC2 instances using Terraform with automation and configuration best practices.
Key Highlights:

* Created an EC2 instance using Terraform with a defined key pair and security group for SSH access.
* Utilized a terraform.tfvars file to manage variable inputs efficiently and maintain clean, reusable code.
* Deployed instances in two AWS regions — ap-south-1 (Mumbai) and us-east-1 (N. Virginia) for multi-region testing and redundancy setup.

🧩 Interesting Observation:
After deploying in the second region (us-east-1), the first instance in ap-south-1 was automatically terminated.
Reason:
Terraform maintains a single state file that tracks all resources it manages. When I switched the provider region and applied changes again without separating state files or using workspaces, Terraform detected the change as a **modification to the existing resource**, not a new one — hence, it destroyed the previous instance to create the new one in the updated region.

🛠️ Key Learning:
To manage multi-region deployments safely, use:

* Separate state files or workspaces for each region, or
* Multiple provider blocks with aliases to handle parallel regional resources.

