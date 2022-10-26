# Do I Need To Convert My Integration?
Short and simple:
 
If you are using Publisher and you are not utilizing a reverse proxy, then the answer is yes you need to convert.

If you are not sure, there is a very simple 2-step test to see if you need to convert your integration.

### Step 1 - See if you use the `d` query parameter
If your integration loads the Publisher editor in an `<iframe>` and the `src` of the `<iframe>` has a **d=example.com** in the URL then it is very likely you will need to convert your integration from using `editorObject` to `PublisherInterface`.

Keep in mind that *example.com* is just an example, the domain will be your websites domain.

Example:
```html
<body>
    <iframe id="editor-iframe" style="width:1200px; height:800px"
        src="https://example.chili-publish.online/example/editor_html.aspx?doc=3d178228-a9b9-49d0-90d9-c1c8f8b67f05&apiKey=Sczs1ruhiZcaFiqg0G07gMFMq07X+S==&d=example.com"></iframe>
</body>
```
<br/>

The **d=example.com** may not always be at the end of the URL, it could be near the beginning of the query parameters or somewhere in the middle.

Like so:
```
https://example.chili-publish.online/example/editor_html.aspx?d=example.com&doc=3d178228-a9b9-49d0-90d9-c1c8f8b67f05&apiKey=Sczs1ruhiZcaFiqg0G07gMFMq07X+S==
```

### Step 2 - Confirm with integration team if `document.domain` is set
If the JavaScript for your integration is setting `document.domain` to the same domain as **d=** in the editor URL then it is almost certain you will need to convert your integration from using `editorObject` to `PublisherInterface`.

Example
```javascript
document.domain = "example.com";
```

## Results
After both steps, if you want to be extra sure, you can modify your integration to remove the *d=* from your editor URL and comment out the setting of `document.domain`. After doing these two things, the JavaScript communication between your integration and Publisher should no longer work.

Do no confused, the editor will still load, but any custom workflow, UX, or UI you have that relies on Publisher's JavaScript API will cease to function. If this happens, then you must convert over to `PublisherInterface`.

To convert over please read:
* [wiki](https://github.com/chili-publish/publisher-interface/wiki)
* [Moving-to-Publisher-Interface](https://github.com/chili-publish/publisher-interface/wiki/Moving-to-Publisher-Interface)

# FAQ

## Still not sure?
Create a [support ticket](https://mysupport.chili-publish.com/) and one of agents will be able help out. Keep in mind that they will need access to your integration to know if an switch to `PublisherConnector` is needed.

## What if my answer is "yes, I need to switch"?
Then check out our [wiki](https://github.com/chili-publish/publisher-interface/wiki). Specifically this page: [Moving-to-Publisher-Interface](https://github.com/chili-publish/publisher-interface/wiki/Moving-to-Publisher-Interface)

## Can we delay the date of January 2023?
No, the date is set by Google, not CHILI.
