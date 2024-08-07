# Introduction

# Vulerability Mangement

# Integration with Jenkins

When enabling Snyk, an Organization must exist in Snyk and the Snyk API token must have access to that Organization. The Snyk API token should be stored in Jenkins as a secret text credential.

## Navigate to the Snyk Organization

Once logged in to Snyk, select the organization for which you want to create a service account. You can do this by clicking on your organization's name in the top-left corner of the dashboard.

## Create a Service Account

1. Log in to **Snyk**.
2. In the organization dashboard, go to the **Settings** menu, usually found in the sidebar.
3. Click on the **Service Accounts** tab.
4. In the **Create a new service account** section, enter a name for the service account.
5. Choose **Org Project Manager** as the Role from the dropdown menu.
6. Click on **Create**.
7. A Snyk API token will be generated when the account is created.
8. Copy and securely store the API token, as it will only be displayed once. This token is crucial for integrating the service account with Jenkins.

## Store Snyk API Token in Jenkins

1. Log in to Jenkins and select the Managed Controller you want to integrate with Snyk.
2. From the Jenkins dashboard, click on **Manage Jenkins** on the left-hand menu.
3. Click on **Credentials** from the list of options in the **Security** section.
4. Scroll down to **Stores scoped to Jenkins** and select **System**.
5. Click on **Global credentials (unrestricted)** on the new dashboard.
6. Click on **Add Credentials** in the top-right corner of the dashboard.
7. A dashboard called **New Credentials** will open.
8. In the dropdown for **Kind**, choose **Secret Text**.
9. Select **Global** as the Scope.
10. Paste the Snyk API token into the **Secret** field.
11. Provide a unique name as the **ID** to identify these credentials in jobs and other configurations.
12. Optionally, you can provide a **Description**.
13. Click on **Create**.

## Configure Jenkins Jobs to Run Snyk Scans

Assuming you have already created a **Delivery** pipeline for your project from the **cms-delivery-pipelines** catalog:

1. Go to the Delivery Pipeline dashboard.
2. Click on **Configure** in the left-hand menu.
3. Scroll down to find **Snyk API Token**.
4. From the dropdown, select the Snyk API token secret ID you created earlier.
5. Specify a unique project name in **Snyk Project Name**. This is the name of the Snyk project to associate the container image scan with. The Snyk project name should be unique within the Snyk Organization.
6. Type **medium** in **Vulnerability Severity Threshold**. This sets the minimum severity level of vulnerabilities that will cause the build to fail if detected (options: low, medium, high, critical).
7. Type **cyclonedx1.5+json** in **SBOM Format**.
8. Click on **Save** at the bottom of the dashboard.

Now, the Delivery pipeline is configured to run Snyk scans.


# Snyk Image Vulnerability Scan

# Snyk SBOM Generation

# Snyk Dashboard

# References