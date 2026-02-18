## This is for testing merge-bot
### Basic Merge: 
```bash
merge-bot --source https://github.com/dlaw4608/TEST-REPO-openstack-resource-controller:merge-bot-basic-merge   --dest TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:main   --merge TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:merge-bot-main   --bot-name "
shiftstack-merge-bot" --bot-email "shiftstack-merge-bot@redhat.com"   --github-app-key ~/secrets/merge-bot/github_private_key   --github-cloner-key ~/secrets/merge-bot/github_cloner_private_key 
```    

### Basic Merge with ```--update-go-modules``` & ```--run-make```included:
```bash
merge-bot --source https://github.com/dlaw4608/TEST-REPO-openstack-resource-controller:merge-bot-go-update   --dest TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:main   --merge TEST-SYNC-TOOLS/TEST-REPO-openstack-resource-controller:merge-bot-main --update-go-modules --run-make  --bot-name "shiftstack-merge-bot" --bot-email "shiftstack-merge-bot@redhat.com"   --github-app-key ~/secrets/merge-bot/dlaw_github_private_app_key/app-dlaw.2026-02-18.private-key.pem   --github-cloner-key ~/secrets/merge-bot/dlaw_github_cloner_private_key/dlaw-cloner.2026-02-06.private-key.pem 
```