## Deployment guide

`nginX + NPL Web Server + NPL Table Database`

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