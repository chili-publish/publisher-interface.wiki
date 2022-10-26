# What is happening?
In January 2023, all CHILI integrations that utilize a subdomain trick and our JavaScript API will no longer function in Chrome. Eventually, this will be true of all Chromium browsers such as Edge, Opera, Brave, etc.

It is very important that you review your integration to confirm if you need to resolve this issue. Failure to do so could lead to unwanted loss of behavior in 2023. 

# Do I Need To Convert My Integration?
Short and simple:
* If your integration of Publisher uses an `<iframe>`, our JavaScript API, and you are not utilizing a reverse proxy, then the answer is yes you need to convert.

<br/>

If you are not sure, there is a very simple 2-step test to see if you need to convert your integration. These steps should be taken in your integration not in the BackOffice.

### Step 1 - See if you use the `d` query parameter
If your integration loads the Publisher editor in an `<iframe>` and the `src` of the `<iframe>` has a **d=example.com** in the URL then it is very likely you will need to convert your integration from using `editorObject` to `PublisherInterface`.

Keep in mind that *example.com* is just an example, the domain in reality will be your websites domain.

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

If your Publisher editor is loaded in the `<iframe>` with this **d=** query parameter, then it is very likely you will need to convert to our Publisher Interface library.

### Step 2 - Confirm with integration team if `document.domain` is set
If the JavaScript for your integration is setting `document.domain` to the same domain as with **d=** in the editor URL then it is almost certain you will need to convert your integration from using `editorObject` to `PublisherInterface`.

Example:
```javascript
document.domain = "example.com";
```

If this exist in your JavaScript, and you are using *d=*, then it is very likely you will need to convert to our Publisher Interface library.

## Results
After both steps, if you want to be extra sure, I suggest modifying your integration to remove the *d=* from your editor URL. After that is removed, the JavaScript communication between your integration and Publisher should no longer work. If that is the case, then you need to convert to our Publisher Interface library.

Keep in mind we are talking about custom JavaScript. Do not get confused, the editor will still load, but any custom workflow, UX, or UI you have that relies on Publisher's JavaScript API will cease to function. If this happens, then you must convert over to `PublisherInterface`.

To convert over please read:
* [wiki](https://github.com/chili-publish/publisher-interface/wiki)
* [Moving-to-Publisher-Interface](https://github.com/chili-publish/publisher-interface/wiki/Moving-to-Publisher-Interface)

# FAQ

## What if I am still not sure?
Create a [support ticket](https://mysupport.chili-publish.com/) and one of our Client Success Engineers will help out. Keep in mind that the Client Success Engineer will need access to your integration to know if a switch to `PublisherConnector` is needed. This can be done via screen share or via a demo account if your integration is not publicly accessible.

## What if my answer to the above two steps is "yes, I need to switch"?
Then check out our [wiki](https://github.com/chili-publish/publisher-interface/wiki). Specifically this page: [Moving-to-Publisher-Interface](https://github.com/chili-publish/publisher-interface/wiki/Moving-to-Publisher-Interface)

## Will this switch require development work?
Yes, it will require development work. The Publisher Interface library is as close to the same as using `editorObject` as possible. However, due to the underline methodology provide by browsers, we had to make a major change in the workflow.

You can read more about it here: [Moving-to-Publisher-Interface](https://github.com/chili-publish/publisher-interface/wiki/Moving-to-Publisher-Interface)

## Why can we not just keep the same integration trick?
The answer is simple, the subdomain trick that many Publisher integrations relied on to avoid JavaScript being blocked by browser's same-origin policy is going to stop working in all Chrome browsers in January 2023.

You can read more about why here: [Why I Cannot Use editorObject](https://github.com/chili-publish/publisher-interface/wiki/Why-I-Cannot-Use-editorObject)

## Can I use a reverse proxy to avoid development work?
Yes, you can use a reverse proxy to avoid development work. Reverse proxies work by using an external server to make it look like URLs from another website are actually from the same domain. With this, you can avoid the [same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) that blocks JavaScript to an `<iframe>`. 

However, CHILI publish and the Client Success team will not provide support in setting up, managing, and maintaining a reverse proxy. Using reverse proxies increase the complexity of your integration as all requests to CHILI will be ran through your proxy server. This means that any API issues, including performance, will need to be investigated at the proxy level by your team.

The CHILI publish team will always compare any issues to using Publisher directly, and it will be up to your team to investigate any issues with the reverse proxy.

We strongly suggest not using a reverse proxy, as you are just shifting resources from development to IT. In addition, while the conversion to using our Publisher Interface library is a one time switch, the use of reverse proxy is a long term commitment.

## Can we delay the date of January 2023?
No, the date is set by Google, not CHILI publisher. There is nothing we can do to push the date back.

## What is the exact day in January 2023?
We do not know that, and any prediction from Google will most likely change. In addition, the updates to Chrome will be rolling out in waves. This means that some users may get an update at the beginning of January and others multiple weeks after. You may also have users who do not upgrade their

## What happens if my integration does not switch to Publisher Interface?
Some time in or after January 2023, you or your clients will no longer be able to use any custom UI, UX, or workflows that rely on Publisher's JavaScript API. This is because Chrome browsers that have been updated will no longer be able to access the `editorObject`.

You can read more about why here: [Why I Cannot Use editorObject](https://github.com/chili-publish/publisher-interface/wiki/Why-I-Cannot-Use-editorObject)