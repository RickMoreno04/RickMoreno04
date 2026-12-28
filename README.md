<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/devops-still.svg">
    <img src="./assets/devops.svg" width="100%" alt="Rick Lorin Moreno, DevOps Engineer. A change moves from commit to build, deployment and monitoring.">
  </picture>
</p>

<p align="center">
  <a href="https://rick-lorin-moreno-portfolio.vercel.app/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://ph.linkedin.com/in/rick-lorin-moreno">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://www.credly.com/badges/966bcbf5-4195-42fe-a777-cb0796df29c4/public_url">AWS credential</a>
</p>

I’m Rick, a **DevOps engineer** working with AWS and Azure. I build deployment pipelines and set up monitoring so that when something breaks, I can trace it back to the change that caused it.

## My deployment workflow

- **Test** · I use Gitleaks in pre-commit hooks to catch secrets and GitHub Actions to run tests.
- **Deploy** · I package apps with Docker and automate releases to Amazon ECS.
- **Observe** · When a metric spikes in Prometheus, I use Grafana to compare Loki logs and Tempo traces.

## DevOps toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,azure,docker,githubactions,linux,bash,python,git,nginx,grafana,prometheus" alt="AWS, Azure, Docker, GitHub Actions, Linux, Bash, Python, Git, Nginx, Grafana and Prometheus">
</p>

<table>
  <tr>
    <td width="67%"><img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=RickMoreno04&theme=github_dark" width="100%" alt="GitHub profile statistics"></td>
    <td width="33%"><img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=RickMoreno04&theme=github_dark" width="100%" alt="Most used programming languages across repositories"></td>
  </tr>
</table>

## Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RickMoreno04/RickMoreno04/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/RickMoreno04/RickMoreno04/output/github-snake.svg" alt="Animated snake following my GitHub contribution graph">
</picture>

The snake artwork refreshes daily through GitHub Actions. Run the **Update contribution snake** workflow manually to refresh it sooner.

## Featured project · [Fibrion](https://github.com/RickMoreno04/fibrion)

I built a daily AWS trivia game where you have 15 seconds to name a service. The rarer your answer, the farther you travel from Singapore along a simulated fiber cable.

The [GitHub Actions workflow](https://github.com/RickMoreno04/fibrion/blob/main/.github/workflows/ci.yml) checks the question bank, builds the app and runs Playwright tests on every push and pull request. The [AWS Amplify guide](https://github.com/RickMoreno04/fibrion/blob/main/docs/deployment.md) walks through packaging the game and keeping preview environments separate from production.
