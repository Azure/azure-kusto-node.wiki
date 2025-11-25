# Dev and Release

## Dev Env

1. Download Node v20 or higher 
1. Use the NPM version in the referenced in repo (currenly 9.9.0) `npm install -g npm@9.9.0`
1. Run `npm i` if not run in the past

## Publish

### First Time
1. `npm install -g lerna`

### Each Time 

1. Create a branch for version bump `user/you/vX.Y.Z`.
1. Update CHANGELOG.md
1. Update version.ts
1. Commit the changes and push to upstream
1. run `npm run build`
1. run `lerna -version <new version>`
1. push the branch to upstream
1. Check the outcome in _npm.org_
1. Create and complete the bump PR