# Manage user administration in MinIO and MongoDB

## 1. MongoDB
```bash
docker exec -it mongo mongosh -u ${MONGO_ROOT_USER} -p ${MONGO_ROOT_PASSWORD} --authenticationDatabase admin
# inside mongosh:
use ${MONGO_DB}
db.createUser({
  user: "user1",
  pwd:  "password123",
  roles: [ { role: "read", db: "database" } ] # or role: "readWrite" and database is the database on which you want to give access
})
```

## 2. MinIO
- To set up users, the easiest option is to connect to the admin console at ``[your-server-address]:9001`` (or the console port you specified). Connect with the Minio admin user/password.
- On the left menu, under Administrator select Policies. Then in the top right corner click "Create Policy +"
-  Then in "Raw Policy" enter the following code for Read/Write access to bucket-1 and bucket-2
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowBucketSync",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:HeadBucket",
                "s3:ListAllMyBuckets",
                "s3:ListBucket",
                "s3:PutObject",
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::bucket-1",
                "arn:aws:s3:::bucket-1/*",
                "arn:aws:s3:::bucket-2",
                "arn:aws:s3:::bucket-2/*"
            ]
        }
    ]
}
```
With this policy, users are able to read and write to an existing bucket, but they can't create it. To create a Bucket while connected as admin: Administrator > Bucket > Create Bucket. /!\ Bucket name can only contain [a-z] [0-9] and "-" characters.

For Read only:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowReadOnly",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:HeadBucket",
                "s3:ListAllMyBuckets",
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::bucket-1",
                "arn:aws:s3:::bucket-1/*",
                "arn:aws:s3:::bucket-2",
                "arn:aws:s3:::bucket-2/*"
            ]
        }
    ]
}
```

- On the left menu in Administrator select Identity > Users > Create User +
- Put a username and a password, these are the credentials to access the console.
- Select the policies you want to assign to the user.
- To be able to send objects to a bucket, the user should use an Access Key (which inherits the users rights) to connect. To do that there is two options:
    - The user connects with his credentials to the console and create his own Access/Secret Key couple and then add it to his environment variables.
    - The admin creates the couple for the user and then transmits it.