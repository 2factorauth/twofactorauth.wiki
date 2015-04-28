## So you provide a TFA service? Great!
Many companies do this nowadays and therefor we have setup these criteria:
* Your service must have some kind of public API that developers can use to integrate your service with their.
* Your service must have some kind of original two factor authentication. You can't just use Google Auth or similar.
<br>
Does your service do that? Okay, let's go ahead then and make a PR!
<br>

1. You'll need a logo.
Logos must use the PNG format and be EXACTLY 32x32 pixels.
If your logo isn't 32x32 pixels then we recommend you find one that's bigger and shrink it rather than resizing a smaller logo.
<br><br>
Is your logo bigger than 2KB?
Then you probably need to compress it. You can use (for example) [tinypng](https://tinypng.com/) to compress your image.
<br><br>
When you're done, save the logo somewhere, we'll need it for later.<br><br>
2. Let's write the code!
We use YAML files for storing all sites and providers. 
When you add a provider you need to go to `_data/providers.yml` and find the right spot in the file for your service since all providers should be stored alphabetically.
<br><br>
**Now be really careful when editing the .yml file!**  
The YAML format is sensitive to extra spaces and tabs so try to be as precise as possible.  
We recommend that you look at the other providers stored there to find out how many spaces you should use on each line.
<br><br>
The service should be stored like this:
```
providers:
[...]
    - name: <provider name>
      url: <site link> (If your service supports https then use that instead of http!)
      img: <site name>.png
      sms: Yes (If your service supports SMS based TFA)
      phone: Yes (If your service supports phone call based TFA)
      email: Yes (If your service supports email based TFA)
      hardware: Yes (If your service supports hardware token based TFA)
      software: Yes (If your service supports software based TFA)

```
<br>
All done? Okay then copy everything in the .yml file and paste it on [this yaml parser](http://www.yamllint.com/).
<br>
If you get `Valid YAML!` then go ahead to 3.  
If you get a syntax error then try to correct yourself or get someone to help you
<br><br>
3. Let's add the logo!
Remember that we added `img: ` to the .yml file earlier? Well now we need to add that image!  
Go to `img/providers` and place your logo that you saved earlier.  
Make sure it has the same name as you specified when you added the `img: ` line.  

