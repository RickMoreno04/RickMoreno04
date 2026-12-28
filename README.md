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

I’m Rick Lorin Moreno, a **DevOps Engineer** based in Taguig City, Philippines. I work across AWS and Azure, building CI/CD workflows and maintaining production infrastructure. I’m interested in making delivery more repeatable, strengthening server security, and helping teams understand and manage their cloud costs.

I earned a **Bachelor of Science in Information Technology, Magna Cum Laude**, from the Polytechnic University of the Philippines–Taguig. I’m an **AWS Certified Cloud Practitioner**.

## Experience

At **S.P. Madrid & Associates**, I moved from DevOps Intern to DevOps Engineer. I now help plan and provision cloud resources, maintain production environments on AWS and Azure, and build GitHub Actions CI/CD workflows with development teams. My work also includes AWS cost reporting and identifying and remediating infrastructure security issues.

Earlier, I automated Docker deployments to Amazon EC2 and introduced monitoring, logging, and tracing with Grafana, Prometheus, Loki, and Tempo. I also added security checks to delivery workflows, including SonarQube analysis, dependency and secret scanning, and OWASP testing.

## Selected projects

- **PopQuery** · Cloud hosted a static website with Amazon S3, CloudFront, Route 53, and Vercel, with DNS configuration and automated deployments.
- **Online Document Request and Management System** · Maintained a student and registrar document system on Hostinger, configured DNS and MySQL, and automated application deployments with GitHub Actions.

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
