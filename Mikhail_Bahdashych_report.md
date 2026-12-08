Exercise 1

Question: why is it better to push every release under a new tag (v1, v2) than to overwrite one tag such as latest? Think about which code the next deployment would run, for example one that only changes an environment variable, and how you would go back to the previous version.

> The things is that with a new tag for every release, we always know exactly which code a deployme[text](.)nt runs. If we overwrite latest tag, even a deployment that only changes an environment variable or something like that can could pull new code we didn't mean to deploy. Screenshot of the repo is in [here](./1_ecr.png).

Exercise 2

The task definition json is in the [following file](./ecs_definition.json). Just for the additional context, this ecsTaskExecutionRole role also has mentioned in the lab `s3:GetObject` policy, see [here](./2_ecsTaskExecutionRole.png).

Question: which role does ECS use to pull the image, and which one does our code use to download the index? What would happen to a task whose task role cannot read the bucket?

> ECS uses the task execution role to pull the image from ECR and send the logs to CloudWatch. The code uses the task role to download the index from S3. If the task role can't read the bucket, the app gets an Access Denied error at startup and crashes.

Exercise 3

Question: which traffic of our app goes through the NAT Gateway? Someone learns the private IP address of one of your tasks: what are the two things that stop them from sending a request to it?

> All traffic that our tasks start themselves goes through the NAT Gateway, these are things like access to huggingface, pulling image from ECR and internet access in general. User requests don't use it, because they come via the application load balancer, which is connected to the tasks inside the VPC. Even if someone knows a task private IP, the task sits in a private subnet with no route in from the internet and security group only accepts port 8000 from the load balancer's security group. Therefore, this way we have protected our applicatoin from the external access.

Exercise 4

Question: what would happen to a task that needs 70 seconds to start if the health check grace period were 0?

> ECS would count the failed health checks right from the start. With an interval of 15 seconds and an unhealthy threshold of 3, the target group marks the task unhealthy after about 45 seconds, before the app has finished starting. ECS then stops it and starts a new task, which also needs 70 seconds, so the same thing happens again and no task ever becomes healthy. This way the pipeline is broken.

Exercise 5

See [this folder](./5_exercise_observations/) for the screenshots with observations.

How many tasks did the service run with 20 users, and how long did it take from the start of the 20 users to each new healthy task? Compare it with your prediction.

> Initaly, I predicted 20 users would need about 6 tasks, so the service would stop at the maximum of 4. It ran 3 tasks: the second became healthy about 7 minutes after the 20 users started, and the 3rd after about 9 minutes. It was slower than I expected because the service had scaled in to 1 task just before the test.

What were the p95 latencies from Locust, from the ALB and from the app with 20 users? Order them and explain the differences.

> What I noticed was that the sequnece of the latencies is always like this - Locust > ALB > app. For example, with 3 tasks, the p95 was 370 ms in Locust, about 320 ms in the ALB and 285 ms in the app. And the explanation is where these "instances" are located. The thing is that locust is the slowest because it also counts the trip over the internet from the EU to the US and back. The ALB is a bit slower than the app because it also counts the time a request waits before the app starts working on it. Also, it can be noticed from when we have only 1 task. All three were much higher (about 3.5 s, 3.1 s and 2.6 s) because the task was overloaded and requests had to wait.

Why does scale-in wait much longer than scale-out?

> The thing is that scale-out is urgent, because when there are too few tasks, users get slow answers right away. Scale-in only saves a bit of money, and removing tasks too early is risky becayse if traffic comes back, a new task needs several minutes to start, which was shown in my tests.
