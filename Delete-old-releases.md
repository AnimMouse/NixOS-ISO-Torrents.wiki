Run in GitHub Codespaces
```sh
for tag in $(git tag -l "v23.05*"); do gh release delete $tag --cleanup-tag -y; done
```