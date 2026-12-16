# configure-kosli-credentials

Exchange a GitHub Actions identity token for a short-lived Kosli access token.

A job that uses this action needs no Kosli secret. The action asks GitHub for the job's OIDC
identity token, exchanges it at a [Kosli](https://kosli.com) host for an access token that lasts a
few minutes, masks that token in the log, and exports it as `KOSLI_API_TOKEN` so that the steps
after it (the Kosli CLI, `curl`) are authenticated. It is to Kosli what
`aws-actions/configure-aws-credentials` is to AWS.

> [!WARNING]
> **Not released yet.** No version of this action has been tagged, and its inputs, outputs and
> behaviour may still change without notice.

## Usage

```yaml
jobs:
  report:
    runs-on: ubuntu-latest
    permissions:
      id-token: write # lets the job ask GitHub for its identity token
      contents: read
    steps:
      - uses: actions/checkout@v7

      - uses: kosli-dev/setup-cli-action@v5

      - uses: kosli-dev/configure-kosli-credentials@main
        with:
          org: my-org
          service-account: github-ci

      # KOSLI_API_TOKEN, KOSLI_HOST and KOSLI_ORG are now in the environment.
      - run: kosli list environments
```

There is no release to pin to yet. `@main` moves; for anything you rely on, pin the action to a
full commit SHA.

The job must have `permissions: id-token: write`. Without it GitHub gives the job no identity
token and the action fails, saying so. Naming any permission turns the unnamed ones off, so keep
the ones the job already uses, such as `contents: read` for a checkout.

## Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `host` | no | `https://app.kosli.com` | The Kosli host, written as the instance knows itself: `https://`, the host name, and nothing after it (one trailing slash is ignored). A comma-separated list is accepted; see [Several hosts](#several-hosts). |
| `org` | yes | | The Kosli org. |
| `service-account` | yes | | The service account to act as. It needs a trust rule that matches the job; see [Setting up Kosli](#setting-up-kosli). |
| `duration-seconds` | no | unset | How long the access token should last. Unset, Kosli chooses: 300 seconds, or the trust rule's limit if that is lower. A value above the rule's limit is refused. |

Inputs are checked before anything is sent. A host must be an `https://` URL with no path, query
or fragment. `http://` is accepted for `localhost` and `127.0.0.1` only, which is how this
repository tests itself.

## Outputs

| Output | Meaning |
|---|---|
| `expires-in` | The number of seconds the access token is valid for, counted from when it was issued. With several hosts, the smallest of theirs. |

No output carries the token.

## Exported environment variables

These are set for every later step of the same job:

| Variable | Value |
|---|---|
| `KOSLI_API_TOKEN` | The access token. With several hosts, one per host, joined with commas. |
| `KOSLI_HOST` | The host. With several hosts, all of them, joined with commas. |
| `KOSLI_ORG` | The `org` input. |

## Several hosts

The Kosli CLI accepts comma-separated lists in `KOSLI_HOST` and `KOSLI_API_TOKEN`, matched by
position, to report to more than one Kosli instance. Give the action the same list:

```yaml
      - uses: kosli-dev/configure-kosli-credentials@main
        with:
          host: https://app.kosli.com,https://kosli.example.com
          org: my-org
          service-account: github-ci
```

Each host gets an identity token of its own, with that host as its audience, and an exchange of
its own. The tokens are joined in the hosts' order. The same `org`, `service-account` and
`duration-seconds` are asked of every host, so each instance needs the service account and a
trust rule. If any host fails, the step fails and nothing is exported for any of them.

## Setting up Kosli

Kosli needs two things before it will accept a job's identity token:

1. A service account in the org, for the job to act as.
2. A trust rule on that service account, naming who may act as it: the issuer of the identity
   token and the claims it must carry.

An admin of the org makes both on the org's **Service accounts** page in Kosli. To add the trust
rule, open the service account's menu, choose **Add trust rule**, and fill in:

| Field | What to enter |
|---|---|
| Issuer | `https://token.actions.githubusercontent.com`. It is always this for GitHub Actions. |
| Claims | `sub`, with the `sub` of the job to admit; see [What `sub` looks like](#what-sub-looks-like). Then `repository_id` or `repository_owner_id`; see [The id a rule must name](#the-id-a-rule-must-name). |
| Longest token, in seconds | Optional, from 60 to 3600. Left blank, a token lasts five minutes. Set it if you want `duration-seconds` to ask for more than that. |

A job is admitted when its identity token carries every claim the rule names, each with exactly
the value given. The rule is listed under the service account, above its API keys, and can be
deleted there. A rule cannot be edited: delete it and add another.

### What `sub` looks like

GitHub decides the `sub` of a job's identity token from what the job is running for:

| The job runs for | `sub` |
|---|---|
| A push to a branch | `repo:<owner>/<repo>:ref:refs/heads/<branch>` |
| A pull request | `repo:<owner>/<repo>:pull_request` |
| A job that names a deployment environment | `repo:<owner>/<repo>:environment:<name>` |

In a reusable workflow, `sub` is the calling repository's, not that of the repository holding the
reusable workflow.

The `<owner>/<repo>` part has two forms. GitHub writes it with the owner's and the repository's
numeric IDs, as `<owner>@<owner-id>/<repo>@<repo-id>`, for a repository created, renamed or
transferred after 15 July 2026, and for one that has opted in to what GitHub calls immutable
subject claims. Older repositories keep the names alone. This repository is a new one, and a
push to its `main` branch presents:

```text
repo:kosli-dev@60883186/configure-kosli-credentials@1496537339:ref:refs/heads/main
```

A GitHub organization or repository can also change which claims make up `sub`. So the surest
way to get a trust rule right is to run the action once and copy the `sub` it prints: it shows
the one it presented both when the exchange succeeds and when it is refused. GitHub documents the
claims and both forms in its
[OpenID Connect reference](https://docs.github.com/en/actions/reference/security/oidc).

> [!CAUTION]
> Every pull request in a repository has the same `sub`, the one ending `:pull_request`. A
> trust rule for it admits the run of every pull request in that repository, whatever the pull
> request changes. Give such a rule a service account that can do no more than you would let any
> pull request do.

### The id a rule must name

Kosli refuses a trust rule for GitHub's issuer unless it names an id, because GitHub signs
identity tokens for every repository it hosts and a name can change hands. When a repository or
its owner is renamed or deleted, somebody else can take the name, and their jobs then present
the same `sub`. GitHub never gives an id to anyone else. So beside `sub`, a rule needs one of:

- `repository_id`, the numeric id of the repository, or
- `repository_owner_id`, the numeric id of the user or organization that owns it.

Every identity token GitHub issues carries both claims. This prints the repository's id and then
its owner's:

```shell
gh api repos/my-github-org/my-repo --jq '.id, .owner.id'
```

A rule needs neither claim when its `sub` is in the form that carries both ids, described above.

### Making a rule with the API

A trust rule can also be made with an API call, which suits rules kept in code. An admin of the
org makes the call, authenticated with their own Kosli API token:

```shell
curl --request POST \
  --header "Authorization: Bearer ${KOSLI_ADMIN_API_TOKEN}" \
  --header "Content-Type: application/json" \
  --data '{
    "issuer": "https://token.actions.githubusercontent.com",
    "claims": {
      "sub": "repo:my-github-org/my-repo:ref:refs/heads/main",
      "repository_id": "123456789"
    },
    "max_duration_seconds": 900
  }' \
  "https://app.kosli.com/api/v2/service-accounts/my-org/github-ci/trust-rules"
```

The fields are the page's: `issuer`, `claims`, whose values are all written as text, and
`max_duration_seconds` for the longest token.

## Troubleshooting

### The job cannot ask GitHub for an identity token

`ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN` exist only in a job that has
`permissions: id-token: write`. Add it to the job. GitHub does not give that permission to a
workflow run for a pull request from a fork.

### Kosli refused the identity token (HTTP 400)

Kosli answers every refusal the same way, whether the org does not exist, the service account does
not exist, no trust rule matches, or the duration asked for is above the rule's limit. The reason
is recorded only in Kosli's own logs. The action therefore prints what it asked for and the three
claims of the identity token that a trust rule is written against, beside the things to check:

```text
Error: Kosli at https://app.kosli.com refused the identity token (HTTP 400 invalid_grant: The identity token was not accepted for this service account.). Nothing was exported.

Asked for:
  host:             https://app.kosli.com
  org:              my-org
  service account:  github-ci
  duration-seconds: 900

The identity token GitHub issued to this job says:
  sub: repo:my-github-org/my-repo:ref:refs/heads/main
  aud: https://app.kosli.com
  iss: https://token.actions.githubusercontent.com

Kosli gives the same answer whatever the reason, and records the reason only in its own
logs. Check that:
  - the service account "github-ci" exists in the org "my-org" at https://app.kosli.com
  - it has a trust rule whose issuer is https://token.actions.githubusercontent.com and whose sub is exactly the sub above
  - every other claim that rule names matches this job (other claims are not printed here, because this log may be public)
  - duration-seconds (900) is not above the rule's max_duration_seconds
  - https://app.kosli.com is the URL that Kosli instance knows itself by, since it accepts a token only when aud is exactly that
```

Copy the `sub` from that output into the trust rule if it is the job you meant to admit. A 400 is
never retried: the answer would be the same.

### A later step is told its token is not valid

The access token expires, after 300 seconds unless `duration-seconds` asked for longer. A step
that starts after that is not authenticated. Run the action again just before the steps that need
it, or ask for a longer token and raise the rule's `max_duration_seconds` to allow it. The action
does not renew a token.

### Kosli or GitHub could not be reached

A network error, a timeout (10 seconds a request) or a 5xx answer is tried again, three attempts
in all for each host, waiting 1 second and then 2 seconds between them. Each attempt uses a new
identity token. Any other answer fails the step at once.

## Security

- **Nothing is stored.** There is no Kosli secret in the repository, the organization or the
  workflow. The action writes only to the runner's `GITHUB_ENV` and `GITHUB_OUTPUT` files.
- **The token is masked.** The access token and the identity token are registered with
  `::add-mask::` before anything else is done with them, so the runner replaces them in the log.
  Masking is a match on the exact text: a step that prints the token transformed (encoded, or cut
  in pieces) will not be masked.
- **The log gets three claims and no more.** Of the identity token, the action prints `sub`, `aud`
  and `iss`. Other claims name the person who triggered the run, and a public repository's logs
  are public.
- **The token cannot be revoked; it expires.** Keep `duration-seconds` as short as the job allows.
- **Every later step of the job can read the token**, including other actions. Put this step just
  before the steps that need it.
- **An identity token is used once.** It is asked for with the Kosli host as its audience, sent to
  that host only, over HTTPS, and never sent again; a redirect is not followed.
- **No dependencies.** The action is the files under `src/` and Node's standard library; there
  is no `node_modules` and no bundle.

## Development

```shell
npm test
```

runs the unit tests with Node's own test runner (Node 24 or later). There is nothing to install.
The reasons behind the design are in [docs/decisions.md](docs/decisions.md).

## License

[MIT](LICENSE).
