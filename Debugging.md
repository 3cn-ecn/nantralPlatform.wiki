# Debugging the production server

There are several failure points that we can look into to make sure we find the cause for a bug.

## Deployment logs

If a problem happens during deployment, you can check the status of the GitHub Action responsible for deploying the latest pull request to production [here](https://github.com/nantral-platform/nantralPlatform/actions). This should provide enough informations for deployment related issues.

If you need more informations, re-run the build directly on the server:
1. Connect to the server using SSH.
2. Go to nantralPlatform/deployment with `cd nantralPlatform/deployment`.
3. Run `docker-compose build` to re-build the containers.

## Production logs

If a bug happens in the backend code (i.e a 500 error), you can mostlikely find its traceback in the container's logs.

1. Connect to the server using SSH.
2. Type `docker ps`.
3. Identify the `deployment_server` and copy its ID which should look like _d549359ecada_.
4. Run `docker logs <id> --follow`.
5. Once you are done, press CTRL+C to exit.
