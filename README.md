# 100 Days of Clouds with KodeKloud - Days 11 - 20


Lets knock out the next 10 days. 


## Day 20: Create IAM Role for EC2 with Policy Attachment
## Day 19: Attach IAM Policy to IAM User
## Day 18: Create Read-Only IAM Policy for EC2 Console Access
## Day 17: Create IAM Group
## Day 16: Create IAM User
## Day 15: Create Volume Snapshot
## Day 14: Terminate EC2 Instance
## Day 13: Create AMI from EC2 Instance



## Day 12: Attach Volume to EC2 Instance

Navigate to your EC2 instance and click on it. Under Actions > Storage > Attach volume. Then find the volume named in the lab and choose the Device name to be `/dev/sdb `. Finally press Attach volume. 

To verify the volume has been attached, go to the EC2 instance highlight it. Then click on the Storage tab. You should see the new volume under here. 

## Day 11: Attach Elastic Network Interface to EC2 Instance

Navigate to your EC2 instance and click on it. Under Actions > Networking > Attach network interface. Then find the new ENI and attach it. 

You can see if it's attached by going to the instance again, highlighting it and looking under the Networking tab. If you scroll to the bottom, you should see both ENIs. 
