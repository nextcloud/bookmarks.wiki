0. Pass Acceptance tests: https://github.com/nextcloud/bookmarks/wiki/Acceptance-testing
1. Assemble CHANGELOG and determine new version number
2. Bump version of
    * package.json
    * info.xml
    * Makefile
3. run `make clean && make && make appstore occ=/path/to/nextcloud/occ`
4. Commit and tag changes as `vx.x.x`
5. `git push && git push --tags`
6. Wait for CI to pass
7. Merge master into `stable`: `git checkout stable && git merge master`
8. Create Release on github and upload build
9. Submit release on apps.nextcloud.com