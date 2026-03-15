# Cloud-Computing-Basics


# Cloud Computing Basics – Pricing Comparison (AWS, GCP, Azure)

# Step 1 – Create Free-Tier Cloud Accounts

## 1. Amazon Web Services (AWS)

1. Navigate to the AWS Free Tier page.
2. Click **Create a Free Account**.
3. Enter:

   * Email address
   * Password
   * AWS account name
4. Provide contact details.
5. Add a debit or credit card for identity verification.
6. Verify your phone number using the SMS code sent by AWS.
7. Select **Basic Support Plan (Free)**.
8. Access the **AWS Management Console** once account setup is complete.

Result:
The account provides **12 months of free-tier services**, including limited usage of EC2, S3, and RDS.
## 2. Google Cloud Platform (GCP)

1. Go to the Google Cloud homepage.
2. Click **Get Started for Free**.
3. Sign in with a Google account.
4. Create a new **Google Cloud project**.
5. Provide billing information (card required for verification).
6. Accept the terms and activate the account.

Result:
GCP provides **$300 in free credits** for the first 90 days and access to always-free resources such as small compute instances.

## 3. Microsoft Azure

1. Navigate to the Azure Free Account page.
2. Click **Start Free**.
3. Sign in with a Microsoft account.
4. Enter personal information and billing details.
5. Verify identity through phone or card confirmation.
6. Complete the account setup.

Result:
Azure provides **$200 in free credits for 30 days** and several services free for 12 months.

## AWS Pricing Calculator

Steps:

1. Open the **AWS Pricing Calculator**.
2. Select **Amazon EC2** (virtual machine service).
3. Configure:

   * Instance type (example: t3.micro)
   * Region (example: US East – N. Virginia)
   * Operating system: Linux
   * Usage: 730 hours per month
4. Add the estimate and generate the monthly cost.

## Google Cloud Pricing Calculator

Steps:

1. Open the **Google Cloud Pricing Calculator**.
2. Select **Compute Engine**.
3. Configure:

   * Machine type: e2-micro
   * Region: US Central
   * Usage hours: 730 hours per month
4. Generate the cost estimate.

## Azure Pricing Calculator

Steps:

1. Open the **Azure Pricing Calculator**.
2. Select **Virtual Machines**.
3. Configure:

   * VM type: B1s
   * Operating system: Linux
   * Region: East US
4. View the estimated monthly cost.



# Step 3 – Compare Pricing Across Regions

To understand regional pricing differences, the same virtual machine configuration was tested across multiple regions.
 regions used:

* US East
* Europe West
* Asia Pacific

| Provider | Region                | Instance Type | Estimated Monthly Cost |
| -------- | --------------------- | ------------- | ---------------------- |
| AWS      | US East (N. Virginia) | t3.micro      | ~$7.50                 |
| AWS      | Europe (London)       | t3.micro      | ~$8.70                 |
| AWS      | Asia Pacific (Tokyo)  | t3.micro      | ~$9.30                 |
| GCP      | US Central            | e2-micro      | ~$6.00                 |
| Azure    | East US               | B1s           | ~$7.60                 |

Observation:

* US regions tend to be the cheapest.
* European regions have slightly higher pricing.
* Asia-Pacific regions are often the most expensive.


# Lessons Learned

* Cloud providers use a **pay-as-you-go pricing model**.
* Pricing calculators help estimate costs before deploying infrastructure.
* Cloud pricing varies depending on:

  * Region
  * Instance type
  * Operating system
  * Usage hours
* Different providers offer competitive pricing for different workloads.


