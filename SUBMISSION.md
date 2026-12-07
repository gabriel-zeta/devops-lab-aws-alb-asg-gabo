# Submission

Fork URL: https://github.com/gabriel-zeta/devops-lab-aws-alb-asg-gabo

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?

**Your answer:**

I hit the load balancer 5 times a second from 16:07:04 to 16:13:35 (local time) and terminated `i-06e1d4a044c8268aa` at 16:09:04. Over the whole loop there were **935 requests: 923 × `200`, 8 × `502`, 4 × `000`**. All 12 failures happened between 16:09:07 and 16:09:28.

The moment of the kill:

```bash
$ while true; do for i in 1 2 3 4 5; do curl -s -o /dev/null -m 3 -w '%{http_code} ' http://$DNS/healthz; done; date +%T; sleep 1; done
...
200 200 200 200 200 16:09:00
200 200 200 200 200 16:09:03
200 200 200 200 200 16:09:05
200 200 502 502 200 16:09:07
200 200 502 502 200 16:09:09
502 502 200 200 200 16:09:11
200 502 502 200 200 16:09:13
000 000 200 200 000 16:09:23
000 200 200 200 200 16:09:28
200 200 200 200 200 16:09:30
200 200 200 200 200 16:09:32
...
```

During the replacement (launched at 16:11:11, healthy by 16:12:38) every request answered `200`:

```
200 200 200 200 200 16:11:08
200 200 200 200 200 16:11:10
200 200 200 200 200 16:11:12
200 200 200 200 200 16:11:14
...
200 200 200 200 200 16:12:36
200 200 200 200 200 16:12:38
200 200 200 200 200 16:12:40
```

<details>
<summary>Full output of the curl loop (187 lines, 16:07:04 to 16:13:35)</summary>

```
200 200 200 200 200 16:07:04
200 200 200 200 200 16:07:06
200 200 200 200 200 16:07:08
200 200 200 200 200 16:07:10
200 200 200 200 200 16:07:12
200 200 200 200 200 16:07:14
200 200 200 200 200 16:07:16
200 200 200 200 200 16:07:18
200 200 200 200 200 16:07:20
200 200 200 200 200 16:07:22
200 200 200 200 200 16:07:24
200 200 200 200 200 16:07:26
200 200 200 200 200 16:07:28
200 200 200 200 200 16:07:30
200 200 200 200 200 16:07:32
200 200 200 200 200 16:07:34
200 200 200 200 200 16:07:36
200 200 200 200 200 16:07:38
200 200 200 200 200 16:07:40
200 200 200 200 200 16:07:43
200 200 200 200 200 16:07:45
200 200 200 200 200 16:07:47
200 200 200 200 200 16:07:49
200 200 200 200 200 16:07:51
200 200 200 200 200 16:07:53
200 200 200 200 200 16:07:55
200 200 200 200 200 16:07:57
200 200 200 200 200 16:07:59
200 200 200 200 200 16:08:01
200 200 200 200 200 16:08:03
200 200 200 200 200 16:08:05
200 200 200 200 200 16:08:07
200 200 200 200 200 16:08:09
200 200 200 200 200 16:08:11
200 200 200 200 200 16:08:13
200 200 200 200 200 16:08:15
200 200 200 200 200 16:08:17
200 200 200 200 200 16:08:19
200 200 200 200 200 16:08:21
200 200 200 200 200 16:08:23
200 200 200 200 200 16:08:26
200 200 200 200 200 16:08:28
200 200 200 200 200 16:08:30
200 200 200 200 200 16:08:32
200 200 200 200 200 16:08:34
200 200 200 200 200 16:08:36
200 200 200 200 200 16:08:38
200 200 200 200 200 16:08:40
200 200 200 200 200 16:08:42
200 200 200 200 200 16:08:44
200 200 200 200 200 16:08:46
200 200 200 200 200 16:08:48
200 200 200 200 200 16:08:50
200 200 200 200 200 16:08:52
200 200 200 200 200 16:08:54
200 200 200 200 200 16:08:56
200 200 200 200 200 16:08:58
200 200 200 200 200 16:09:00
200 200 200 200 200 16:09:03
200 200 200 200 200 16:09:05
200 200 502 502 200 16:09:07
200 200 502 502 200 16:09:09
502 502 200 200 200 16:09:11
200 502 502 200 200 16:09:13
000 000 200 200 000 16:09:23
000 200 200 200 200 16:09:28
200 200 200 200 200 16:09:30
200 200 200 200 200 16:09:32
200 200 200 200 200 16:09:34
200 200 200 200 200 16:09:36
200 200 200 200 200 16:09:38
200 200 200 200 200 16:09:40
200 200 200 200 200 16:09:42
200 200 200 200 200 16:09:44
200 200 200 200 200 16:09:46
200 200 200 200 200 16:09:48
200 200 200 200 200 16:09:51
200 200 200 200 200 16:09:53
200 200 200 200 200 16:09:55
200 200 200 200 200 16:09:57
200 200 200 200 200 16:09:59
200 200 200 200 200 16:10:01
200 200 200 200 200 16:10:03
200 200 200 200 200 16:10:05
200 200 200 200 200 16:10:07
200 200 200 200 200 16:10:09
200 200 200 200 200 16:10:11
200 200 200 200 200 16:10:13
200 200 200 200 200 16:10:15
200 200 200 200 200 16:10:17
200 200 200 200 200 16:10:19
200 200 200 200 200 16:10:21
200 200 200 200 200 16:10:23
200 200 200 200 200 16:10:25
200 200 200 200 200 16:10:27
200 200 200 200 200 16:10:29
200 200 200 200 200 16:10:31
200 200 200 200 200 16:10:33
200 200 200 200 200 16:10:36
200 200 200 200 200 16:10:38
200 200 200 200 200 16:10:40
200 200 200 200 200 16:10:42
200 200 200 200 200 16:10:44
200 200 200 200 200 16:10:46
200 200 200 200 200 16:10:48
200 200 200 200 200 16:10:50
200 200 200 200 200 16:10:52
200 200 200 200 200 16:10:54
200 200 200 200 200 16:10:56
200 200 200 200 200 16:10:58
200 200 200 200 200 16:11:00
200 200 200 200 200 16:11:02
200 200 200 200 200 16:11:04
200 200 200 200 200 16:11:06
200 200 200 200 200 16:11:08
200 200 200 200 200 16:11:10
200 200 200 200 200 16:11:12
200 200 200 200 200 16:11:14
200 200 200 200 200 16:11:16
200 200 200 200 200 16:11:19
200 200 200 200 200 16:11:21
200 200 200 200 200 16:11:23
200 200 200 200 200 16:11:25
200 200 200 200 200 16:11:27
200 200 200 200 200 16:11:29
200 200 200 200 200 16:11:31
200 200 200 200 200 16:11:33
200 200 200 200 200 16:11:35
200 200 200 200 200 16:11:37
200 200 200 200 200 16:11:39
200 200 200 200 200 16:11:41
200 200 200 200 200 16:11:43
200 200 200 200 200 16:11:45
200 200 200 200 200 16:11:47
200 200 200 200 200 16:11:49
200 200 200 200 200 16:11:51
200 200 200 200 200 16:11:53
200 200 200 200 200 16:11:55
200 200 200 200 200 16:11:57
200 200 200 200 200 16:11:59
200 200 200 200 200 16:12:01
200 200 200 200 200 16:12:04
200 200 200 200 200 16:12:06
200 200 200 200 200 16:12:08
200 200 200 200 200 16:12:10
200 200 200 200 200 16:12:12
200 200 200 200 200 16:12:14
200 200 200 200 200 16:12:16
200 200 200 200 200 16:12:18
200 200 200 200 200 16:12:20
200 200 200 200 200 16:12:22
200 200 200 200 200 16:12:24
200 200 200 200 200 16:12:26
200 200 200 200 200 16:12:28
200 200 200 200 200 16:12:30
200 200 200 200 200 16:12:32
200 200 200 200 200 16:12:34
200 200 200 200 200 16:12:36
200 200 200 200 200 16:12:38
200 200 200 200 200 16:12:40
200 200 200 200 200 16:12:42
200 200 200 200 200 16:12:44
200 200 200 200 200 16:12:46
200 200 200 200 200 16:12:48
200 200 200 200 200 16:12:51
200 200 200 200 200 16:12:53
200 200 200 200 200 16:12:55
200 200 200 200 200 16:12:57
200 200 200 200 200 16:12:59
200 200 200 200 200 16:13:01
200 200 200 200 200 16:13:03
200 200 200 200 200 16:13:05
200 200 200 200 200 16:13:07
200 200 200 200 200 16:13:09
200 200 200 200 200 16:13:11
200 200 200 200 200 16:13:13
200 200 200 200 200 16:13:15
200 200 200 200 200 16:13:17
200 200 200 200 200 16:13:19
200 200 200 200 200 16:13:21
200 200 200 200 200 16:13:23
200 200 200 200 200 16:13:25
200 200 200 200 200 16:13:27
200 200 200 200 200 16:13:29
200 200 200 200 200 16:13:31
200 200 200 200 200 16:13:33
200 200 200 200 200 16:13:35
```

</details>

The kill, from a second terminal:

```bash
$ date +%T; aws ec2 terminate-instances --instance-ids i-06e1d4a044c8268aa \
  --query 'TerminatingInstances[0].[InstanceId,CurrentState.Name]' --output text
16:09:04
i-06e1d4a044c8268aa     shutting-down
```

Auto Scaling activity history (times in UTC, 15:11Z = 16:11 local):

```
$ aws autoscaling describe-scaling-activities --auto-scaling-group-name clippy-web-gabriel --max-items 5 --query 'Activities[].[Description,Cause]' --output text
Launching a new EC2 instance: i-0ea9989d0d76b6dc6       At 2026-12-07T15:11:11Z an instance was launched in response to an unhealthy instance needing to be replaced.
Terminating EC2 instance: i-06e1d4a044c8268aa - Waiting For ELB Connection Draining.    At 2026-12-07T15:11:11Z an instance was taken out of service in response to an EC2 health check indicating it has been terminated or stopped.
Launching a new EC2 instance: i-08ccec0419889756f       At 2026-12-07T15:03:01Z a user request created an AutoScalingGroup changing the desired capacity from 0 to 2.  At 2026-12-07T15:03:05Z an instance was started in response to a difference between desired and actual capacity, increasing the capacity from 0 to 2.
Launching a new EC2 instance: i-06e1d4a044c8268aa       At 2026-12-07T15:03:01Z a user request created an AutoScalingGroup changing the desired capacity from 0 to 2.  At 2026-12-07T15:03:05Z an instance was started in response to a difference between desired and actual capacity, increasing the capacity from 0 to 2.

$ aws elbv2 describe-target-health --target-group-arn $TG --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output text
i-0ea9989d0d76b6dc6     healthy
i-08ccec0419889756f     healthy
```

My timeline:

| Event | Time |
|-------|------|
| I terminated the server | 16:09:04 |
| First error (502) | 16:09:07 |
| Last error (000) | 16:09:28 |
| Auto Scaling launched the replacement | 16:11:11 |
| Replacement healthy | by 16:12:38 |

Yes, some requests failed: 12 out of 935, all within about 24 seconds after the kill, and never all five in the same second, because the surviving server kept answering. The first errors were `502 Bad Gateway`: the dying server was closing connections and the load balancer reported that its target failed. Then came `000`: the instance was gone, nothing answered, and curl gave up after its 3-second timeout (that is why one loop line took 10 seconds, 16:09:13 to 16:09:23).

How many fail is decided mainly by the health check: the balancer keeps sending traffic to a dead target until it fails `unhealthy threshold × interval` = 2 × 10 s = about 20 s, plus the request rate (here 5 per second) and the client timeout. To shrink the window I could use a shorter interval (for example 5 s); the price is more health check traffic and more false alarms when a server is only briefly slow. The Auto Scaling reaction (about 2 minutes) and the boot of the new server (about 1.5 minutes) caused no errors at all, because the second server in the other availability zone carried all the traffic meanwhile. With a single server this would have been a full outage, like the 4 minutes on Black Friday.

### Q2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?

```
$ aws ec2 describe-security-group-rules --filters Name=group-id,Values=$ALB_SG,$WEB_SG \
  --query 'SecurityGroupRules[?IsEgress==`false`].[GroupId,FromPort,CidrIpv4,ReferencedGroupInfo.GroupId]' --output table
---------------------------------------------------------------------
|                    DescribeSecurityGroupRules                     |
+-----------------------+-----+------------+------------------------+
|  sg-004572d60a2278174 |  80 |  None      |  sg-0c378751c6b2ef4d4  |
|  sg-0c378751c6b2ef4d4 |  80 |  0.0.0.0/0 |  None                  |
+-----------------------+-----+------------+------------------------+
```

- `sg-0c378751c6b2ef4d4` = `clippy-alb-gabriel`: port 80 from anywhere (the front door).
- `sg-004572d60a2278174` = `clippy-web-gabriel`: port 80 only from the load balancer's security group.

The load balancer must be the only front door. Its IP addresses change and there are several of them, so instead of a CIDR the server rule references the load balancer's security group: anything wearing that "badge" may connect, nothing else. The servers have public IPs (default VPC), but calling one directly fails:

```
$ curl -s -m 5 -o /dev/null -w '%{http_code}\n' http://54.162.14.236/healthz
000
```

So nobody can bypass the balancer (its health checks, its spreading of the load, and later TLS or a WAF) by discovering a server's IP.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

```
gabo@gz:~/DevOpsIH/Projects/devops-lab-aws-alb-asg-gabo$ ./verify.sh
Your handle: gabriel (the checks look only at ...-gabriel)
PASS  no AWS keys in the repository
== The load balancer ==
PASS  an Application Load Balancer named clippy-alb-<handle> exists, internet-facing and active
PASS  it spans at least 2 availability zones
PASS  target group clippy-web-<handle>: HTTP port 80, health check on /healthz
PASS  health check is fast: interval 30s or less, unhealthy threshold 3 or less
PASS  a listener on port 80 forwards to the target group
== The Auto Scaling group ==
PASS  an Auto Scaling group clippy-web-<handle> exists
PASS  minimum 2, maximum 4 (and desired between them)
PASS  health check type is ELB (a server that fails /healthz is replaced, not just one that is powered off)
PASS  it is attached to the target group
PASS  its servers are spread over at least 2 availability zones
PASS  a target tracking policy on average CPU (target between 30 and 70)
PASS  servers are tagged lab=aws-alb-asg and student=<handle>, and require IMDSv2
== The security groups ==
PASS  the load balancer accepts port 80 from anywhere and nothing else
PASS  the servers accept port 80 ONLY from the load balancer's security group (not from the internet, not by CIDR)
== Use it ==
PASS  at least 2 targets are healthy
PASS  20 requests to the load balancer all answer 200
PASS  the answers come from at least 2 different servers (the version field shows the instance id)
PASS  the activity history shows a server terminated and a replacement launched (you killed one on purpose)

ALL CHECKS PASSED (19/19)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

```
gabo@gz:~/DevOpsIH/Projects/devops-lab-aws-alb-asg-gabo$ ./teardown.sh
./verify-teardown.sh
Your handle: gabriel (only resources named ...-gabriel are touched)
Deleting the Auto Scaling group and terminating its servers...
deleting load balancer
deleted target group
deleted launch template
deleted security group clippy-web-gabriel
deleted security group clippy-alb-gabriel
Now run ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle gabriel
PASS  no Auto Scaling group clippy-web-gabriel
PASS  no load balancer clippy-alb-gabriel (it bills every hour)
PASS  no target group clippy-web-gabriel
PASS  no launch template clippy-web-gabriel
PASS  no running server tagged lab=aws-alb-asg for you
PASS  no security groups clippy-alb-gabriel or clippy-web-gabriel

TEARDOWN VERIFIED (6/6) in account 686699774218
gabo@gz:~/DevOpsIH/Projects/devops-lab-aws-alb-asg-gabo$

```
