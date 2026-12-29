<p align="center"><a lang="ru" href="CONTRIBUTING.md">Русский</a> · <strong>English</strong></p>

# Contributing to Scheduler

Read the [Scheduler license](https://github.com/SchedulerTeam/Scheduler/blob/master/LICENSE) and [code of conduct](CODE_OF_CONDUCT.en.md) first. You may build and run Scheduler to investigate defects and prepare contributions to the official project. Independent deployments are prohibited.

## Getting started

1. Check [open issues](https://github.com/SchedulerTeam/Scheduler/issues). For a feature, university or breaking API change, [open an issue](https://github.com/SchedulerTeam/Scheduler/issues/new/choose) first. Small fixes can go straight to a pull request.
2. Branch from the latest default branch, `master` for [Scheduler](https://github.com/SchedulerTeam/Scheduler) or `main` for the [organization profile](https://github.com/SchedulerTeam/.github).
3. Use synthetic data. Keep environment files, secrets, archives, model weights, logs and user messages out of Git.
4. Address one issue per pull request. Describe the visible change and checks. Include mobile and desktop screenshots for UI changes. For migrations, explain how to upgrade an existing database and roll back the application.

## Checks

- **Bot and API.** Add a regression test that reproduces the original bug. Check the affected roles and workflows. See the [build and test commands](https://github.com/SchedulerTeam/Scheduler/blob/master/docs/guide.md#проверка).
- **Web interfaces.** Keep styles in a neighboring `.module.css` file. Check both themes, narrow screens, keyboard navigation and reduced motion in the local demo.
- **Database.** Add a new migration and preserve checksums of applied files. Verify a fresh install, an upgrade and runtime permissions.
- **Integrations.** A [managed parser](https://github.com/SchedulerTeam/Scheduler/blob/master/docs/managed-parsers.md) implements `parser/v1` independently of `internal`. Test with local response samples. For [connector API](https://github.com/SchedulerTeam/Scheduler/blob/master/docs/connector-api.md) changes, keep the Go and Python SDKs, JSON Schema, OpenAPI and compatibility notes in sync.
- **Organization profile.** Check links, both banners and the issue forms in the main repository.

For timetable errors, see [support](SUPPORT.en.md). Report vulnerabilities [privately](SECURITY.en.md).
