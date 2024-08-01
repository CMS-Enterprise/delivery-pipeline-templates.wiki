# Introduction
This document outlines the steps needed to create an API token or authentication secret in Artifactory and then integrate that secret into Jenkins to establish credentials. It also provides detailed instructions on managing both the Artifactory authentication secrets and Jenkins credentials to help users effectively set up and maintain these resources.

# Container Registry
## Logging into Artifactory:
1. Log in to Artifactory using your EAU account. Note that while some packages may be visible without logging in, full access to all features requires authentication. You can log in here: ([https://artifactory.cloud.cms.gov/](https://artifactory.cloud.cms.gov/)).
2. After logging in, use the dropdown menu at the top of the page to select the project you want to manage. This will provide you with an additional user interface for managing the project.

      
![Picture1](https://github.com/user-attachments/assets/55abb30b-a529-47fb-8b13-33e7c0e0d3c1)

3. Locate the **Applications** tab. Click on the gear icon to access the **Project Settings**.

![Picture2](https://github.com/user-attachments/assets/d01f884e-3ca8-49f2-8b0a-5449d80089b2)

## Creating a Local Repository:
1. Navigate to **Project Settings**.

2. Go to **Repositories** and click on **Add Repositories** in the top-right corner.

3. Select **Local Repositories**.

![Picture3](https://github.com/user-attachments/assets/acfdf6ff-ef2d-4143-b5be-6923c6d6cf69)

4. In the **Package Type** options, choose **Docker** as the container registry type.

![Picture4](https://github.com/user-attachments/assets/84734e58-2761-4c46-be3e-3abdff8da424)


5. In the dialog box that appears, enter a unique name for the **Repository Key**, ensuring it includes a prefix related to your project name.

6. Leave all other settings at their default values.

7. Click **Create Local Repository**.


![Picture5](https://github.com/user-attachments/assets/499f37ef-f16b-4478-b844-13a2df73e7aa)

## Generating API for Registry Access:
**1. Verify Registry and Service Account Creation:**

       *  Ensure that the registry exists, and the service account has been created. The account names should follow the format:

             `<org>-<projectname>-jfrog-rw` (read-write)

             `<org>-<projectname>-jfrog-ro` (read-only)

       *  In the project settings view select User Management, the members

       *  On the right side with project members list, do a search with Jfrog to list service accounts with Jfrog.


![Picture6](https://github.com/user-attachments/assets/ca2fc36b-1cc1-43d4-a48f-5e8454a14a41)

**2. Retrieve Service Account Credentials:**

      * Log in to Artifactory using the service account credentials stored in AWS Secrets Manager.

      * Use the **Cloudtamer** to login into AWS account and access the project in question with the application admin profile for web access to 
        access secrets manager

       * In AWS Secrets Manager, search for **"Jfrog"** to locate the credentials. Retrieve the read-write credentials, as these are used for both pulling containers from and writing to the registry by the delivery section of the pipeline.

**3. Log in to Artifactory:**

       Use the credentials retrieved from Secrets Manager (username and password) to log in to Artifactory.
 
**4. Access Project and Generate Token:**

       * Once logged in, switch to the relevant project.

       * Navigate to **Artifactory** and select **Artifacts**.

       * Select the project container folder e.g. **“ado-container”**

       * In the top-right corner, click on **"Set Me Up"** to open the Docker client setup dialog.


 
        ![Picture7](https://github.com/user-attachments/assets/6a2e1c3f-4e7f-4192-9928-5da1150d85a5)



**5. Generate and Save Token:**

       * On the **Set Up a Docker Client** dialog screen select the project container e.g. **“ado-containers”** from the drop-down menu

       * Enter the password obtained from Secrets Manager to generate a token in the box next to the **Generate Token and Create instructions tab**.

       * Click **Generate Token** and **Create instructions**.

![Picture8](https://github.com/user-attachments/assets/5b0c49ef-7cb8-446b-8b5d-a93b992f57e7)


       *  This action will produce a Base64-encoded token and the `auths.json` sections.


![Picture9](https://github.com/user-attachments/assets/e959cd5c-6239-4eec-80ad-7824ba4babdf)


**6. Prepare `auths.json` for Jenkins:**

      * Save the content of the **`auths.json`** section to a file.

      * Edit the file to update the URL by removing the https and subdomain portion of the URL so that it reads as: [artifactory.cloud.cms.gov](artifactory.cloud.cms.gov), then save the file.

      * This edited **`auths.json`** will be used for authentication in Jenkins.

## Token Rotation:

To ensure security, it is important to rotate tokens if they are leaked or compromised. Follow these steps to generate a new token and revoke the compromised one:

**1. Log in as the Service Account:**

       * Access Artifactory using the service account credentials.

**2. Revoke the Compromised Token:**

      * Click on the **Welcome** dropdown menu and select **Edit Profile**.

![Picture10](https://github.com/user-attachments/assets/998ff835-efa5-4d32-b3b7-b57e72055500)


      * Enter the account password to unlock the profile for editing.

      * You will see a list of identity tokens. Select the compromised token and click **Revoke**.


![Picture11](https://github.com/user-attachments/assets/c1891a0e-3991-4822-886c-84d4851bf72b)


**3. Generate a New Token:**

      * Follow the steps outlined in the previous section to generate a new token:

      * Navigate to **Artifactory** and select **Artifacts**.

      * Click on **"Set Me Up"** in the top-right corner to open the Docker client setup dialog.

      * Enter the account password to generate a new token.

      * Click **Generate Token and Create Instructions** to obtain the new Base64-encoded token and **`auths.json`**.

 
**4. Update Authentication:**

       * Save the updated **`auths.json`** and ensure it reflects the new token. This file will need to be reloaded into Jenkins or any other system that uses it for authentication.

By following these steps, you can effectively manage token security and maintain access control.


# Jenkins Integration

 **To integrate your `auths.json` file with Jenkins, follow these steps:**

##  Creating New Credential

**1. Log In to Jenkins:**

      * Access your Jenkins instance with your EUA credentials.

**2. Select Your Project:**

      * Navigate to the project for which the `auths.json` file was created.

**3. Add New Credentials:**

      * From the Jenkins main menu on the left side, select **Manage Jenkins**.

![Picture12](https://github.com/user-attachments/assets/5e94f1aa-2834-466d-b629-952d6a66afa6)


      * In the **Security** section, click on **Credentials**.

      * In the **Stores scoped to Jenkins** section, select **Global**.

![Picture13](https://github.com/user-attachments/assets/13013654-de15-459f-8bc1-f9933b5a8144)


      * On the **Global credentials (unrestricted)** screen, click **Add Credentials** in the top right corner.

![Picture14](https://github.com/user-attachments/assets/85faef12-469b-4991-b800-adfc34be5a7e)


      * From the **Kind** dropdown menu, choose **Secret file**.

![Picture15](https://github.com/user-attachments/assets/ed95f455-bb37-4111-a6d6-53f8504b1b98)


      * In the **ID** field, enter a descriptive name, e.g., **`artifactory-rw-token-docker-json`**.

      * In the **Description** field, input a relevant description, e.g., _**`Docker config JSON with a token credentials for ado-jfrog-rw service account`**_.

      * Under the **File** section, browse to select the `auths.json` file you prepared.

      * Click **OK** to create the new credentials.


![Picture16](https://github.com/user-attachments/assets/2f6bb80d-4e9b-4283-91f8-18fde163030b)


      * Click **create** to create the new credential


## Updating An Existing Credentials

**1. Locate Existing Credential:**

      * Go to Manage Jenkins and then Credentials.

       * Find the existing credential you want to update in the list.
 
**2. Update Credential:**

      * Click **Update** next to the credential.

      * Select the **Replace** option to upload the new `auths.json` file.

      * Click **Save** to apply the changes.

 
By following these steps, you ensure that Jenkins has the latest authentication information from your `auths.json` file, either by adding new credentials or updating existing ones.


