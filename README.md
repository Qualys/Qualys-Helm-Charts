# Qualys Helm charts

A collection of Qualys charts for deploying Qualys product in Kubernetes and Openshift clusters.

## Track chart updates with Renovate

For a Helm chart in a repository managed by Renovate, declare `qualys-tc` as a
dependency in `Chart.yaml`:

```yaml
apiVersion: v2
name: example
version: 0.1.0
dependencies:
  - name: qualys-tc
    version: "2.11.2"
    repository: https://qualys.github.io/Qualys-Helm-Charts/
```

Use the chart version you currently deploy. Renovate's [Helm v3 manager](https://docs.renovatebot.com/modules/manager/helmv3/)
reads the published chart index through its [Helm datasource](https://docs.renovatebot.com/modules/datasource/helm/),
so GitHub Releases are optional for dependency updates.
