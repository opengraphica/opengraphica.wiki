Additional information may be passed to opengraphica.com in the URL, for configuring various editor settings. This information is passed as query/search parameters in the URL.

## Specify the Default Language

OpenGraphica automatically sets the default language to what the web browser report's as the user's primary language. This language may be overwritten from the URL.

```
https://opengraphica.com/?lang=en
```

The value of the the "lang" query parameter is the [Set 1 column of the ISO 639 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes).

## Load an Image from URL

You may load images from other websites by specifying the image URL. For example, OpenGraphica's logo can be fetched from the URL `https://opengraphica.com/images/logo-full-dark.svg`. To load this into OpenGraphica for editing, pass it as the `image` query param:

```
https://opengraphica.com/?image=https://opengraphica.com/images/logo-full-dark.svg
```

The website that hosts the image you want to load must implement [CORS headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), or this will fail.

## Save the Image to Your Server

As described in the [JavaScript API](JavaScript-API), you may implement your own save function. A pre-defined version of this can be configured by passing the `saveTo` query param in the URL. This URL that you configure will receive a POST request with the image binary in the POST body whenever the user clicks the "save" button.

Assuming your POSt API is hosted on a URL like `https://example.com/my-api/`, this looks like:

```
https://opengraphica.com/?saveTo=https://example.com/my-api/
```

Your API must implement [CORS headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), or this will fail.
