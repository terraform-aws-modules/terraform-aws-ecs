# Changelog

All notable changes to this project will be documented in this file.

## [7.9.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.8.0...v7.9.0) (2026-12-11)

### Features

* Add support for PAUSE deployment lifecycle hooks ([#429](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/429)) ([cbfcd59](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/cbfcd596b3a4d761afd1f36a93bb253bdd67f1ae))

## [7.8.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.7.0...v7.8.0) (2026-12-05)

### Features

* Add capacity provider improvements ([#435](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/435)) ([7bf808c](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/7bf808cd82932e94992d265e9a96a490af5363cb))

## [7.7.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.6.3...v7.7.0) (2026-11-23)

### Features

* ECS Express Gateway Service CPU Architecture ([#434](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/434)) ([5276b9a](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/5276b9a7a361b978128a06d7c498f6110133a3cb))

## [7.6.3](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.6.2...v7.6.3) (2026-11-17)

### Bug Fixes

* Wait for the infrastructure IAM role to propagate before creating the service ([#433](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/433)) ([d785dc8](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/d785dc88bae59594e2a3484855e069ae1e89a8ed))

## [7.6.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.6.1...v7.6.2) (2026-11-16)

### Bug Fixes

* Pass `cluster_capacity_providers_wait_duration` through the root module ([#430](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/430)) ([1484232](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/1484232df6d22650bd8b5af4a5dc816643c33ab1))

## [7.6.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.6.0...v7.6.1) (2026-09-18)

### Bug Fixes

* Document known Terraform/OpenTofu limitations in README ([#427](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/427)) ([ec8f5df](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/ec8f5df3c276ae48a41a99822899f52e74e1c1f1))

## [7.6.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.5.1...v7.6.0) (2026-08-09)

### Features

* Add support for s3files volume type ([#407](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/407)) ([8035943](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/8035943edf581731dd3274703983a7d5b4d4445b)), closes [#1](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/1)

## [7.5.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.5.0...v7.5.1) (2026-08-08)

### Bug Fixes

* Update GitHub Actions and pre-commit hook versions ([#421](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/421)) ([648cadf](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/648cadf679b38863a57fbd628cc5bc5f3ce669cd))

## [7.5.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.4.0...v7.5.0) (2026-03-18)

### Features

* Add `volume_initialization_rate` for managed EBS volumes ([#403](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/403)) ([dcee8be](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/dcee8bef821100b57680c6e9dc53c7d630c028f1))

## [7.4.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.3.1...v7.4.0) (2026-03-05)

### Features

* Support service connect access log config ([#401](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/401)) ([98e6abb](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/98e6abb016aaa37a31cddf4f90818d0342c63200))

## [7.3.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.3.0...v7.3.1) (2026-02-19)

### Bug Fixes

* Remove `/service-role`/ from `AmazonECSInfrastructureRolePolicyForVpcLattice` ARN ([#400](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/400)) ([98c6af9](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/98c6af9b43f77c9d2a7d814e3a3c67bd6887e0ac))

## [7.3.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.2.0...v7.3.0) (2026-01-22)

### Features

* Update infrastructure IAM policy permissions with latest AWS `AmazonECSInfrastructureRolePolicyForManagedInstances` managed policy ([#393](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/393)) ([d778274](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/d778274b6aff584e316141110eaf27cdb66e1fbb)), closes [#392](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/392)

## [7.2.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.1.0...v7.2.0) (2026-01-13)

### Features

* Add support for ECS Express service ([#389](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/389)) ([85161f8](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/85161f802319846adaac52b96e73bac73b2d5c15))

## [7.1.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v7.0.0...v7.1.0) (2026-01-09)

### Features

* Add capacity option type to instance launch template ([#387](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/387)) ([c7d7c4d](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/c7d7c4d01b72c0435ff7d998db0cfb490e0b7508))

## [7.0.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.12.0...v7.0.0) (2026-01-09)

### ⚠ BREAKING CHANGES

* Add support for ECS managed instances (#364)

### Features

* Add support for ECS managed instances ([#364](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/364)) ([f609ca9](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/f609ca9dbcceb73f81537a4c0ab4bf40faf7e7c0))

## [6.12.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.11.0...v6.12.0) (2026-01-08)

### Features

* Add provider meta user-agent ([#385](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/385)) ([37762d2](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/37762d2276dbe3f66e4f6274ecb723c1efe6d956))

## [6.11.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.10.0...v6.11.0) (2025-12-23)

### Features

* Enable max session duration adjustment on tasks role ([#384](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/384)) ([37a9326](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/37a9326f196d7f3ad397cba04c3dcd61de24f53f))

## [6.10.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.9.0...v6.10.0) (2025-11-21)

### Features

* Add support of suspended_state block in aws_appautoscaling_target of ECS service ([#373](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/373)) ([ba34aa7](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/ba34aa700994c00dae2bf56c140331a5c6f80d7c))

## [6.9.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.8.0...v6.9.0) (2025-11-17)

### Features

* Add support for CANARY/LINEAR deployment configuration ([#370](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/370)) ([32a563e](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/32a563e552831413bee7a0c23b125022bfeb96d9))

## [6.8.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.7.0...v6.8.0) (2025-11-13)

### Features

* Add support for `credentialSpecs` on container definition to enable Windows gMSA ([#368](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/368)) ([654d7d2](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/654d7d2b85d5c5a044bfb8526910f09aef2f54bf))

## [6.7.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.6.2...v6.7.0) (2025-10-22)

### Features

* Add support for predictive autoscaling policies ([#361](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/361)) ([f731feb](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/f731feba8bbc45fa83637d6984dffb25f326f3e2))

## [6.6.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.6.1...v6.6.2) (2025-10-21)

### Bug Fixes

* Update CI workflow versions to latest ([#362](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/362)) ([fca1cc4](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/fca1cc4d5ff33488ba8edc203766261cfddc472a))

## [6.6.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.6.0...v6.6.1) (2025-10-02)


### Bug Fixes

* Correct logic for determining VPC lookup via subnets ([#358](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/358)) ([7e57f08](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/7e57f083c26cb91c36c3cd0b7dc0105fcaeb188b))

## [6.6.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.5.0...v6.6.0) (2025-10-01)


### Features

* Allow specifying VPC ID used by service security group in lieu of deriving from subnets provided ([#353](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/353)) ([ac8f420](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/ac8f42074a3f8a061066eeb707dd913eaf106b1b))

## [6.5.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.4.0...v6.5.0) (2025-10-01)


### Features

* Allow Toggling `initProcessEnabled` independent of `enable_execute_command` ([#355](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/355)) ([b7054cd](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/b7054cd206b3ab9a0301f9a011e61e4e1bebc8de))

## [6.4.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.3.0...v6.4.0) (2025-09-18)


### Features

* Add `lifecycle_hook.hook_details` ([#354](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/354)) ([73b7104](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/73b710487b298613718e5e92f6ca091e039b8771))

## [6.3.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.2.2...v6.3.0) (2025-08-29)


### Features

* Add sigint_rollback argument support to ECS service ([#347](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/347)) ([6dfb8ef](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/6dfb8efba7a890afbb1819a6330afa252f77506f))

## [6.2.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.2.1...v6.2.2) (2025-08-16)


### Bug Fixes

* Update `tls.issuer_cert_authority` dynamic block for `aws_ecs_service.ignore_task_definition` ([#341](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/341)) ([f1fdccb](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/f1fdccb3618563caacef20efb10d248e1cd2f7ce))

## [6.2.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.2.0...v6.2.1) (2025-08-07)


### Bug Fixes

* Correct loop extraction logic for `tls.issuer_cert_authority` ([#337](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/337)) ([e68b246](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/e68b246283b9d521945557291498a6ab8f429010))

## [6.2.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.1.4...v6.2.0) (2025-08-07)


### Features

* Remove empty containers (map/list) from container definition ([#336](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/336)) ([24746cc](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/24746cc90744b6053d81009889f04a6befcda7d5))

## [6.1.4](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.1.3...v6.1.4) (2025-08-07)


### Bug Fixes

* Correct variable optional argument defaults and container definition conditional logic ([#332](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/332)) ([054ad89](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/054ad891744dd9fc1ba3f8216e52c2387e841186))

## [6.1.3](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.1.2...v6.1.3) (2025-07-31)


### Bug Fixes

* Ensure `var.region` is passed through `aws_region` data source ([#329](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/329)) ([9a7f9b5](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/9a7f9b5a3cf757b075c98f71af95973a7b2baa35))

## [6.1.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.1.1...v6.1.2) (2025-07-29)


### Bug Fixes

* Set logConfiguration to null if empty to prevent ECS errors ([#323](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/323)) ([da36e2a](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/da36e2a2b357d4bd850df70fb26eac84897aed50))

## [6.1.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.1.0...v6.1.1) (2025-07-29)


### Bug Fixes

* Use an empty map as default value for `default_capacity_provider_strategy` ([#326](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/326)) ([ea0a160](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/ea0a1604f335dea0ae54f238104590f7377baadf))

## [6.1.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.0.6...v6.1.0) (2025-07-21)


### Features

* Add support for advanced deployment configurations (i.e. - blue/green deployment) ([#322](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/322)) ([010e581](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/010e581b5cd1d9b04418f6f98591128ea9078a17))

## [6.0.6](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.0.5...v6.0.6) (2025-07-18)


### Bug Fixes

* Allow optional `initProcessEnabled` when `enable_execute_command` is `true` ([#319](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/319)) ([99f8edd](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/99f8eddeeb1b2de8754669549fd495f5bb108bb0))

## [6.0.5](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.0.4...v6.0.5) (2025-07-11)


### Bug Fixes

* Correct IAM statement `condition` variable type ([#315](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/315)) ([27e9114](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/27e91145c9e1a58ae4b454b8c45ba7dffcff5c94))

## [6.0.4](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.0.3...v6.0.4) (2025-07-11)


### Bug Fixes

* Remove non-functional `container_definition_defaults` ([#312](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/312)) ([dcc5ae5](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/dcc5ae58165a64976cc9bb2b49c51d0bceef2733))

## [6.0.3](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.0.2...v6.0.3) (2025-07-10)


### Bug Fixes

* Correct variable attribute for `step_adjustment` ([#310](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/310)) ([542616d](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/542616d1aff587a4391075b25b473bede3b259fe))

## [6.0.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.0.1...v6.0.2) (2025-07-09)


### Bug Fixes

* Remove `coalesce()` to ensure value precedence is honored ([#307](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/307)) ([da354d9](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/da354d9a37ca39182f660ac18851ef2bf5396a23))

## [6.0.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v6.0.0...v6.0.1) (2025-07-07)


### Bug Fixes

* Pass missing `versionConsistency` argument, correct `conditions` to `condition` ([#303](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/303)) ([e90f761](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/e90f7617505fce7099b1fec9289841df9369f21f))

## [6.0.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.12.1...v6.0.0) (2025-07-07)


### ⚠ BREAKING CHANGES

* Upgrade AWS provider and min required Terraform version to `6.0` and `1.5.7` respectively (#217)

### Features

* Upgrade AWS provider and min required Terraform version to `6.0` and `1.5.7` respectively ([#217](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/217)) ([29b257a](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/29b257a92ea0da04ffe6fd21790ae6d3aa691cde)), closes [#158](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/158)

## [5.12.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.12.0...v5.12.1) (2025-04-18)


### Bug Fixes

* Ensure both ECS service definitions use the same settings/configurations ([#277](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/277)) ([6f4feab](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/6f4feaba42afcc3f233b41110d0b9ed204438843))

## [5.12.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.11.4...v5.12.0) (2024-11-29)


### Features

* Allow task exec IAM policy to have an IAM path ([#243](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/243)) ([c9dc889](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/c9dc889a4b081105fb7567ca12a2d32ac36caa29))


### Bug Fixes

* Update CI workflow versions to latest ([#236](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/236)) ([fd0f0ec](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/fd0f0ecd7fd3a85d8d738320d37a22644b5f129a))

## [5.11.4](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.11.3...v5.11.4) (2024-08-07)


### Bug Fixes

* Local `cluster_name` error when `var.cluster_arn` is empty ([#218](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/218)) ([42f11fe](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/42f11fe46b1f2a00125af0ee98813bff25d0bc46))

## [5.11.3](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.11.2...v5.11.3) (2024-07-05)


### Bug Fixes

* Add missing `pid_mode` to root module ([#204](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/204)) ([c9cab6f](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/c9cab6f005379e25ee91d17c7b8d4cb9d8ca9af8))

## [5.11.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.11.1...v5.11.2) (2024-05-31)


### Bug Fixes

* Make service, task, and task sets wait for their respective policy attachment to ensure permissions are available ([#201](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/201)) ([2033858](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/20338580482518fa086e90d9f74a54e8046fcb9a))

## [5.11.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.11.0...v5.11.1) (2024-04-10)


### Bug Fixes

* Add aws to required providers ([#181](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/181)) ([59fd4fa](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/59fd4fa7b34daede721a27ba7fda44acfca8de29))

## [5.11.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.10.1...v5.11.0) (2024-04-03)


### Features

* Allow configuring max_session_duration for the ECS Task Execution role ([#186](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/186)) ([1b8cad1](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/1b8cad10d2f414ecfdeb48e1dee73eccadefad1a))

## [5.10.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.10.0...v5.10.1) (2024-04-01)


### Bug Fixes

* Dynamic network configuration in service module for external deployments with awsvpc networkmode ([#185](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/185)) ([c817ed9](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/c817ed992ed75d73a54f69bf130c3730af8ba709)), closes [#184](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/184)

## [5.10.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.9.3...v5.10.0) (2024-03-12)


### Features

* Allow disabling service creation to support creating just a task definition ([#176](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/176)) ([94c992a](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/94c992aef62e6c8249acb1109b49a5cf98457288)), closes [#162](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/162)

## [5.9.3](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.9.2...v5.9.3) (2024-03-07)


### Bug Fixes

* Update CI workflow versions to remove deprecated runtime warnings ([#178](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/178)) ([a1fd9ef](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/a1fd9ef2199a0a5e851e4d131f8bca84d0723065))

### [5.9.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.9.1...v5.9.2) (2024-03-04)


### Bug Fixes

* Add missing `Name` tag to service security group ([#177](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/177)) ([b3600de](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/b3600def4e922e00483596fb84153ec82b77fc20))

### [5.9.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.9.0...v5.9.1) (2024-02-19)


### Bug Fixes

* Pass CloudWatch log group name from the service module to the container definition module ([#168](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/168)) ([9a7c9da](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/9a7c9da0fbe686bbe0f9c687986065c4655ba923))

## [5.9.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.8.1...v5.9.0) (2024-02-12)


### Features

* Add support for cluster and container definition custom CloudWatch log group names ([#160](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/160)) ([9a8c7d3](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/9a8c7d3cb799ec297d8ae1891616bc2872799ab7))

### [5.8.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.8.0...v5.8.1) (2024-02-12)


### Bug Fixes

* Allow `cluster_settings` to be list of maps instead of single map ([#157](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/157)) ([c32a657](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/c32a65786dbfb28bac8fbc9f60ff3a4ac06830d9))

## [5.8.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.7.4...v5.8.0) (2024-01-29)


### Features

* Add var service_tags ([#159](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/159)) ([1290240](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/1290240980647d391b49d417cb6d201d5620544c))

### [5.7.4](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.7.3...v5.7.4) (2023-12-21)


### Bug Fixes

* Adding a `health_check` generates a new task definition revision on every `terraform apply` ([#149](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/149)) ([492e323](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/492e323c82447fcaecaa818dc9c258daa923f254))

### [5.7.3](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.7.2...v5.7.3) (2023-11-27)


### Bug Fixes

* Bump MSV of AWS provider to support AppAutoscaling target tags ([#141](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/141)) ([eb7538a](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/eb7538ab30af1a3f10836f96e413385b8f8e2138))

### [5.7.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.7.1...v5.7.2) (2023-11-16)


### Bug Fixes

* Allow setting `linux_parameters` without inconsistent left/right error ([#136](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/136)) ([45a37ac](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/45a37aca96651bf541aedc9778c063e12e4c317a))

### [5.7.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.7.0...v5.7.1) (2023-11-16)


### Bug Fixes

* Add missing tag variable in autoscaling target resource ([#135](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/135)) ([5872445](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/58724455b3738f060de860f298ebc79f3b5d04e6))

## [5.7.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.6.0...v5.7.0) (2023-11-15)


### Features

* Add create option for container definition ([#133](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/133)) ([66642c8](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/66642c898988bf04b414c681d1ae4e5ecac08ba1))

## [5.6.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.5.0...v5.6.0) (2023-11-03)


### Features

* Add the external resource equivalents to the outputs as the fallback value ([#131](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/131)) ([e9d920b](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/e9d920b62779a4ea237cd560f66134b320df88c4))

## [5.5.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.4.0...v5.5.0) (2023-10-31)


### Features

* Replace dynamic DNS suffix resolution for trusted service endpoints with static `*.amazonaws.com` ([#125](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/125)) ([f84dc7d](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/f84dc7d29247a6e2a1012f30bc5e47deeb1df925))

## [5.4.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.3.0...v5.4.0) (2023-10-30)


### Features

* Add support for easily enabling ECS Exec support ([#127](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/127)) ([76acddb](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/76acddb0cc1649fa4b7a8338f0b6253b68bdeb8e))

## [5.3.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.2.2...v5.3.0) (2023-10-30)


### Features

* Add support for using container definition CloudWatch log group name as prefix ([#126](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/126)) ([cf4101e](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/cf4101ea7c4ca315f8f9958156b6dfe48c0c4f51))

### [5.2.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.2.1...v5.2.2) (2023-08-22)


### Bug Fixes

* Correct `wait_until_stable_timeout` variable type ([#110](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/110)) ([daa2c0e](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/daa2c0e8baf0c451c5dd0f614e53e3495ac54a64))

### [5.2.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.2.0...v5.2.1) (2023-07-27)


### Bug Fixes

* Add default values for attributes that are showing up in plans and causing unnecessary diffs ([#101](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/101)) ([6be5cc1](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/6be5cc1e01c55ebe44c9330e1e075aa013953f3d))

## [5.2.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.1.0...v5.2.0) (2023-06-05)


### Features

* Add support for setting placement constraints separately between service and task definition ([#93](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/93)) ([a111e5d](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/a111e5d38dca8b8743f8844e8aaa68568e1d737e))

## [5.1.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.0.2...v5.1.0) (2023-06-05)


### Features

* Add option to ignore `load_balancer` changes to ECS service ([#81](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/81)) ([24bd1d8](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/24bd1d8d48596743a7cc5e74b1943b76e7916a5c))

### [5.0.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.0.1...v5.0.2) (2023-06-03)


### Bug Fixes

* Missing field LogConfiguration.LogDriver error when enable_cloudwatch_logging is false ([#91](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/91)) ([8ca6fd4](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/8ca6fd4320441ed1f20d2c1c526ad034ab8dc0ac))

### [5.0.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v5.0.0...v5.0.1) (2023-04-26)


### Bug Fixes

* Ensure that launch type is not specified when a capacity provider strategy is set on a service ([#80](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/80)) ([873cccf](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/873cccf1ea23b87fec8bffe0a4825178f0b1cacf))

## [5.0.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v4.1.3...v5.0.0) (2023-04-21)


### ⚠ BREAKING CHANGES

* Add support for creating ECS service and container definition (#76)

### Features

* Add support for creating ECS service and container definition ([#76](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/76)) ([57244e6](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/57244e69abea685f7d45352abc994779b5f6d352))

### [4.1.3](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v4.1.2...v4.1.3) (2023-01-24)


### Bug Fixes

* Use a version for  to avoid GitHub API rate limiting on CI workflows ([#73](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/73)) ([fbff232](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/fbff232279bc5292a8469aa2a999ed08f4457011))

### [4.1.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v4.1.1...v4.1.2) (2022-11-07)


### Bug Fixes

* Update CI configuration files to use latest version ([#71](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/71)) ([2f68113](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/2f68113130c3a815a2d0b83af0f645d561c1fbe0))

### [4.1.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v4.1.0...v4.1.1) (2022-07-25)


### Bug Fixes

* Allow for both Fargate and EC2/Autoscaling capacity providers in same cluster ([#69](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/69)) ([9cb2b84](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/9cb2b84e5bb3983392c2d4c0e1f2879b42bbf9a7))

## [4.1.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v4.0.2...v4.1.0) (2022-06-29)


### Features

* Export cluster name since cluster ID is exporting the ARN ([#67](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/67)) ([8c9273f](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/8c9273ff625ca8897d27af7bcb9e5d177a3a45c4))

### [4.0.2](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v4.0.1...v4.0.2) (2022-06-20)


### Bug Fixes

* Complete example EC2 instance cluster joining issue ([#64](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/64)) ([81a7a56](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/81a7a560ab976c7c4b983355de4b97af3637734a))

### [4.0.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v4.0.0...v4.0.1) (2022-06-11)


### Bug Fixes

* Add empty map to `execute_command_configuration` to avoid plugin crash from interface conversion ([#62](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/62)) ([1669236](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/16692361dfa3bd1506cea3e893f484790bab5c8a))

## [4.0.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.5.0...v4.0.0) (2022-06-08)


### ⚠ BREAKING CHANGES

* Upgrade module to include capacity providers and bump minimum supported versions (#60)

### Features

* Upgrade module to include capacity providers and bump minimum supported versions ([#60](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/60)) ([7a41657](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/7a41657bd07d42b73757863266b6ea68710c36ce))

## [3.5.0](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.4.1...v3.5.0) (2022-03-18)


### Features

* Add aws_ecs_cluster_capacity_providers resource ([#55](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/55)) ([bff70b3](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/bff70b384a337ed0a5f2254c08cd937c7a4ba90c))

## [3.4.1](https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.4.0...v3.4.1) (2021-11-22)


### Bug Fixes

* update CI/CD process to enable auto-release workflow ([#51](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/51)) ([c9e282b](https://github.com/terraform-aws-modules/terraform-aws-ecs/commit/c9e282b6a6d65c57ff29e34a0bed4c06ac1dbabd))

<a name="v3.4.0"></a>
## [v3.4.0] - 2021-09-07

- Drop support for Terraform 0.12
- feat: Add tags to aws_iam_instance_profile ([#49](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/49))


<a name="v3.3.0"></a>
## [v3.3.0] - 2021-06-28

- fix: Complete ECS example (IAM role not configured in ASG) ([#45](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/45))


<a name="v3.2.0"></a>
## [v3.2.0] - 2021-06-20

- feat: Add GovCloud support ([#44](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/44))


<a name="v3.1.0"></a>
## [v3.1.0] - 2021-05-07

- chore: Fixed code in example ([#41](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/41))
- chore: update CI/CD to use stable `terraform-docs` release artifact and discoverable Apache2.0 license ([#40](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/40))


<a name="v3.0.0"></a>
## [v3.0.0] - 2021-04-26

- feat: Shorten outputs (removing this_) ([#39](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/39))


<a name="v2.9.0"></a>
## [v2.9.0] - 2021-04-11

- feat: Add this_iam_instance_profile_arn output ([#38](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/38))
- chore: update documentation and pin `terraform_docs` version to avoid future changes ([#36](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/36))
- fix: correct documentation based on update by `terraform_docs` ([#35](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/35))
- chore: add ci-cd workflow for pre-commit checks ([#34](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/34))


<a name="v2.8.0"></a>
## [v2.8.0] - 2021-02-20

- chore: update documentation based on latest `terraform-docs` which includes module and resource sections ([#33](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/33))


<a name="v2.7.0"></a>
## [v2.7.0] - 2021-01-30

- fix: Fixed no capacity providers with a weight value greater than 0 error message ([#30](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/30))


<a name="v2.6.0"></a>
## [v2.6.0] - 2021-01-26

- fix: Converting type of `default_capacity_provider_strategy` from map to list ([#28](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/28))


<a name="v2.5.0"></a>
## [v2.5.0] - 2020-11-09

- feat: Added capacity providers options to ECS cluster ([#25](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/25))
- feat: add tags to ECS instance profile role ([#21](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/21))


<a name="v2.4.0"></a>
## [v2.4.0] - 2020-10-06

- feat: Added IAM role id to outputs ([#13](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/13))


<a name="v2.3.0"></a>
## [v2.3.0] - 2020-06-29

- feat: Add container insights ([#10](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/10))


<a name="v2.2.0"></a>
## [v2.2.0] - 2020-06-23

- fix: make the example workable ([#23](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/23))


<a name="v2.1.0"></a>
## [v2.1.0] - 2020-06-23

- fix: Remove the dependency of hard coded region and availability zones ([#22](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/22))


<a name="v2.0.0"></a>
## [v2.0.0] - 2019-06-09

- Updated module to support Terraform 0.12 ([#8](https://github.com/terraform-aws-modules/terraform-aws-ecs/issues/8))
- Fixed formatting
- Updated Terraform 0.12


<a name="v1.4.0"></a>
## [v1.4.0] - 2019-06-09

- Added changelog


<a name="v1.3.0"></a>
## [v1.3.0] - 2019-03-08

- Add tag support for ECS module


<a name="v1.2.0"></a>
## [v1.2.0] - 2019-03-05

- Updated pre-commit
- Added cluster name to outputs


<a name="v1.1.0"></a>
## [v1.1.0] - 2019-01-22

- Run pre-commit -a
- Add ARN output to README
- Add arn output
- Fix typos


<a name="v1.0.0"></a>
## [v1.0.0] - 2018-05-20

- Updated README.md
- Added pre-commit hooks with docs
- Use this_ in the outputs
- Fix output when create cluster is false
- Move ec2-instances to main.tf in the example for easier reading
- Add link to examples from the readme
- Remove fixed versions from other dependencies
- Use _ instead of -in the resource name
- Call the resource 'this'
- Fix typo
- Remove version: need to be able to run examples using latest automatically
- Create only ECS resources nothing more
- Adding EC2 instances
- Update all to newest version
- Add infrastructure to the example
- Create ECS cluster


<a name="v0.0.1"></a>
## v0.0.1 - 2017-09-26

- Initial commit
- Initial commit


[Unreleased]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.4.0...HEAD
[v3.4.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.3.0...v3.4.0
[v3.3.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.2.0...v3.3.0
[v3.2.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.1.0...v3.2.0
[v3.1.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v3.0.0...v3.1.0
[v3.0.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.9.0...v3.0.0
[v2.9.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.8.0...v2.9.0
[v2.8.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.7.0...v2.8.0
[v2.7.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.6.0...v2.7.0
[v2.6.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.5.0...v2.6.0
[v2.5.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.4.0...v2.5.0
[v2.4.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.3.0...v2.4.0
[v2.3.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.2.0...v2.3.0
[v2.2.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.1.0...v2.2.0
[v2.1.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v2.0.0...v2.1.0
[v2.0.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v1.4.0...v2.0.0
[v1.4.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v1.3.0...v1.4.0
[v1.3.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v1.2.0...v1.3.0
[v1.2.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/terraform-aws-modules/terraform-aws-ecs/compare/v0.0.1...v1.0.0
