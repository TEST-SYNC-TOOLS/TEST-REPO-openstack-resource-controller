## This is for testing rebasebot
### Basic rebase using Github App key and Github Clone key: 
```bash
rebasebot --source https://github.com/dlaw4608/TEST-REPO-openstack-resource-controller:rebasebot-app-creds 
--dest TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:main --rebase TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:rebasebot-app 
--github-app-key ~/secrets/merge-bot/dlaw_github_private_app_key/app-dlaw.2026-02-18.private-key.pem  
--github-cloner-key ~/secrets/merge-bot/dlaw_github_cloner_private_key/dlaw-cloner.2026-02-06.private-key.pem 
--github-app-id 2893123 
--github-cloner-id 2807590
```    