# Flask DevSecOps Pipeline

[![CI Pipeline](https://github.com/Shoot007/flask-devsecops-pipeline/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Shoot007/flask-devsecops-pipeline/actions/workflows/ci.yml)

This project uses a small Flask API to explore a practical CI question: which security findings should fail a build, and which ones should a developer review?

For example, a high-severity dependency finding from Grype fails the pipeline. A high-severity finding in the Docker image shows up in a Trivy report, but the build can still pass. You can see both decisions in [ci.yml](.github/workflows/ci.yml).

## Run the API locally

You’ll need Python 3.12. Vault is optional for the local API.

```bash
git clone https://github.com/Shoot007/flask-devsecops-pipeline.git
cd flask-devsecops-pipeline
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app app run --host 127.0.0.1 --port 5000
```

On Windows, use `.\.venv\Scripts\Activate.ps1` in PowerShell in place of the `source` command.

In a second terminal, check the response headers and the API version.

```bash
curl -i http://127.0.0.1:5000/health
curl http://127.0.0.1:5000/version
```

Look for `200 OK`, `X-Frame-Options: DENY` and `X-Content-Type-Options: nosniff` on the first response. The CI smoke test checks those same headers. The `uptime` value is a fixed sample.

The login, logout and profile routes return demo responses. They don’t authenticate users. The `/crash` route deliberately returns a 500 so you can compare the error in the server log with the JSON a client sees.

## What runs on GitHub Actions

Pushes and pull requests targeting `main` start the [CI pipeline](https://github.com/Shoot007/flask-devsecops-pipeline/actions/workflows/ci.yml). Once the Flask smoke test passes, eight jobs run in parallel.

| Job | What to look for |
| --- | --- |
| Bandit | High-severity Python findings with at least medium confidence fail the job. |
| Semgrep | The Python and Flask rules report error-level findings in `semgrep-report.json`. |
| Trivy | Separate JSON reports cover the built image and repository configuration. The image scan skips vulnerabilities without a fix. |
| Grype | The scan of `requirements.txt` fails on high or critical findings. |
| Syft and Grype | Syft lists the packages in the image in a CycloneDX software bill of materials (SBOM). Grype checks that list for critical vulnerabilities without blocking the build. |
| OWASP ZAP | A baseline scan checks the running API on the GitHub runner. This step can fail without stopping the workflow. |
| Checkov | The job log shows findings for Terraform and the GitHub Actions workflows. |
| Kubernetes | Trivy checks the manifests. The job also sends [pod-secure.yaml](k8s/base/pod-secure.yaml) to the public Kubesec service for scoring. |

To review a run, open its **Summary** and scroll to **Artifacts**. Start with `grype-sca-report` and `trivy-report`. The first covers the Python requirements. The second also gives you a view of what ships in the container, including OS packages.

The workflow builds images for scanning. It doesn’t publish them or deploy to a cluster.

## Run with Docker and Vault

Stop the local Flask server first so port 5000 is free. Docker Compose starts Gunicorn and a development Vault server, both bound to localhost. The [Docker image](dockerfile) runs as a non-root user. [Compose](Docker-compose.yml) makes the app filesystem read-only, mounts a writable `/tmp` and drops all Linux capabilities.

```bash
docker compose -f Docker-compose.yml up --build -d
```

Vault starts empty. Once it’s ready, add a sample key and restart Flask because [app.py](app.py) reads the key at startup.

```bash
docker compose -f Docker-compose.yml exec -e VAULT_ADDR=http://127.0.0.1:8200 -e VAULT_TOKEN=dev-root-token vault vault kv put -mount=secret flask-app secret_key=local-lab-value
docker compose -f Docker-compose.yml restart flask
curl -i http://127.0.0.1:5000/health
```

If the Vault lookup fails or `VAULT_TOKEN` is unset, Flask falls back to `SECRET_KEY` from the environment. A successful health check only tells you that Flask is responding. For Vault errors, check `docker compose -f Docker-compose.yml logs flask`.

The development token is public and the data is temporary. Use sample values only. Run `docker compose -f Docker-compose.yml down` when you’re done.

## Two comparisons worth trying

- **Kubernetes** — Compare [pod-insecure.yaml](k8s/base/pod-insecure.yaml) with [pod-secure.yaml](k8s/base/pod-secure.yaml). Follow the database password from a literal value to a Secret reference, then compare the container privileges and writable paths. The [example Secret](k8s/base/secret.yaml) contains dummy values. Keep the privileged pod off your cluster.
- **Terraform** — Compare the SSH rules and RDS settings in [main.tf](terraform/main.tf) and [main_secure.tf](terraform/main_secure.tf). Both files declare the same resources. They’re side-by-side examples for static analysis, so don’t run `terraform apply` in that directory.

The [STRIDE threat model](threat-model.json) covers the API data flow. The [code review exercise](code_review_fixed.py) and [custom Semgrep rules](.semgrep/custom-rules.yml) are separate from the Flask app and the default CI scans.
