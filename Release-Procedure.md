### Run unit tests
Start with running unit tests in IE9 (with open developer console), IE10, IE11, Edge, latest Safari, latest Chrome and latest Firefox and make sure all tests pass before the release process is started

For IE 9 the following errors are acceptable:
* `Error: Access is denied.` errors for CORS requests
* `Uncaught error outside test suite: Error: 'io' is undefined (http://my-host:3000/test/loader.js:21)`

Remember to open the developer console (hit `F12`) when running tests in IE9 otherwise you will see a lot of errors like `console is not defined`.

### Create a release branch

The release process involves a couple changes to the repository: updating the version number in package.json and adding a changelog.  In order to make these release-related changes, create a branch in your ol3 clone.  Note that all the examples below use 3.1.0 as the release version (and 3.0.0 as the previous release).  You'll want to use the appropriate version numbers for the release you're working toward.

    git checkout -b release-v3.1.0 master

### Create a changelog

Create a changelog for all merges to master since the previous release (see the note below about a potential [race condition](#race-condition) here).  You'll want to create a log for all changes since the previous release and name the resulting file like the target release.

    ./tasks/changelog.sh v3.0.0.. >> changelog/v3.1.0.md

Edit the resulting changelog file with any summary notes or special upgrade considerations.

You can extract the upgrade considerations from the [`changelog/upgrade-notes.md`](https://github.com/openlayers/ol3/blob/master/changelog/upgrade-notes.md) file, by looking at any upgrade notes since the previous release.

If the [`changelog/upgrade-notes.md`](https://github.com/openlayers/ol3/blob/master/changelog/upgrade-notes.md)
file does not already have a header for the current release, create a header with the version number (e.g. `### v3.1.0`).

Commit your changes:

    git add changelog
    git commit -m 'Changelog for v3.1.0'

### Update `package.json`

Update the version number in `package.json` to reflect the target release.  Create a commit for this change as well.

E.g.
```json
{
  "name": "openlayers",
  "version": "3.1.0"
}
```

    git add package.json
    git commit -m 'Update package version to 3.1.0'

### Update `package.json` for the ol package

Update the beta version number in `package/package.json` to reflect the target release.  Create a commit for this change as well.

E.g.
```json
{
  "name": "ol",
  "version": "3.1.0-beta.1"
}
```

    git add package/package.json
    git commit -m 'Update ol package version to 3.1.0-beta.1'


### Merge the release branch

Create a pull request and merge the release branch.  This allows for any final review of upgrade notes or other parts of the changelog.

### Tag

Tag the release.  In a working copy of the openlayers/ol3 repo:

    # tag the latest from openlayers/master
    git tag -a v3.1.0 -m '3.1.0'

    # push the tag
    git push --tags openlayers

### Publish to npm

Run the `publish.sh` task with the version number as specified in the `package.json` (without the "v" prefix).  The `publish.sh` script makes sure that the tag name and the version in `package.json` for that tag match. This implies you have an npm user account which has the correct permissions.

    ./tasks/publish.sh 3.1.0

### Publish the ol package to npm

Run the make target for creating the package, and publish the package to npm.  This implies you have an npm user account which has the correct permissions.

    make package
    cd build/package
    npm publish

### Update website

You need a local clone of the [openlayers.github.io](https://github.com/openlayers/openlayers.github.io) repo, with the `build` branch checked out.

First of all make sure your `build` branch is up to date.  Note that the deploy step requires that the remote is named `origin`.
 
    git fetch origin
    git merge --ff-only origin/build

Edit the `package.json` page to include the version number for the latest release (e.g. `"version": "3.1.0"`). Commit and push the change:

    # commit the change
    git add package.json
    git commit -m 'Updating for v3.1.0'

    # push to GitHub
    git push origin build

Publish the release artifacts (examples and source) on the website.  In a working copy of the openlayers/openlayers.github.io:

    # update the dependencies
    npm install

    # publish
    treeish=latest npm run deploy

(Note that the `latest` alias above will deploy the version specified in `package.json`.)

If you run into ```Warning: ENFILE: file table overflow``` check out this [Stack Overflow post](http://superuser.com/questions/433746/is-there-a-fix-for-the-too-many-open-files-in-system-error-on-os-x-10-7-1) (or try `sudo launchctl limit maxfiles 2048 unlimited`).

### Create release page and post archive for download

Create an archive from the artifacts created by the `npm run deploy` step above.  This includes the documentation and source.

    treeish=latest npm run zip

Note: we do not rely on the archive created by GitHub because it only contains the source code. Our archive includes the ol builds, the hosted examples, the generated API docs, etc.

Edit the GitHub release page for the tag to include the Markdown from the changelog created above.

Attach the `.zip` archive created above to the release page.

### Github issues

Move all open issues that are in the current milestone to the next one if needed. Close out the milestone and create a milestone for the next release.

### Twitter

Tweet with the openlayers account, something like: "OpenLayers v3.12.0 is out! Thanks to everyone who contributed. https://github.com/openlayers/ol3/releases/tag/v3.1.0"

### Notes

<a name="race-condition"></a>
Note that there is a potential race condition related to creating a changelog before a release is tagged.  This could be avoided by generating the changelog after tagging the release.  However, since we already need to make a change to the repository for the release (updating the version in package.json), the changelog creation step is included with this change for convenience.  There aren't serious consequences associated with missing an entry in the changelog, so this should be an acceptable tradeoff.

### Patch releases

For a patch release, the process is basically the same as for a minor release.  The significant difference is that you want to create a new branch from the minor tag.  For example:

```
git remote update
git checkout -b v3.20.1 origin/v3.20.0
```

Next, you want to cherry pick commits that fix regressions in the minor release.

```
# for each bug fix commit
git cherry-pick <SHA_OF_BUG_FIX_COMMIT>
```

Since the `changelog.sh` relies on merge commits, and there won't be any merge commits between the previous release tag and your patch release branch, you'll need to manually create the changelog.  Copy one of the existing changelogs for a patch release as a starting point.  Link to the pull requests that included the original commits that you cherry picked above.

From this point, you can follow the normal release process ([after the changelog step](https://github.com/openlayers/ol3/wiki/Release-Procedure#update-packagejson)).