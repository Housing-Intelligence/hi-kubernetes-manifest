# hi-kubernetes-manifest
Configuration for kubernetes

## Publishing manifests

Run the **Publish Kubernetes Manifests** workflow from the Actions tab. It dispatches the reusable upload workflow in `hi-platform-cicd` with the source repository, source directory, destination bucket, and destination path. The Kubernetes caller requests YAML-only sync and stale YAML cleanup:

```text
s3://housing-intelligence-k8s-manifests/<k8s_manifest_path>/
```

The default path is `dev-latest`. The upload keeps the destination path in sync by deleting YAML objects that no longer exist in this repository; it does not delete non-YAML objects or files under other paths.

Organize manifests in ordered stage directories, for example `00-crds/` and `10-app/`; the control-plane loader applies these directories in version-sorted order. Root-level YAML files are not applied.

The repository needs a `CICD_TRIGGER_TOKEN` secret that can dispatch workflows in `hi-platform-cicd`. The selected environment there must provide the AWS role and permissions to list, upload, and delete objects under the target S3 path. Reusing the central workflow for private source repositories requires a `SOURCE_REPOSITORY_READ_TOKEN` secret in `hi-platform-cicd`.
