# Introduction

# Vulerability Mangement

# Integration with Jenkins

When enabling Snyk, an Organization must exist in Snyk and the Snyk API token must have access to that Organization. The Snyk API token should be stored in Jenkins as a secret text credential.

## Navigate to the Snyk Organization

Once logged in to Snyk, select the organization for which you want to create a service account. You can do this by clicking on your organization's name in the top-left corner of the dashboard.

## Create a Service Account

1. Log in to **Snyk**.
2. In the organization dashboard, go to the **Settings** menu, usually found in the sidebar.
<img width="426" alt="snyk settings" src="https://github.com/user-attachments/assets/2a784bdc-c5e8-4c6c-ba08-83c4a82d0ee0">

3. Click on the **Service Accounts** tab.
<img width="745" alt="Snyk SA menu" src="https://github.com/user-attachments/assets/bcaa6d6b-25ce-42fd-a958-3134a51d1207">

4. In the **Create a new service account** section, enter a name for the service account.
<img width="1337" alt="Create SA Snyk" src="https://github.com/user-attachments/assets/2a1c94cc-f896-493b-afa2-2976c6c0accd">

5. Choose **Org Project Manager** as the Role from the dropdown menu.
6. Click on **Create**.
7. A Snyk API token will be generated when the account is created.
<img width="1344" alt="Snyk API Token" src="https://github.com/user-attachments/assets/9104a8b6-333a-43b6-8579-63ab309ade7f">

8. Copy and securely store the API token, as it will only be displayed once. This token is crucial for integrating the service account with Jenkins.

## Store Snyk API Token in Jenkins

1. Log in to Jenkins and select the Managed Controller you want to integrate with Snyk.
2. From the Jenkins dashboard, click on **Manage Jenkins** on the left-hand menu.
3. Click on **Credentials** from the list of options in the **Security** section.
<img width="1660" alt="Manage jenkins credentials" src="https://github.com/user-attachments/assets/c9f4007f-1a1d-459d-ad99-ddf3b20576fb">

4. Scroll down to **Stores scoped to Jenkins** and select **System**.
<img width="518" alt="System" src="https://github.com/user-attachments/assets/6d87bea7-e371-4c1b-9942-f59bb8818d30">

5. Click on **Global credentials (unrestricted)** on the new dashboard.
<img width="1128" alt="Global" src="https://github.com/user-attachments/assets/d36ccc51-fe86-461f-be4b-214f0ca283e5">

6. Click on **Add Credentials** in the top-right corner of the dashboard.
<img width="1398" alt="Add Creds" src="https://github.com/user-attachments/assets/1a266ae1-dfd7-4dd8-b72a-47aa1a9225d8">

7. A dashboard called **New Credentials** will open.
<img width="1416" alt="New Creds" src="https://github.com/user-attachments/assets/65bb1ef7-47e8-497e-a507-fa2bb1304c8c">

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
<img width="432" alt="Delivery configure menu" src="https://github.com/user-attachments/assets/062d62c5-9339-4fdb-a460-5b53780be73e">

3. Scroll down to find **Snyk API Token**.
<img width="1133" alt="Delivery Snyk Config" src="https://github.com/user-attachments/assets/67a64cea-db60-404c-8dad-a497f166d318">

4. From the dropdown, select the Snyk API token secret ID you created earlier.
5. Specify a unique project name in **Snyk Project Name**. This is the name of the Snyk project to associate the container image scan with. The Snyk project name should be unique within the Snyk Organization.
6. Type **medium** in **Vulnerability Severity Threshold**. This sets the minimum severity level of vulnerabilities that will cause the build to fail if detected (options: low, medium, high, critical).
7. Type **cyclonedx1.5+json** in **SBOM Format**.
8. Click on **Save** at the bottom of the dashboard.

Now, the Delivery pipeline is configured to run Snyk scans.

# Snyk Image Vulnerability Scan

# Snyk SBOM Generation
## Generating an SBOM with Snyk CLI:

**1. Install the Snyk CLI:**
* Follow the instructions for installing the Snyk CLI based on your operating system please see link in the reference sections.

**2. Authenticate:**
* Log in to Snyk from the command line to link your account:

    `* snyk auth`

**3. Navigate to Your Project:**
* Change to the root directory of the project for which you want to generate an SBOM.

**4. Analyze and Monitor Your Project:**

* To analyze your project:

   ` * snyk test`

* To monitor your project:

    `* snyk monitor`

**5. Generate the SBOM:**
* To create a CycloneDX JSON document, run

    `* snyk sbom --format=cyclonedx1.5+json`

* To save the output to a file, use:

    `* snyk sbom --format=cyclonedx1.5+json > <filename.json>`

**Note:** The --format option specifies the type of document you wish to generate.

## Configure  Jenkins Cloudbees SDA to Generate SBOM:

See Steps in the **[Configure Jenkins Jobs to Run Snyk Scans](https://github.com/CMS-Enterprise/delivery-pipeline-templates/wiki/Snyk#configure-jenkins-jobs-to-run-snyk-scans)**
 
* Login to Jenkins CloudBees SDA with EUD ID

 
![Jes1](https://github.com/user-attachments/assets/e6a3486a-0ea4-4fa2-9b8c-e81599f0cd4e)


* Navigate to the delivery pipeline in question then open it

* Click on the configure option in the left pane as shown in  the dialog screen below


![Jes2](https://github.com/user-attachments/assets/e6256475-a4bc-4d5b-9d2f-af31fdc1a172)


* In the configure dialog screen fill in the following options as shown below then click save.

     * Snyk API Token: **Snyk API key for the <Catalog_name> org**

     * Snyk Project Name: **<Catalog_name>/<Project_name>**

     * Vulnerability Severity Threshold:  **High**

     * SBOM Format: **cyclonedx1.5+json**

![Jes3](https://github.com/user-attachments/assets/05da8a3d-a95a-4455-896d-c9741228f6c6)


# Snyk Dashboard

# References

[Install or Update the Snyk CLI](https://docs.snyk.io/snyk-cli/install-or-update-the-snyk-cli).
