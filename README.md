# Oxidian Actions

Reusable GitHub Actions from Oxidian.

## Quickstart

```
cd your-project/
claude
> Install github.com/oxidian/actions in this project following instructions in the README
```

## Available Actions

| Action | Description | Example |
|--------|-------------|---------|
| [ai-review](./ai-review/README.md) | AI-powered code review for pull requests using OpenAI Codex | [reusable](./ai-review-reusable-example.yml), [composite](./ai-review-composite-example.yml) |
| [cancel-ai-review](./cancel-ai-review/README.md) | Cancel AI review runs when auto-merge is enabled | [cancel-ai-review-example.yml](./cancel-ai-review-example.yml) |
| [ghcr-login](./ghcr-login/README.md) | Authenticate the runner to ghcr.io with `GITHUB_TOKEN` for the higher pull rate limit | [README usage](./ghcr-login/README.md#usage) |

## License

See [LICENSE](./LICENSE).
