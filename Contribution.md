## Directories

- **Firefox CSS**: `/chrome` 
- **TST CSS**: `/treestyletab`
- **webapp**: `/app`. 

You can find more details on how to run the webapp locally in [/app/README.md](https://github.com/akshat46/FlyingFox/blob/master/app/README.md). 

## Branches

**Any and all pull requests should be made to the `dev` branch.** 

- **master**: all new releases are through this branch. No pull requests are accepted on this except for cumulative ones through `dev`. Every pull request merged on this will push a new release([see release.yml for more details](https://github.com/akshat46/FlyingFox/blob/master/.github/workflows/release.yml)). 
- **dev**: Pull requests should be made on this branch. It gets all the new updates until there are enough to push a release. This branch is also the source for the webapp(and not master so that the webapp doesn't have to wait for releases to get updates).  