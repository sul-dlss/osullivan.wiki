1.  clarify the MUST and SHOULD properties of Annotation (and EACH of the other resource types (service, manifest, annotationpage, etc);  allowable values, etc.  (the way the document is structured, it's difficult to figure out how to validate resource types)
2.  if `rights` is supposed to be an array of URI strings then why does it show format in the example?  The text and the example don't match.  http://prezi3.iiif.io/api/presentation/3.0/#rights:  

      ```The value must be an array of strings, each being a URI.```  
      vs.  
      ```{"rights": [{"id": "http://example.org/rights/copyright.html", "format": "text/html"}]}```

3.  `service`: is `id` required?  And if so, is it `@id` or `id`, or does that depend on the service?
