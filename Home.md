Welcome to the Creating-a-saved-reply wiki!
{
  "Version": "1",
  "Statement": [
    {
      "Action": "slb:*",
      "Resource": "*",
      "Effect": "Allow"
    },
    {
      "Action": "ecs:DescribeInstances",
      "Resource": "*",
      "Effect": "Allow"
    },
    {
      "Action": "cms:QueryMetric",
      "Resource": "*",
      "Effect": "Allow"
    }
  ]
}