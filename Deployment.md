This is roughly how deployments would work at this exact moment, but things are likely to improve:

- clone repo
- `make` will install the 3 sub modules, data_model, api & ui
- assuming elasticsearch is up and running
- `yarn mappings` will insert the mappings into elasticsearch
- `yarn server` will begin the pm2 process for the api
  - *note*: it is recommended to have nginx used as a reverse proxy which points to the running pm2 service

At this point a Netlify ENV can be set for the API url. This should give admins access to the admin interface where they can:

- attach their google sheets token and begin the initial sheets -> mongo -> elasticsearch loading process
- create an arranger version from an existing config we will add to this repository
- turn on the graphql endpoint