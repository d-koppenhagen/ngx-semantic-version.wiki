<details>
<summary id="changelog-links-incorrect">
<b>Why are the links in my <code>CHANGELOG.md</code> file not generated correctly?</b>
</summary>
<p>This issue can appear if you don't have the either the `repository` or the `bugs` field configured in your `package.json` file.
Check out <a href="https://github.com/conventional-changelog/conventional-changelog-config-spec/tree/master/versions/2.1.0#repository">conventional-changelog-config-spec (v2.1.0)</a> as well as <a href="https://docs.npmjs.com/files/package.json#repository">the NPM reference for this fields</a> for further information.</p>
</details>

<details>
<summary id="preprelease">
<b>How can a create a pre-release?</b>
</summary>
<p>
You can use one of the following commands:
<pre><code>
npm run release -- --first-release    # create the initial release and create the `CHANGELOG.md`
npm run release -- --prerelease       # create a pre-release instead of a regular one
npm run release -- --prerelease alpha # cut a new alpha release version
</code></pre>
</p>
</details> 