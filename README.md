# PROJECT: CI/CD Pipeline with GitHub Actions & Docker
# step1:
  - create folder and create Dockerfile, app.js, package.json, docker-compose.yml, services.yml & .github/workflows/cicd.yml file.
# step2:
  - create new repositry in DOCKERHUB & create personal access token
# step3:
  - Add secrets in GitHub
    - DOCKER_USERNAME
    - DOCKER_PASSWORD
# step4:
  - After docker build & run
# step5:
  - git init,git add,git commit,git branch,git remote add,git push
# step6:
  - Docker Image Link:docker.io/<username>/ci-cd-demo:latest
# step7:
  - create Kubernetes deployment.yml & service.yml file
  - RUN below commands
    - kubectl apply -f deployment.yml
    - kubectl apply -f service.yml
  - To verify the deployment run below command
    - kubectl get pods
# step7:
  - Port-Forwarding a Deployment
  - kubectl port-forward svc/<service-name> <local-port>:<service-port>
# step8:
  - Deployment Screenshot:localhost:3000
  - Deployment screenshots
![dashboard screenshot](./Screenshot%202025-08-22%20183353.png) 