## Dev server Data Import

1. `ssh ubuntu@saral-dev-api.anuvaad.org`
2. `sudo su`
3. `docker ps`
4. `docker exec -it saralpoc_saral-backend.1.wa866tox1r60dmqmrzwccwfm2 bash`

## CICD for Build and Deploy

1. Trigger below build to publish latest image to docker hub. Change Image or tag name as needed.
https://jenkins.idc.tarento.com/job/Saral/job/saral-backend/

2. Feed Image name with tag (say saral-backend:1.0-latest) for below dev server deployment.
https://jenkins.idc.tarento.com/job/Saral/job/deploy-to-poc/