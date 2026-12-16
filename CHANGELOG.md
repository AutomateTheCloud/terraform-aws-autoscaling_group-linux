# Changelog

All notable changes to this module are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the module uses [semantic versioning](https://semver.org/): a new major version means callers must change their code.

## [Unreleased]

## [1.1.0] - 2026-12-16

### Added

- `os = "ubuntu26"`: Ubuntu 26.04 LTS, on x86_64 or AWS Graviton, with the newest AMI from Canonical's public parameters. The boot commands and setup steps are the same as on Ubuntu 24.04.

### Fixed

- On Ubuntu, a boot failed when a server behind the package mirror's name did not yet have the files of an update the package lists already named: `apt-get upgrade` (`update_packages`) stopped with `404 Not Found`, and the boot commands sent a failure signal. In AWS, 2 of the 9 servers behind `security.ubuntu.com` were in that state for more than an hour after a security update, and 3 Ubuntu boots of 14 failed. The boot commands now try the updates, and the install of Python's `venv` module for the helper scripts, up to 5 times, 30 seconds apart, and refresh the package lists before each new try.

### Changed

- The CodeDeploy agent is installed with AWS's version 2 installer (`latestv2/install` in the agent's Amazon S3 bucket) instead of the version 1.8 installer, on every operating system. Version 1.8 needs Ruby 3.2 or older, and its installer stops on Ubuntu 26.04, which has Ruby 3.3. Version 2 needs no Ruby, so the module no longer installs Ruby (`ruby` on Amazon Linux 2023, `ruby-full` on Ubuntu): if your deployment scripts use Ruby, use an AMI that has it, or install it in the revision's own `BeforeInstall` script. `user_data_scripts` run after the agent starts, so a deployment to a new instance can begin before they have installed anything. AWS documents version 2.1 as the [minimum supported version](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent.html) of the agent. The version 2 installer takes about a minute longer on each new instance: it restarts the agent right after the package has started it, and the agent takes about 75 seconds to stop.
- Changing to this version changes the Ubuntu user data, which replaces Ubuntu instances in a rolling update; their replacements get version 2 of the agent. Amazon Linux 2023 instances are not replaced: only their setup steps change, which `cfn-hup` applies to running instances, and an instance that has the agent keeps the version it has.

## [1.0.2] - 2026-10-07

### Fixed

- A failure of the last setup step, which removes group write and other users' access from the files in `/var/log`, stopped the boot before `user_data_scripts`. An agent rotating its log while the step ran was enough: the file was gone when `chmod` reached it. The step is no longer essential: `cfn-init` logs its failure in `/var/log/cfn-init.log` and carries on, and it changes only the files that need it. Upgrading changes only the setup steps, which `cfn-hup` applies to running instances; no instance is replaced.

### Changed

- The `resource_signals` description says how to find a failed setup when signals are off.

## [1.0.1] - 2026-10-07

### Fixed

- On Ubuntu, a boot could fail when Ubuntu's automatic updates (`unattended-upgrades`, `apt-daily`) held apt's locks: `apt-get` failed at once, the CloudFormation helper scripts were not installed, and the instance never ran its setup or reported. The boot commands now pause those jobs' timers until they end, wait for a run in progress, and run every `apt-get`, including the setup steps' installs, with `DPkg::Lock::Timeout`. The CloudWatch agent's package is installed with `apt-get` instead of `dpkg`, so it waits for the lock too.
- On Ubuntu, a failed `apt-get upgrade` (`update_packages`) or a failed install of the helper scripts let the boot carry on, so an instance could run without its updates and report success. Both now stop the boot with a failure signal; the helper scripts are set up before the updates, so a failed update can send it.
- On an AMI that starts its own `cfn-hup` from an init script, `cfn-hup` never ran, so setup changes did not reach running instances. Without a configuration that script fails, but systemd still records `cfn-hup.service` as started, and the module's `systemctl start cfn-hup` then did nothing. The boot commands now stop it before the setup writes the module's `cfn-hup.service`.

### Changed

- On Ubuntu, an AMI's own CloudFormation helper scripts (such as in `/usr/local/bin`) are linked into `/opt/aws/cfn-bootstrap/bin` instead of being installed again.
- Changing to this version changes the Ubuntu user data and setup steps, which replaces Ubuntu instances in a rolling update. Amazon Linux 2023 instances are not changed.

## [1.0.0] - 2026-10-07

Initial release.

### Added

- Linux EC2 instances in an Auto Scaling group, from a launch template, both in an AWS CloudFormation stack: Amazon Linux 2023, Ubuntu 22.04 or Ubuntu 24.04, on x86_64 or AWS Graviton, with the newest AMI from AWS's public parameters or your own.
- Setup at boot that each instance reports to CloudFormation: package updates, a swap file, the Amazon CloudWatch agent with log groups the module creates, an Amazon EFS mount with TLS, the AWS CodeDeploy agent (installed when the AMI does not have it, and checked to be running), and your own scripts.
- Rolling replacement of the instances when the launch template changes, waiting for each new instance's setup and rolling back on failure; setup changes applied to running instances.
- Secure defaults: no public IP addresses, no inbound access, IMDSv2 only, encrypted volumes, and an IAM role limited to AWS Systems Manager (including Session Manager, session logging and the SSM Agent's AWS-owned S3 buckets in the Region) and the module's own log groups. The role's policies are attached before any instance launches.
- `session_manager`, for Session Manager features that need your own resources: an S3 bucket for session logs, and KMS keys for encrypted sessions.
- Parameter Store access by path, with decryption limited to those paths.
- Mixed On-Demand and Spot capacity across several instance types, with weights.
- An optional Application, Network or Classic Load Balancer, internal by default, with target groups, listeners, TLS 1.2 and 1.3 security policies, access logs and Elastic IP addresses, and security group rules limited to the target and health check ports.
- An optional CodeDeploy deployment group for the Auto Scaling group.
- `region`, to create everything in a Region other than the provider's.
- A `metadata` output with everything the module created.
- Offline tests, and examples for a basic deployment, a complete one, Network and Classic Load Balancers, Spot Instances, a pinned AMI with rolling updates, and Parameter Store.

[Unreleased]: https://github.com/AutomateTheCloud/terraform-aws-autoscaling_group-linux/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/AutomateTheCloud/terraform-aws-autoscaling_group-linux/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/AutomateTheCloud/terraform-aws-autoscaling_group-linux/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/AutomateTheCloud/terraform-aws-autoscaling_group-linux/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/AutomateTheCloud/terraform-aws-autoscaling_group-linux/releases/tag/v1.0.0
