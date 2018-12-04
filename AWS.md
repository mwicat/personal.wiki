Install awscli

```
sudo pip install awscli
```

List instances

```
regions='us-east-1 us-west-1 us-west-2 eu-west-1 sa-east-1 ap-southeast-1 ap-southeast-2 ap-northeast-1'
for region in $regions; do echo $region; aws ec2 describe-instances --region $region; done
```