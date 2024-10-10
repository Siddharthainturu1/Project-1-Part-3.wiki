### Part 3: S3 Bucket Setup Documentation

In Part 3, we focus on setting up an AWS S3 bucket to host static content and using it for deploying a website.

#### Steps for Setting Up an S3 Bucket and Deploying Static Content

1. **Login to AWS Management Console**:
   - Log in to your AWS account and go to the **S3 service**.

![image](https://github.com/user-attachments/assets/5f915bf7-e652-4bdd-bada-6508539ed264)


2. **Create a New S3 Bucket**:
   - In the S3 dashboard, click **Create bucket**.
   - Provide a unique **Bucket name** (S3 bucket names must be globally unique).
   - Choose the **Region** closest to your users.
   - Keep the default settings for **Block Public Access** for now (we’ll configure bucket policies later).
   - Click **Create bucket**.

![image](https://github.com/user-attachments/assets/871a18ba-594f-4798-86ae-447a1c8790c9)
![image](https://github.com/user-attachments/assets/d3b3ce77-8b81-4079-ac87-109f2b7a97d3)
![image](https://github.com/user-attachments/assets/6d75be90-977f-40b3-91ec-64b0a89701b4)
![image](https://github.com/user-attachments/assets/3af295f1-44e7-4e04-ad88-23948ec00dad)

3. **Upload Website Files to the S3 Bucket**:
   - Once the bucket is created, click on the bucket name to open it.
   - Click **Upload** and choose the static content files (e.g., HTML, CSS, JavaScript) from your local machine to upload.
   - After uploading the files, click **Close**.

![image](https://github.com/user-attachments/assets/ec16dae5-4dcd-4f9b-be0b-3309555a9e40)
![image](https://github.com/user-attachments/assets/96659f68-14f7-4299-b24d-5fc99ee4697e)

4. **Configure Bucket for Static Website Hosting**:
   - In the bucket's settings, click on the **Properties** tab.
   - Scroll down to **Static website hosting** and click **Edit**.
   - Select **Enable** and choose **Host a static website**.
   - Enter the name of your **index document** (e.g., `index.html`).
   - Optionally, specify an error document (e.g., `error.html`) in case there are 404 errors.
   - Click **Save changes**.

![image](https://github.com/user-attachments/assets/cf967f38-08b1-448d-9609-0fe4b5e433b9)
![image](https://github.com/user-attachments/assets/b4f2bce8-8968-41b7-9ef3-8ef1c86aa965)

5. **Update Bucket Policy to Make Files Public**:
   - By default, files in S3 are private. To make the website publicly accessible, you need to configure a bucket policy.
   - In the **Permissions** tab, scroll down to **Bucket Policy** and click **Edit**.
   - Add the following bucket policy, replacing `your-bucket-name` with your actual bucket name:
     ```json
     {
       "Version": "2012-10-17",
       "Statement": [
         {
           "Sid": "PublicReadGetObject",
           "Effect": "Allow",
           "Principal": "*",
           "Action": "s3:GetObject",
           "Resource": "arn:aws:s3:::your-bucket-name/*"
         }
       ]
     }
     ```
   - Click **Save changes**.

6. **Access Your Website via the S3 URL**:
   - Go back to the **Properties** tab, under **Static website hosting**, copy the **Bucket website endpoint**.
   - This is the URL where your static website is now hosted.
   - Open a browser and paste the URL to verify your website is live.

![image](https://github.com/user-attachments/assets/b60f0810-a451-40a4-b6c9-87e40effab32)
![image](https://github.com/user-attachments/assets/6d8b6706-d7ee-4364-ada9-f577d2c97d19)
![image](https://github.com/user-attachments/assets/ec275a27-e3fe-451c-8023-683b87103813)

### Managing Costs

- **Storage Costs**: You will be charged based on the amount of data stored in the S3 bucket and the number of HTTP requests to the bucket.
- **Data Transfer**: Data transferred from your S3 bucket to the internet will incur charges. Transfers within AWS or to AWS CloudFront (CDN) are often free or cheaper.
- **Free Tier**: AWS provides 5 GB of standard storage for free each month under the Free Tier.

