## Deployment guide

`nginX + NPL Web Server + NPL Table Database`

## Extensible
- Use `nginX` as load balancer to route request to one or more NPL web server process
- Separate `NPL Table Database` per table into multiple computer or process. 
- Ansible & Hudson CI: write ansible playbook for easy deployment and monitoring. 

## Security Guideline 
- nginX for `https` request

### IP Limit / Hour
When rate limit is reached, request are served with longer response time. 
Please refer to github api rate limit. 

### Rate Limit / Hour
On API level, such as registration API can only be called 20 times/hour per IP

## Tools 
- ansible 
- see also [[Testing]]