## Install awscli

```
sudo pip install awscli
```

https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html

```
aws configure
```

### Another profile

```
aws configure --profile produser
```

## ECS

### List clusters

```
aws ecs list-clusters
```

### List EC instances

```
regions='us-east-1 us-west-1 us-west-2 eu-west-1 sa-east-1 ap-southeast-1 ap-southeast-2 ap-northeast-1'
for region in $regions; do echo $region; aws ec2 describe-instances --region $region; done
```

## S3

### List buckets

```
aws s3 ls | awk '{print $3}'
```

### Download bucket

```bash
aws --profile your-profile s3 cp s3://<bucket path from web panel breadcrumbs> ~/tmp/s3-logs --recursive --exclude '*' --include '*backend*' --dryrun
```

### Show buckets size

```
while read bucket; do echo $bucket; aws s3 ls --summarize --human-readable --recursive s3://$bucket/; done < <(aws s3 ls | awk '{print $3}')
```