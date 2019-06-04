## Benefits
1. [Fast loading and rendering](https://developers.google.com/speed/pagespeed/insights/?url=https%3A%2F%2Fwww.barelyknown.com%2Fposts%2Fgit-branch-name-from-github-issue-name-and-number&tab=desktop)
2. [Share-friendly](https://twitter.com/barelyknown/status/1108488498657415168) (previews look great in Twitter, Facebook, iMessage, etc)
3. [SEO friendly](https://www.google.com/search?&q=Add+trailing+slash+to+AWS+CloudFront+request)
4. Cheap to host ($0.53 per month, all for Route 53)
5. Learn FastBoot!

## Tips and Tricks
- Make sure you understand the [FastBoot](https://ember-fastboot.com/docs/user-guide) user guide (it's straight forward to known _enough_)
- Use [prember](https://github.com/ef4/prember) to render a static version of the site
  - [implement `buildUrls` function in `ember-cli-build.js`](https://github.com/barelyknown/manifesto/blob/master/ember-cli-build.js#L1)
- Load data from the file system or assets
  - [ember-cli-ifa](https://github.com/barelyknown/ember-cli-ifa) to dynamically reference fingerprinted assets
  - [post-loader service example](https://github.com/barelyknown/manifesto/blob/master/app/services/post-loader.js#L1) when data hasn't yet become a fingerprinted asset
- [Wait to hydrate ember routes originally rendered via FastBoot](https://www.barelyknown.com/posts/pattern-for-hydrating-ember-routes-originally-rendered-via-fastboot)
- [Configure ember-cli-deploy](https://github.com/barelyknown/manifesto/blob/master/config/deploy.js) to upload prember-generated `*/index.html` assets also
  - two-step upload of "index" files (use `runOrder`)
- [Add trailing slash to AWS CloudFront request](https://www.barelyknown.com/posts/add-trailing-slash-to-cloudfront-request)