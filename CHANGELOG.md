# Changelog

## [1.12.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.11.0...v1.12.0) (2026-11-29)


### Features

* automerge Terraform lock file maintenance when the plans allow it ([#55](https://github.com/oslokommune/reusable-terraform-pr/issues/55)) ([4cfecb4](https://github.com/oslokommune/reusable-terraform-pr/commit/4cfecb43a4ccb7fe153eab1053c10a06cfdd4e93))

## [1.11.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.10.0...v1.11.0) (2026-11-23)

Plan jobs are now limited to 40 at a time by default. A new PR that changes
many stacks could create more than 80 plan comments in a minute. GitHub blocks
that, and the plan jobs then failed even though the plans succeeded.

You don't need to change anything. Runs with more than 40 stacks take a little
longer, including scheduled and manual runs. To change the limit, set
`max-parallel`:

```yaml
with:
  max-parallel: 20
```

Lower it if plan jobs still fail with "You have exceeded a secondary rate limit".

### Features

* add max-parallel input to limit concurrent plan jobs ([#53](https://github.com/oslokommune/reusable-terraform-pr/issues/53)) ([79c3d15](https://github.com/oslokommune/reusable-terraform-pr/commit/79c3d151dd6cf9fdc25dcc59cd275260208a386a))

## [1.10.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.9.0...v1.10.0) (2026-09-28)


### Features

* resolve Terraform version using resolve-terraform-version ([#49](https://github.com/oslokommune/reusable-terraform-pr/issues/49)) ([ff1642a](https://github.com/oslokommune/reusable-terraform-pr/commit/ff1642a4f1c82638b90a7c8d02bee12394a685a8))

## [1.9.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.8.0...v1.9.0) (2026-09-17)

Automerge rules can now name how severe a Terraform plan's changes may be,
per update type: `never` < `no-changes` (default) < `additive` <
`non-destructive` < `any-changes`.

```yaml
pr-automerge-rules: |
  [
    {"pattern": "**/prod/**", "major": "never",      "minor": "additive",    "patch": "non-destructive"},
    {"pattern": "**",         "major": "no-changes", "minor": "any-changes", "patch": "any-changes"}
  ]
```

Existing rules keep working: the old policy values are unchanged, and
unspecified update types still default to `no-changes`.

The `stack-results` output gains `changeSeverity` - the most severe kind of
change in the stack's plan, `null` when the stack was not classified (automerge
then assumes the worst). `hasChanges` is now Terraform's own verdict from
`-detailed-exitcode`; an import- or move-only plan has changes but severity
`no-changes`. See [stack results](https://github.com/oslokommune/reusable-terraform-pr#stack-results)
and [With automerge](https://github.com/oslokommune/reusable-terraform-pr#with-automerge)
in the README.

### Features

* derive has-changes from Terraform's plan exit code instead of the summary text ([fa55203](https://github.com/oslokommune/reusable-terraform-pr/commit/fa5520337a20298baa111fa6004641f7deb4ea52))
* rank Terraform plan changes by severity for granular automerge rules ([fa55203](https://github.com/oslokommune/reusable-terraform-pr/commit/fa5520337a20298baa111fa6004641f7deb4ea52))

## [1.8.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.7.0...v1.8.0) (2026-09-04)


### Features

* add Agent Plugins manifest ([014881b](https://github.com/oslokommune/reusable-terraform-pr/commit/014881be54796d03954c95f62f4184158300a440))
* add Claude Code plugin manifest and marketplace ([2bd4302](https://github.com/oslokommune/reusable-terraform-pr/commit/2bd43020a8cfcc74baa75dce23adfec0ef9a59f3))
* add terraform-drift-detection skill ([41408ee](https://github.com/oslokommune/reusable-terraform-pr/commit/41408ee8b40d585f9e5ef6e51d0fdb3b364de987))

## [1.7.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.6.3...v1.7.0) (2026-09-04)


### Features

* support scheduled drift detection ([#35](https://github.com/oslokommune/reusable-terraform-pr/issues/35)) ([72aa8bb](https://github.com/oslokommune/reusable-terraform-pr/commit/72aa8bbc71b958be5560a92e385d279a78213e0f))

## [1.6.3](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.6.2...v1.6.3) (2026-08-28)


### Dependency Updates

* update internal github actions ([#36](https://github.com/oslokommune/reusable-terraform-pr/issues/36)) ([5d30cb3](https://github.com/oslokommune/reusable-terraform-pr/commit/5d30cb3096bdef3ca9b2343aaa36ee663c48f9e9))

## [1.6.2](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.6.1...v1.6.2) (2026-08-17)


### Bug Fixes

* improve handling of large plans ([#32](https://github.com/oslokommune/reusable-terraform-pr/issues/32)) ([06bdc95](https://github.com/oslokommune/reusable-terraform-pr/commit/06bdc9556f74e5cd3b2e20163ef93883698cf208))

## [1.6.1](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.6.0...v1.6.1) (2026-08-14)


### Bug Fixes

* explain apply behavior in PR comments ([#30](https://github.com/oslokommune/reusable-terraform-pr/issues/30)) ([59aeeb1](https://github.com/oslokommune/reusable-terraform-pr/commit/59aeeb15c9728718e3d548f885baeb3574691e16))

## [1.6.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.5.2...v1.6.0) (2026-06-03)


### Features

* support multiple instances of the workflow in a repository ([#26](https://github.com/oslokommune/reusable-terraform-pr/issues/26)) ([8d145d2](https://github.com/oslokommune/reusable-terraform-pr/commit/8d145d280aaa89c29e4dfe662170a4432d9d48ca))

## [1.5.2](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.5.1...v1.5.2) (2026-04-20)


### Bug Fixes

* **deps:** bump actions to support Node.js 24 ([#20](https://github.com/oslokommune/reusable-terraform-pr/issues/20)) ([fcd4aa4](https://github.com/oslokommune/reusable-terraform-pr/commit/fcd4aa4142d67ff1800aab3b4dab15ff546965c7))

## [1.5.1](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.5.0...v1.5.1) (2026-04-16)


### Bug Fixes

* add concurrency group to prevent race condition on PR comments ([#10](https://github.com/oslokommune/reusable-terraform-pr/issues/10)) ([f98ef59](https://github.com/oslokommune/reusable-terraform-pr/commit/f98ef59cf848a4a1d2f47c4d47ce00470960915a))

## [1.5.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.4.4...v1.5.0) (2026-04-13)


### Features

* document supporting multiple keys ([#18](https://github.com/oslokommune/reusable-terraform-pr/issues/18)) ([20f5bc8](https://github.com/oslokommune/reusable-terraform-pr/commit/20f5bc8f5764c80d6176fda55b92977dc280f660))


### Bug Fixes

* Fail summarize job if any plan fails ([#16](https://github.com/oslokommune/reusable-terraform-pr/issues/16)) ([d9cf015](https://github.com/oslokommune/reusable-terraform-pr/commit/d9cf015130f9b9db503a1d91badd9ae2f189f30f))

## [1.4.4](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.4.3...v1.4.4) (2026-03-19)


### Dependency Updates

* update determine stacks to v1.2.1 ([d0a9407](https://github.com/oslokommune/reusable-terraform-pr/commit/d0a94072e1818ed17ea98994eafcd1b0cd9b46d3))

## [1.4.3](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.4.2...v1.4.3) (2026-03-18)


### Bug Fixes

* trigger release ([2f78c6c](https://github.com/oslokommune/reusable-terraform-pr/commit/2f78c6c5d5d3371a51ddbf0368e96b10a23e836a))

## [1.4.2](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.4.1...v1.4.2) (2026-03-04)


### Bug Fixes

* update determine-stacks to v1.1.4 ([#30](https://github.com/oslokommune/reusable-terraform-pr/issues/30)) ([04db135](https://github.com/oslokommune/reusable-terraform-pr/commit/04db135d7b1b5e7df74953dbc729490e25868254))

## [1.4.1](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.4.0...v1.4.1) (2026-03-03)


### Bug Fixes

* Do not trigger on issue comments ([#27](https://github.com/oslokommune/reusable-terraform-pr/issues/27)) ([165ce08](https://github.com/oslokommune/reusable-terraform-pr/commit/165ce08be63e7d34497bc77b8ad3b048be13bed9))

## [1.4.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.3.0...v1.4.0) (2026-02-27)


### Features

* more flexible automerge rules ([#25](https://github.com/oslokommune/reusable-terraform-pr/issues/25)) ([f896855](https://github.com/oslokommune/reusable-terraform-pr/commit/f896855d80f7207faaa55d87c7f21b105b5b98f8))

## [1.3.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.2.1...v1.3.0) (2026-02-19)


### Features

* add automerge support ([#14](https://github.com/oslokommune/reusable-terraform-pr/issues/14)) ([12f1317](https://github.com/oslokommune/reusable-terraform-pr/commit/12f1317448f92ab14e5d472b7846949abfdefe50))

## [1.2.1](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.2.0...v1.2.1) (2026-02-17)


### Dependency Updates

* update determine-stacks to v1.1.2 ([#11](https://github.com/oslokommune/reusable-terraform-pr/issues/11)) ([0665961](https://github.com/oslokommune/reusable-terraform-pr/commit/0665961a145816bd4520f6ae69fb754d26af54c1))

## [1.2.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.1.0...v1.2.0) (2026-01-29)


### Features

* add summary output when no stacks are found ([093dc23](https://github.com/oslokommune/reusable-terraform-pr/commit/093dc2302ece64e7dd55331714e14946279fd635))


### Bug Fixes

* check if there exists any summaries before trying to access non-existing directory ([223dd1b](https://github.com/oslokommune/reusable-terraform-pr/commit/223dd1bc3ea5cabfcab10b2039f92e7e7f02d62a))
* check if there exists any summaries before trying to access non-existing directory ([72f5f3a](https://github.com/oslokommune/reusable-terraform-pr/commit/72f5f3ad0f0d5f5121c3f60eeac85879ca38b7a2))

## [1.1.0](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.0.1...v1.1.0) (2026-01-20)


### Features

* support running outside of PRs ([#2](https://github.com/oslokommune/reusable-terraform-pr/issues/2)) ([b69056a](https://github.com/oslokommune/reusable-terraform-pr/commit/b69056a97a3fe788725d12c176da4e8fa4790321))

## [1.0.1](https://github.com/oslokommune/reusable-terraform-pr/compare/v1.0.0...v1.0.1) (2026-01-19)


### Bug Fixes

* expose new inputs ([8332dcc](https://github.com/oslokommune/reusable-terraform-pr/commit/8332dccdb47b4b5852015ed97050ccb28a5b636e))
* expose planned stacks as an output ([1417933](https://github.com/oslokommune/reusable-terraform-pr/commit/14179338570b2128b7e7b326349d64113e812dd4))

## 1.0.0 (2026-01-15)


### Bug Fixes

* initial release ([3583ba7](https://github.com/oslokommune/reusable-terraform-pr/commit/3583ba71b0cf86b4ce7680319b6793416975d973))
