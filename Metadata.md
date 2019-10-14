
[Metadata Standards](https://en.wikipedia.org/wiki/Metadata_standard) formalise the encoding of machine readable information.

The three starts on the web are RDFa, Microdata, JSON-LD. [Wikipedia has overview of Microdata](https://en.wikipedia.org/wiki/Microdata_(HTML))

Google has overview of ["structured data"](https://developers.google.com/search/docs/guides/intro-structured-data)
And [recommendations](https://developers.google.com/search/docs/guides/prototype.html) for writing pages.
and an [example gallery](https://developers.google.com/search/docs/guides/search-gallery)

Google has also published [structured data guidelines](https://developers.google.com/search/docs/guides/sd-policies)

Many things can be formalised and made machine readable FTW.

Google recommends JSON-LD, but it is pure data. Must we parse and create / graft DOM fragment? RDFa and microdata are annotations to the page which are both palpable [!!!!LINK TO SPEC!!!!] and machin

schema.org has a [postal address](https://schema.org/PostalAddress) metadata, here is example #1 encoded in RDFa with only the postal address part:

```
<div property="address"
     typeof="PostalAddress">
      <span property="streetAddress">7 S. Broadway</span>
      <span property="addressLocality">Denver</span>
      <span property="addressRegion">CO</span>
      <span property="postalCode">80209</span>
</div>
```

https://www.ionos.com/digitalguide/websites/website-creation/tutorial-microdata-markup-with-schemaorg/

https://schema.org/docs/gs.html