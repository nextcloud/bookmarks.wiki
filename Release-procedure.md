1. Assemble CHANGELOG and determine new version number
2. Bump version of
    * package.json
    * info.xml
    * service-worker.js
    * Makefile
3. run `make && make appstore`
4. Commit and tag changes as `vx.x.x`
5. `git push && git push --tags`
7. Merge master into `stable`: `git checkout stable && git merge master`
6. Create Release on github and upload build
7. Submit release on apps.nextcloud.com