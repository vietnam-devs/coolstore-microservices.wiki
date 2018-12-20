This supports for run it in development mode with automatically containerized code, publish to Kubernetes cluster, and watch for changes in code (*.cs, *.json) and yaml file

```bash
# helm template to k8s folder first
> cd deploys/scripts
> bash
> ./helm-template.sh
> exit
# run skaffold
> cd ../skaffold
> skaffold dev -f cart.yaml
```