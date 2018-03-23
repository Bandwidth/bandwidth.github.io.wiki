## book.json

Similar to NPM's package.json, the configuration for the docs are managed through the file `book.json` at the root level.

Standard structure includes two major objects `plugins` and `pluginsConfig`. The `plugins` object contains the various plugins that are installed to be used during the `gitbook install` phase. The `pluginsConfig` contains the various bits and pieces of information that controls how the `plugins` should behave.

### Example Book.json

```json
{
  "plugins": [
    "theme-bandwidth@1.9.3",
    "header",
    "sharing",
    "custom-jquery-postprocessing",
    "bandwidth-toggle-chapters",
    "custom-favicon",
    "gtm",
    "-hightlight",
    "-fontsettings",
    "bandwidth-highlight",
    "bandwidth-fonts",
    "usabilla",
    "include-html@0.2.0",
    "codetabs"
  ],
  "pluginsConfig": {
    "customJquery": {
      "js": "js\/custom.js"
    },
    "favicon": "favicon\/favicon.ico",
    "fontsettings": {
      "family": "sans",
      "size": 2,
      "theme": "white"
    },
    "gtm": {
      "token": "GTM-P2JT7Z",
      "virtualPageViews": true
    },
    "layout": {
      "headerPath": "layouts\/header.html"
    },
    "sharing": {
      "all": [
        "facebook",
        "google",
        "twitter",
        "weibo",
        "instapaper"
      ],
      "facebook": false,
      "google": false,
      "instapaper": false,
      "twitter": false,
      "vk": false,
      "weibo": false
    },
    "theme-bandwidth": {
      "languages": [
        {
          "default": true,
          "lang": "js",
          "name": "Js"
        },
        {
          "lang": "csharp",
          "name": "C#"
        },
        {
          "lang": "ruby",
          "name": "ruby"
        },
        {
          "lang": "bash",
          "name": "cURL"
        }
      ]
    },
    "usabilla": {
      "usabillaId": "c590d7d0e7ac"
    }
  }
}

```

## Summary.md

The `SUMMARY.md` File builds the left field table of contents.  Specifically it creates and links all the various markdown files together when converting to HTML.  **In order for a markdown file to be converted to HTML it must be linked within the summary file**

### Sample Summary.md

```markdown
# Summary

## Overview
* [Home](README.md)
* [Pricing](pricing.md)
* [About](about.md)
* [GitHub](http://github.com/Bandwidth)

```

## Plugins

The Bandwidth doc site relies on a few custom plugins. Most of which are stored under [github.com/dtolb](https://github.com/dtolb?utf8=%E2%9C%93&tab=repositories&q=gitbook&type=&language=).  These were usually slightly tweaked from another plugin to meet our specific needs.  There are, however, a few plugins that make little to no sense and are _very_ specific to building the Bandwidth documentation.

### custom-jquery-postprocessing

Probably the hacky-est plugin ever written for gitbook.  Located at [https://github.com/dtolb/gitbook-plugin-customJquery](https://github.com/dtolb/gitbook-plugin-customJquery). This takes advantage of the `finish` hook in the [gitbook build process](https://toolchain.gitbook.com/plugins/hooks.html) to manipulate the final rendered HTML with, well, custom jquery.  It was originally written as a way to intercept the `POST`, `GET`, `PUT`, etc... in the SUMMARY file to add a class like `<code class="post">POST</code>` so the CSS can style it better. (see the [messages example](http://dev.bandwidth.com/ap-docs/methods/messages/messages.html)).

The plugin looks for a file located specified in the `customJquery.js` portion of the `pluginsConfig` portion of the `book.json`.

```json
"customJquery": {
  "js": "js/custom.js"
},
```

It is expected that the file specified will export a function accepting the jquery library `$` as it's only parameter.  The final line of the exported function **should always be**: `return $.html();` which re-renders the page to HTML to be served.

It has since become the default place to throw small tweaks instead of writing out a new plugin.  We use this plugin to hide/show some elements in different pages.  The best way to approach this would be to look at some of the custom.js files:

* [ap-docs](https://github.com/Bandwidth/ap-docs/blob/master/js/custom.js)
* [dev.bw](https://github.com/Bandwidth/bandwidth.github.io/blob/gitbook/js/custom.js)
* [v2-messaging](https://github.com/Bandwidth/v2-messaging/blob/master/js/custom.js)
* [iris-docs](https://github.com/Bandwidth/docs/blob/master/js/custom.js)

There are some common patterns across each file, but they are somewhat unique to each site.

#### Style HTTP Verbs

This finds the HTTP verbs within the 'summary' and wraps them with the class. In order for this to work properly: in the `SUMMARY` the link should be something like `[POST /messages](methods/messages/post.md)` with the `POST` having a space afterwards.

```js
$('li.chapter').each(function (i, elem) {
  var li = $(elem);
  if (li.text().indexOf('GET') > 0) {
    var newTxt = li.children().first().html().replace("GET", "<code class=\"get\">GET </code>");
    li.children().first().html(newTxt);
  }
  else if (li.text().indexOf('POST') > 0) {
    var newTxt = li.children().first().html().replace("POST", "<code class=\"post\">POST</code>");
    li.children().first().html(newTxt);
  }
  else if (li.text().indexOf('DELETE') > 0) {
    var newTxt = li.children().first().html().replace("DELETE", "<code class=\"delete\">DEL </code>");
    li.children().first().html(newTxt);
  }
  else if (li.text().indexOf('PUT') > 0) {
    var newTxt = li.children().first().html().replace("PUT", "<code class=\"put\">PUT </code>");
    li.children().first().html(newTxt);
  }
  else if (li.text().indexOf('PATCH') > 0) {
    var newTxt = li.children().first().html().replace("PATCH", "<code class=\"patch\">PAT </code>");
    li.children().first().html(newTxt);
  }
});
```

### Adding `#top` to specific pages

As a workaround for some `extendedMethod` pages (ones that have alternate between double column and triple column layouts), the `#top` is added to the URL to make the site pre-scroll just a tiny bit to display the page better. It's also very useful when scrolling and clicking _within_ the page to enqueue the `#top` into the `back`->`forward` buffer of the browser.

```js
var helperPages = [
  'uisetup.html',
  'apisetup.html',
  'orderingSummary.html',
  'disconnectSummary.html',
  'restAPI.html',
  'manageLocations.html',
  'portingPhoneNumbers.html',
  'managingLineFeatures.html',
  'reporting.html'
];



$('li.chapter a').each(function(i, elem) {
  var a = $(elem);
  var link = a.attr("href");
  helperPages.forEach(page => {
    if(link.endsWith(page)) {
      a.attr("href", link+'#top');
    }
  });
});
```

### Replacing the title to remove `gitbook`

By default, gitbook places its own name in the title of the page. We wanted to remove that.

```js
var title = $('title').text();


if(title.indexOf(' · GitBook')  > 0) {
  var newTitle = title.replace(' · GitBook', '');
  $('title').text(newTitle);
}
```

### Forcing links to open in same tab

Since the entire suite of the Bandwidth documentation is managed in multiple different sites (really exploiting the way github pages operates), some links that _should_ open in the same tab, are opened in a new tab by default.  In order to prevent the `target` attribute from working, we remove that attribute from links that **shouldn't** open in new tabs.

```js
$('ul.summary a:contains(Full API Reference),ul.summary a:contains(BXML Reference),ul.summary a:contains(Messaging v2 Reference),ul.summary a:contains(Phone Numbers Reference) ').removeAttr('target');
```

