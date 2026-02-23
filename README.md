# Scalable-Image-Processing-Pipeline
 ⁠User uploads image to S3 bucket
•⁠  ⁠S3 event triggers Lambda function automatically
•⁠  ⁠Lambda resizes image into 3 sizes — thumbnail, medium, large
•⁠  ⁠Processed images saved back to different S3 folder
•⁠  ⁠SQS queue managing processing jobs preventing Lambda overload
•⁠  ⁠DynamoDB storing image metadata and processing status
•⁠  ⁠CloudWatch dashboard showing processing metrics
•⁠  ⁠SNS notification when processing completes
