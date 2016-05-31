# Deploy on OpenShift
Using latest unstable Node version.

```shell
rhc app create <app_name> \
  https://raw.githubusercontent.com/icflorescu/openshift-cartridge-nodejs/master/metadata/manifest.yml \
  -e NODE_VERSION_URL=https://semver.io/node/unstable \
  --from-code=https://github.com/coast-team/sigver.git#openshift
```
