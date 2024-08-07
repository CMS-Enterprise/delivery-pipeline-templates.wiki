# Introduction

# Vulerability Mangement

# Integration with Jenkins

# Snyk Image Vulnerability Scan

# Snyk SBOM Generation
## Generating an SBOM with Snyk CLI:

**1. Install the Snyk CLI:**
* Follow the instructions for installing the Snyk CLI based on your operating system at this link: [Install or Update the Snyk CLI](https://docs.snyk.io/snyk-cli/install-or-update-the-snyk-cli).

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
