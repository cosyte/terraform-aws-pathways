# cosyte/terraform-aws-pathways

Our Terraform module that runs Cosyte Pathways on AWS ECS Fargate in a consumer's account. The root
composes the submodules under `modules/`: `kms`, `logs`, `security_groups`, `database`, `iam`,
`load_balancers`, `ecs`, and the optional `bucket`, `sftp` and `alarms`, each off by default.

@AGENTS.md

## Gate

The gate is written once, under `## The gate` in `AGENTS.md`: run it from the repo root, in that
order, on the versions `mise.toml` pins. No credentials exist here, and no session runs
`terraform plan` or `apply` against an account.

## Hazard: this module creates infrastructure that carries PHI

A consumer applies this module in their own cloud account to run an engine that moves PHI-bearing
messages. A wrong default (a public endpoint, an unencrypted volume, a broad role, logs that carry
message bodies) exposes patient data in someone else's account, and they may not notice. A green
gate does not show it: tests plan against mocks, so a default is only as safe as its review. Read
every changed default and every widened policy in the diff, and say in the pull request why it is
safe.

## Rules

- A new capability is one `<feature>_enabled` switch, off, and with it off the module plans what
  it planned before: Container Insights was on and wrote to a log group outside our key (#1).
- A password or token never enters plan or state: generate it with an ephemeral resource and pass
  it in write-only arguments, as the database password and the health token are (#1, #7).
- An input that goes into a policy refuses `*` and `?`: a `home_prefix` of `partners/*` reached
  every partner's SFTP home (#3).
- A resource that gains `count` gets a `moved` block, so an existing deployment plans no
  replacement: without them, the existing-database switch would replace the RDS instance (#5).
- A shape the engine cannot run safely yet is a README alone, with no Terraform, so nobody builds
  it believing it is supported (#5).
- Every run block is `command = plan`, under `scripts/test.sh`, which takes every AWS credential
  away: a test that can reach an account is worse than none (#1).
- A changed input or output is a regenerated `docs-content/` page in the same commit:
  `scripts/docs.sh` fails on a page that differs from the code (#4).
- Synthetic values only: no secret, account id or real hostname in any file (#1).
- We, not third person, and Cosyte with a capital C. The only compliance claim is that we sign
  Business Associate Agreements: never call software HIPAA compliant (#3).
