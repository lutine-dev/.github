<p align="center">
  <a href="https://lutine.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lutine-dev/.github/main/profile/logo-on-dark.svg">
      <img src="https://raw.githubusercontent.com/lutine-dev/.github/main/profile/logo-on-light.svg" alt="Lutine" height="72">
    </picture>
  </a>
</p>

<h3 align="center">Make Terraform plans short enough to review</h3>

<p align="center">
  <a href="https://lutine.dev/sample-review.html"><b>Open a sample review</b></a> ·
  <a href="https://github.com/lutine-dev/lutine">Get the CLI</a> ·
  <a href="https://lutine.dev/guides/">Guides</a> ·
  <a href="https://lutine.dev/">lutine.dev</a>
</p>

Lutine is a free, open-source CLI that turns Terraform and OpenTofu plans into one short review for the pull request. A change that repeats in every region shows once, and the one region that differs stands out. Secrets are masked first.

## What a reviewer sees

Terraform prints about 70 lines for each of three regions. In Lutine's review, the policy edit they share is one entry:

> 🟠 **`aws_iam_policy` (update)**: 3 resources
>
> Risk: security/access boundary change on `aws_iam_policy`
>
> ```diff
>        "Action": [
> -        "s3:GetObject"
> +        "s3:GetObject",
> +        "s3:ListBucket"
>        ],
> ```

## What it does

- **Masks secrets on your machine.** Values that Terraform marks sensitive are always hidden. Lutine also looks for unmarked ones, and [will miss some](https://github.com/lutine-dev/lutine/blob/main/docs/security-model.md#limits-of-unmarked-secret-detection).
- **Groups repeated changes.** The same edit across projects or regions becomes one entry, with a list of everything it applies to.
- **Reads inside long strings.** Edits to JSON, YAML and HCL in IAM policies, Helm values and Nomad jobs show as the lines that changed.
- **Flags risk with fixed rules.** Replaced databases, IAM and firewall edits, and rollouts to several production regions stand out. There is no AI, so the same plan always gets the same answer.

It works beside the runner you already have. It never touches state and never runs apply.

## Try it on your own plan

```bash
terraform show -json plan.tfplan | docker run --rm -i --network=none ghcr.io/lutine-dev/lutine render --format html > review.html
```

`--network=none` cuts the container off from the network, so nothing in your plan can leave your machine. With OpenTofu, use `tofu show`. On macOS or Linux you can also run `brew install lutine-dev/tap/lutine`.

To get the review as a pull request comment, set it up with [GitHub Actions](https://lutine.dev/github-actions/) or [Atlantis](https://lutine.dev/atlantis/).

## Repositories

| Repository | What it is |
|---|---|
| [lutine](https://github.com/lutine-dev/lutine) | The CLI and the GitHub Action. Apache-2.0 |
| [homebrew-tap](https://github.com/lutine-dev/homebrew-tap) | The Homebrew tap for the CLI |

There is also a paid [review server](https://lutine.dev/server/) that you host yourself. It ties approvals to the exact plan. The CLI does not need it.

## About

Lutine is an early beta, built and maintained by [Pedro Gomes](https://github.com/Lusitaniae). Questions and ideas are welcome in [Issues](https://github.com/lutine-dev/lutine/issues) or at [hello@lutine.dev](mailto:hello@lutine.dev). To report a vulnerability, follow the [security policy](https://github.com/lutine-dev/lutine/security/policy).

The name comes from the Lutine bell at Lloyd's of London, rung when news arrived of an overdue ship.
