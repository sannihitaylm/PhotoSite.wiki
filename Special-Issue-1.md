******ISSUE 1:******

_what happens when an instance stops running?_

When an instance stops running or terminates on accident, there will be a loss of data and there may be a need to step up the whole process again. To prevent this from happening, there are few things to do so it does not happen. Under AMI in the sidebar, an image can be created. We then use the AWS Command Line Interface(AWS CLI) to run a Virtual Machine Import/Export job. A replica of the server is made as an Amazon Machine Image(AMI) and uploaded to the Amazon S3 bucket where this AMI can be launched as an EC2 instance. 
The AWS environment has to be prepared appropriately with required permissions and also make sure the local host is prepared so it will be accessible once it's imported to AWS. On a Local client, the AWS CLI installed and configure that along with AWS credentials made for the Virtual Machine import user.
In the same region, the new S3 bucket is to be created of the EC2 instance and also make an IAM role with trust-policy.json. Then the dick image file bucket is to be substituted with the S3 bucket name and the image will have to be uploaded to this bucket.
In the end, this image is imported as an AMI where we should launch the instance from an AMI by choosing instance type and configuring it accordingly.

![Screen Shot 2021-02-27 at 10 10 34 AM](https://user-images.githubusercontent.com/65356966/109396167-25aef900-78e5-11eb-8c57-03122709d6ac.png)

![Screen Shot 2021-02-27 at 10 11 45 AM](https://user-images.githubusercontent.com/65356966/109396171-28a9e980-78e5-11eb-9a4c-ae42b317e376.png)

![Screen Shot 2021-02-27 at 10 12 06 AM](https://user-images.githubusercontent.com/65356966/109396173-2b0c4380-78e5-11eb-9abd-bc32b507f2b9.png)

![Screen Shot 2021-02-27 at 10 15 06 AM](https://user-images.githubusercontent.com/65356966/109396175-2c3d7080-78e5-11eb-96e2-f6184a94da28.png)

![Screen Shot 2021-02-27 at 10 15 40 AM](https://user-images.githubusercontent.com/65356966/109396178-2e073400-78e5-11eb-9837-9dc75cac5a13.png)

![Screen Shot 2021-02-27 at 10 15 47 AM](https://user-images.githubusercontent.com/65356966/109396180-2f386100-78e5-11eb-8d8a-3b0c21400488.png)


