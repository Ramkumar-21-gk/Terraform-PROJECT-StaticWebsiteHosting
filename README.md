

# 🌐 Host Static Website on AWS S3 using Terraform

This project demonstrates how to **host a static website on AWS S3** using **Terraform (Infrastructure as Code)**.
It creates an S3 bucket with a **unique name**, configures it for **public access**, enables **static website hosting**, and uploads HTML & CSS files automatically.

---

## 📌 What This Project Does

* Creates an **AWS S3 bucket** with a random unique name
* Configures **public access** for website hosting
* Adds an **S3 bucket policy** to allow public read access
* Enables **S3 static website hosting**
* Uploads:

  * `index.html`
  * `style.css`
* Outputs the **public website URL**

---

## 📁 Project Structure

```text
host-static-website/
│── .gitignore                  # Git ignore rules
│── main.tf                     # Main Terraform configuration
│── variables.tf                # Input variables
│── index.html                  # Website homepage
│── style.css                   # Website styling
│── terraform.tfstate           # Terraform state file (ignored)
│── terraform.tfstate.backup    # Backup state file (ignored)
│── .terraform/                 # Terraform internal files (ignored)
│── .terraform.lock.hcl         # Provider lock file (ignored)
```

---

## 🛠️ Technologies Used

* **Terraform**
* **AWS S3**
* **HTML**
* **CSS**

---

## 🔑 Prerequisites

Before using this project, make sure you have:

* An **AWS account**
* **AWS CLI** installed and configured

  ```bash
  aws configure
  ```
* **Terraform** installed

  ```bash
  terraform -version
  ```

---

## ⚙️ Configuration Details

### AWS Region

* Default region: `ap-south-1`
* You can change it in `variables.tf`

### Providers Used

* `hashicorp/aws`
* `hashicorp/random`

---

## ▶️ How to Use This Project

### 1️⃣ Clone the Repository

```bash
git clone <your-repo-url>
cd host-static-website
```

---

### 2️⃣ Initialize Terraform

```bash
terraform init
```

This downloads the required providers.

---

### 3️⃣ Validate the Configuration

```bash
terraform validate
```

Checks for syntax errors.

---

### 4️⃣ Preview the Infrastructure

```bash
terraform plan
```

Shows what resources will be created.

---

### 5️⃣ Apply the Configuration

```bash
terraform apply
```

Type `yes` when prompted.

---

## 🌍 Access the Website

After successful deployment, Terraform will output a **public website URL**:

```text
http://<bucket-name>.s3-website-<region>.amazonaws.com
```

Open this URL in your browser to view the hosted static website.

---

## 🧹 Destroy the Resources (Cleanup)

To delete all created AWS resources:

```bash
terraform destroy
```

Type `yes` when prompted.

---

## 🔒 Security Notes

* This project allows **public read access** to the S3 bucket
* Suitable **only for static websites**
* Do **not** use this setup for sensitive or private data

---

## 📚 Learning Outcomes

By using this project, you will learn:

* How to use Terraform with AWS
* How S3 static website hosting works
* How to manage public access using bucket policies
* How to deploy frontend files using Infrastructure as Code

---

## 👨‍💻 Author

**Ramkumar Prajapati**

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

