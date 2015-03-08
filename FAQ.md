
## I want to add a site using two factor authentication to the list
Great! Here's a guide on how to do that.

1. First, fork this project and clone your fork to your computer.
2. Decide the category for the site. If nothing fits, choose `other`.
3. Go to _data/<category>.yml and add add your site like this:
```
websites:
[...]
 - name: <site name>
 - url: <site link>
 - img: <site name .png> (We'll go back to this later)
 - tfa: Yes
 - hardware: Yes (If hardware authentication is available)
 - sms: Yes (If SMS authentication is available)
 - software: Yes (If software based authentication is available)
 - phone: Yes (If phone call based authentication is available)
 - doc: <documentation link>

[...]
```
If you're unsure what categories to use, read [Categories](#categories)

4. Now choose an appropriate logo for the site.
Logos are obligatory and should be __EXACTLY__ 32 x 32 pixels. If you can't find any with those dimensions then we recommend you downscale a bigger image.  
When you're done then put the image in `_img/<category>/` under `<site name>.png`. Make sure it's the same name as defined in the .yml earlier!

5. Use a git client to upload your changes to your fork.
For windows we recommend [GitHub for Windows](https://windows.github.com/) and for mac we recommend [GitHub for Mac](https://mac.github.com/). If you're using Linux (Deblian/Ubuntu) then look at [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04).

6. Everything done? Then do a Pull Request(PR)!
Once everything looks nice it's time to request to add the site. Go to your fork on GitHub and click the little green button in your fork. It looks like this: ![PR button](http://puu.sh/gqTyU/0758b6d3b9.png).

## I want to add a site that's not currently using two factor authentication to the list.  
Sites added to the list that doesn't currently support two factor authentication have to fit our [site criteria](https://github.com/jdavis/twofactorauth/blob/master/CONTRIBUTING.md#site-criteria).  
If you think this site does then go ahead and follow these instructions:

1. First, fork this project and clone your fork to your computer.
2. Decide the category for the site. If nothing fits, choose `other`.
3. Go to _data/<category>.yml and add add your site like this:

```
websites:
[...]
 - name: <site name>
 - url: <site link>
 - img: <site name .png> (We'll go back to this later)
 - tfa: No
 - twitter: <site's twitter handle> (Only if available)

[...]
```
If you're unsure what categories to use, read [Categories](#categories)

If the site currently doesn't support but they are actively working on implementing TFA then add a `status` link.  
It could look like this: `status: https://twitter.com/userify/status/574247002482978816`

4. Now choose an appropriate logo for the site.
Logos are obligatory and should be __EXACTLY__ 32 x 32 pixels. If you can't find any with those dimensions then we recommend you downscale a bigger image.  
When you're done then put the image in `_img/<category>/` under `<site name>.png`. Make sure it's the same name as defined in the .yml earlier!

5. Use a git client to upload your changes to your fork.
For windows we recommend [GitHub for Windows](https://windows.github.com/) and for mac we recommend [GitHub for Mac](https://mac.github.com/). If you're using Linux (Deblian/Ubuntu) then look at [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04).

6. Everything done? Then do a Pull Request(PR)!
Once everything looks nice it's time to request to add the site. Go to your fork on GitHub and click the little green button in your fork. It looks like this: ![PR button](http://puu.sh/gqTyU/0758b6d3b9.png).



## Categories
Here are all the categories with a small description of every one of them.
### Hardware 
Hardware based authentication. Often something like a [security token](https://en.wikipedia.org/wiki/Security_token). 
### Software
Software based authentication. Often something like [Google Authenticator](https://en.wikipedia.org/wiki/Google_Authenticator) or Authy.
### SMS

### Phone
Phone call based authentication. (This is not for Apps purely on a phone, like Google Authenticator](https://en.wikipedia.org/wiki/Google_Authenticator). Those should be under `Software`.)