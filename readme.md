# **Volume Backup Using Lambda**

## **Project Description**

This project demonstrates how to automate Amazon EBS volume backups using AWS Lambda and EC2.

In a traditional setup, EBS snapshots are created manually, which is time-consuming and error-prone. This project introduces a serverless automation approach using AWS Lambda to automatically detect EC2 attached EBS volumes and create snapshots.

- Automate EBS snapshot creation

- Reduce manual intervention

- Improve data reliability

- Implement serverless backup solution

- Enable fast recovery using snapshots

## **services Used**

- AWS EC2 – Hosts EBS volumes

- Amazon EBS – Block storage service

- AWS Lambda – Backup automation

- AWS IAM – Permissions & access control

## Architecture

![alt text](<volumebcklambda img/WhatsApp Image 2026-02-09 at 5.54.23 PM.jpeg>)

## **Implementaion Steps**

### Step 1: Launch EC2 Instance & Attach EBS Volume

Go to EC2 → Launch Instance

Select Amazon Linux 2 AMI

Choose instance type → t3.micro (Free tier)

Configure storage → Add EBS Volume

Launch the instance

![alt text](<volumebcklambda img/img.jpeg>)

### Step 2: Create IAM Role for Lambda

Go to IAM → Roles → Create Role

Select AWS Service → Lambda

Attach policy → Create custom policy

Role Name → AmazonEC2FullAccess

![alt text](<volumebcklambda img/Screenshot (61).png>)

![alt text](<volumebcklambda img/Screenshot (60).png>)

### Step 3: Create AWS Lambda Function

Go to AWS Lambda → Create Function

Choose Author from scratch

Function name → volume-backup

Runtime → Python 3.12

Execution role → Use existing role

Select → Lambdaec2fullaccessrole

Click Create Function

![alt text](<volumebcklambda img/Screenshot (58).png>)

Added IAM role created in Step 2.

![alt text](<volumebcklambda img/Screenshot (62).png>)
### Step 4: Add Lambda Function Code
Paste the following Python code:
```
import boto3
 
def lambda_handler(event, context):
    regions = []
 
    # Get a list of all regions
    ec2_client = boto3.client('ec2')
    regions_response = ec2_client.describe_regions()
    for region in regions_response['Regions']:
        regions.append(region['RegionName'])
 
    snapshots_created = []
 
    # Iterate through each region
    for region in regions:
        print(f"Processing region: {region}")
        ec2 = boto3.client('ec2', region_name=region)
 
        # Get all volumes in 'in-use' state
        volumes = ec2.describe_volumes(Filters=[{'Name': 'status', 'Values': ['in-use']}])['Volumes']
 
        for volume in volumes:
            volume_id = volume['VolumeId']
            print(f"Creating snapshot for Volume: {volume_id}")
 
            # Create a snapshot
            try:
                snapshot = ec2.create_snapshot(
                    VolumeId=volume_id,
                    Description=f"Snapshot of {volume_id} from region {region}"
                )
                snapshots_created.append({
                    "Region": region,
                    "VolumeId": volume_id,
                    "SnapshotId": snapshot['SnapshotId']
                })
                print(f"Snapshot created: {snapshot['SnapshotId']}")
            except Exception as e:
                print(f"Error creating snapshot for volume {volume_id} in region {region}: {str(e)}")
 
    return {
        "statusCode": 200,
        "body": f"Snapshots created: {snapshots_created}"
    }
```
![alt text](<volumebcklambda img/Screenshot (59).png>)

### Step 5: Testing and Deployment

**Test Phase**

Created a  event 

Click Test.

Expected Outcome: The Execution Results should show "Succeeded", statuscode:200 .

![alt text](<volumebcklambda img/Screenshot (57).png>)

**Deployment Phase**

Click Deploy to push the latest code changes.

Navigated to the EC2 Snapshots Console to verify that new snapshots are appearing for your tagged volumes.

![alt text](<volumebcklambda img/Screenshot (63).png>)

### Conclusion

The Volume Backup using AWS Lambda project successfully demonstrates how cloud automation can be leveraged to build a reliable, secure, and serverless backup solution for Amazon EBS volumes attached to EC2 instances.

By automating the snapshot creation process, this project eliminates manual intervention, reduces operational overhead, and minimizes the risk of human error. The implementation ensures consistent backups, improved data protection, and enhanced disaster recovery readiness, making it suitable for real-world production environments.