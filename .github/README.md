# Private images for p2nc-integrator

Set the GitHub Actions secrets `REGISTRY_USERNAME` and `REGISTRY_PASSWORD`
from the zot account `ci-p2nc-integrator` before enabling this workflow.

On a push to `main` or a manual run on `main`, the Docker job uses the JAR
cached by the Maven release job. Once that job succeeds, CI publishes
`registry.planlos.eu/p2nc-integrator:sha-<full-commit>`. If the tag exists,
CI skips the image build and push. The workflow summary records the digest.

The pilot ends at publication. SSH deployment is paused.
