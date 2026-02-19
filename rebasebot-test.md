## This is for testing rebasebot
### Basic rebase using Github User Token: 
```bash
rebasebot --source https://github.com/dlaw4608/TEST-REPO-openstack-resource-controller:rebasebot-user-token \       
--dest TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:main \     
--rebase TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:rebasebot-basic \           
--github-user-token ~/github_token/github_access_token.txt
```    