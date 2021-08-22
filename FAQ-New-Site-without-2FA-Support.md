## I want to add a site that's not currently using two factor authentication to the list 
A site added to the list that doesn't currently support two factor authentication must fit our [site criteria][criteria].
If you think this site does then go ahead and follow these instructions:

1. First, fork this project and clone your fork to your computer.

2. Select the category keyword(s) for the site from `_data/categories.json`. If nothing fits, choose `other`.

3. Let's assume the domain is `example.com` - you would then create a file `entries/e/example.com.json` like this:
    ```
    {
      "Example Site": {
        "domain": "example.com",
        "url": "https://subdomain.example.com",
        "img": "example.com.png",
        "contact": {
          "twitter": "Example",
          "facebook": "ExampleCom",
          "email": "support@example.com"
        },
        "keywords": [
          "developer",
          "education"
        ],
        "regions": [
          "us",
          "ca",
          "gb"
        ]
      }
    }
    ```
    - If the site supports HTTPS, be sure to use it in their URL, not just HTTP.
    
    - If the site is only used for non-English websites, then the `lang` field of the `contect` block should be lowercase [ISO 639-1] codes. This will change the language used for `twitter` and `facebook` messages only.  It would look like this for Spanish: `"lang": "es"`

    - The `regions` block is optional and may contain country codes according to ISO 3166-2 which specify the
      primary target market(s) for the website. If there is no `regions` tag, the website is considered to be
      available internationally.

4. Now choose an appropriate logo for the site.
We prefer SVG files for the logo. If none is available, please use a PNG file of __EXACTLY__ 32 x 32 pixels.
If you can't find any with those dimensions then we recommend you downscale a larger image.  

Please run the icon through an optimizer like [nano][nano] (for SVGs) or [TinyPNG][tinypng] (for PNGs).
File size must be smaller than 10 kB or 2.5 kB respectively.

When you're done, put the image in `img/e/example.com.svg` or whatever different name you have given as `img`.

5. Use a git client to upload your changes to your fork.
For Windows and Mac, we recommend [GitHub for Desktop][githubdesktop]. If you're using Linux (Debian/Ubuntu) then look at [this tutorial][linuxtutorial].

6. Everything done? Then make a Pull Request(PR)!
Once everything looks nice it's time to request to add the site. Go to your fork on GitHub and click the `New pull request` button. It looks like this:
[[images/newsite_pr.png]]

[criteria]: https://github.com/2factorauth/twofactorauth/blob/master/CONTRIBUTING.md#site-criteria
[tinypng]: https://tinypng.com/
[nano]: https://vecta.io/nano
[githubdesktop]: https://desktop.github.com/
[linuxtutorial]: https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-16-04
[ISO 639-1]: https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes
