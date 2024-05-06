We are not deploying the web version is CICD for now, so the deployment should be done manually.

## Replace URLs

- Change `homepage` to `https://tnoodle.worldcubeassociation.org/scramble` in the file `client/package.json`
- Change `backendUrl` to `new URL("https://tnoodle.worldcubeassociation.org")` in the file `client/src/main/api/tnoodle.api.ts`
- Build a docker TNoodle docker version. You can get instructions in TNoodle's ECR created by the iac.
- Restart the TNoodle ECS task.