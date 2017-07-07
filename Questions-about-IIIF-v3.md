1.  clarify the MUST and SHOULD properties of Annotation (and EACH of the other resource types (service, manifest, annotationpage, etc);  allowable values, etc.  (the way the document is structured, it's difficult to figure out how to validate resource types)
2.  if `rights` is supposed to be an array of URI strings then why does it show format in the example?  The text and the example don't match.  http://prezi3.iiif.io/api/presentation/3.0/#rights:  

      ```The value must be an array of strings, each being a URI.```  
      vs.  
      ```{"rights": [{"id": "http://example.org/rights/copyright.html", "format": "text/html"}]}```

3.  `service`: MUST it have `id`?  And if so, is it `@id` or `id`, or does that depend on the service? And does `(@)id` always need to be a URI that can be dereferenced?

4.  `service`: MUST it have `@context`?  For example:
      ```ruby
    IIIF::V3::Presentation::Service.new(
      'id' => "http://example.com/auth/iiif",
      'profile' => 'http://iiif.io/api/auth/1/login',
      'label' => 'Stanford-affiliated? Login to view',
      'service' => [{
        'id' => "http://example.com/image/iiif/token",
        'profile' => 'http://iiif.io/api/auth/1/token'
      }]
    )```

5.  `manifest`: MUST it have `items`?  MUST each item be a `Sequence` ?

6.  `manifest`: did legal `viewingHint` lose the `none` value for `manifest` in v3?

7.  `rendering`: ```A label and the format of the rendering resource must be supplied``` - the shown example is

      ```json{"rendering": [{"id": "https://example.org/1.pdf", "format": "application/pdf"}]}```

      which doesn't have `label`.   Or does that sentence mean when you dereference the `id`, then you will see a `label` and a `format`?

8.  `rendering` - ```A link to an external resource ... ``` - does this imply that `id` is a required property and it should be a dereferencable URI?  Also, must it be an Array?  Must each value be a JSON hash?

8.  `duration` - clarify that it MUST be given in seconds as a non-negative floating point number.

9.  `seeAlso` - example says `rendering` and doesn't have `profile`, which is a SHOULD have

10. `seeAlso` - does ```A link to a machine readable document ...``` imply that `id` is a required property and it should be a dereferencable URI?  Must it be an Array?  Must each value be a JSON hash?

11. `within` - does ```A link to a resource``` imply that `id` is a required property and it should be a dereferencable URI?  What properties are required?   The example shows the value as an Array ... must it always be an Array, or is it sometimes the Hash for a single resource?

12. `thumbnail` - must be an Array?  each item in the array must be a JSON object with at least an id and type property?

13. `description` - must be an Array? each item in the array must be a JSON object?

14. `attribution` - must be an Array?  etc.

15. `label` - must be an Array as it is sometimes multi-valued?