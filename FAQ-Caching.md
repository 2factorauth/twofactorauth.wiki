
As the [2FA Directory](https://2fa.directory) contains a lot of logos, we use edge server caching and client-side caching so that your browser spends less time loading.

### TL;DR

Our CDN stores website entries for up to 7 days and icons for around 1 month.
This means that changes to existing websites listed on the 2FA Directory may not appear on the website for said duration.
New sites should appear nearly instantly on the 2FA Directory.

### What is Edge Server Caching?

Imagine you're at a library and frequently read the same popular book. To save time, the librarian decides to keep a copy of that book on a special shelf near you. This way, you don't have to walk to the main bookshelves whenever you want to read it.

Similarly, 2FA Directory uses edge server caching to store all images closer to you, our users. These caches are periodically revalidated against the source material to detect image changes. We've found that revalidating each image once every month makes for the best user experience. However, if an image gets updated, it might take up to a month before the edge server closest to you notices the change and begins serving the newer version to you.

Caching and cache revalidation are done automatically using Cloudflare's Content Delivery Network (CDN), but we can manually force all edge servers to revalidate a particular image if requested.

### What is Client Side Caching?

Like with [Edge Server Caching](#what-is-edge-server-caching), your browser can also store images on your computer so that you don't need to re-download them whenever you visit a website. If your browser has this feature turned on, every logo you view on the 2FA Directory gets stored in your browser for up to two months. You can force your browser to bypass the client cache by executing a "force-reload" of the page. The exact way to do this differs depending on your browser and operating system.