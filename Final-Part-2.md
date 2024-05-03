## Final Part 2

### Enable Detailed Cloudwatch Monitoring

- Navigate to EC2

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/baf1f528-31da-4008-b711-92ae626da9ba)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/1d088654-a91b-46b5-823c-6989e23ae633)

- Repeat those steps on the MySQL EC2 instance.

### Configuring Cloudwatch Alarms

- Open the Cloudwatch console

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/407e06f7-4bb3-455d-919b-582d907d4524)

- Turn on "Alarm recommendations"

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/8e485de1-ea58-4284-85f8-69805d9a18bd)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/52a61371-b80d-46ee-9e98-8f27c23fb637)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/22a259a7-1acf-4a50-a73c-6601838f72e4)

- Pick 3 of these 4 alarms:

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/72e26bad-b44b-42bc-8e12-afa22c63a406)

- Create the alarm with these steps:

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/c44aef64-4d6d-4f2e-b01d-08ecea038fb9)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/f7b566f4-37ae-42c5-ba4c-90bc8c6461f6)

- Skip through and click next until you see this button:

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/abf1de74-6d0c-4ed0-868e-e350b7b0c1bd)

### Auditing Cloudwatch events

- Open the Cloudtrail console:

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/b8343ff3-4953-492f-8f10-4c655652c697)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/88d59584-2160-4542-b581-af4f5ee972c9)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/e418410a-cbb0-4146-b75c-f61fb4da7da0)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/748c2d5c-5042-4fcf-b500-1256562e08c3)

![image](https://github.com/markheadley87/SYS-360-01/assets/71234063/5411b3e7-a6d9-4bcc-ab87-7b200a2e89f7)

- Wait 15 Minutes for CloudTrail to start generating logs

- Open the JSON file and analyze them. 

### Example Analysis:

```
{"Records":[{"eventVersion":"1.09","userIdentity":{"type":"AWSService","invokedBy":"cloudtrail.amazonaws.com"},"eventTime":"2024-05-03T00:50:24Z","eventSource":"s3.amazonaws.com","eventName":"GetBucketAcl","awsRegion":"us-east-1","sourceIPAddress":"cloudtrail.amazonaws.com","userAgent":"cloudtrail.amazonaws.com","requestParameters":{"bucketName":"aws-cloudtrail-logs-385275335583-98a91020","Host":"aws-cloudtrail-logs-385275335583-98a91020.s3.us-east-1.amazonaws.com","acl":""},"responseElements":null,"additionalEventData":{"SignatureVersion":"SigV4","CipherSuite":"TLS_AES_128_GCM_SHA256","bytesTransferredIn":0,"AuthenticationMethod":"AuthHeader","x-amz-id-2":"26KElena7anBBIByukIM8aCMFtI56tRzadsyz5QPzCgnja3+RihzLE8ljvz01zbRmDnWUrFg6z0=","bytesTransferredOut":590},"requestID":"8C2D5NQRDV1SPGQM","eventID":"a82405ca-2333-4dc6-893f-f456a0ebb053","readOnly":true,"resources":[{"accountId":"385275335583","type":"AWS::S3::Bucket","ARN":"arn:aws:s3:::aws-cloudtrail-logs-385275335583-98a91020"}],"eventType":"AwsApiCall","managementEvent":true,"recipientAccountId":"385275335583","sharedEventID":"213522bf-6dbc-4c7c-bef9-08870845e9a2","eventCategory":"Management"},{"eventVersion":"1.08","userIdentity":{"type":"AssumedRole","principalId":"AROAVTNBTCOPWEOD6AITQ:resource","arn":"arn:aws:sts::385275335583:assumed-role/vocareum/resource","accountId":"385275335583","accessKeyId":"ASIAVTNBTCOP2WUPJPWS","sessionContext":{"sessionIssuer":
```
- This log entry shows that CloudTrail itself made an API call to get the ACL of an S3 bucket in the us.east.1 region. 
- This is from these 3 points: 

```
{"type":"AWSService","invokedBy":"cloudtrail.amazonaws.com"}
```
```
"eventName":"GetBucketAcl"
```
```
"awsRegion":"us-east-1"
```


### Deliverables:

[WebApp](http://50.19.126.207/wordpress/)
