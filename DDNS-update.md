This is simple docker container that will update deathraymind.net and all its subdomains with the proper ip address. In your portainer environment create a new stack and paste the following. 
`version: '2'`
`services:`
  `cloudflare-ddns:`
    `image: oznu/cloudflare-ddns:latest`
    `restart: always`
    `environment:`
    `- API_KEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
    `- ZONE=deathraymind.net`
    `- PROXIED=true`
Get a new api key from your cloudflare api key generator. 