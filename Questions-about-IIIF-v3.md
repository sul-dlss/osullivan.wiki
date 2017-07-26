### Regarding v3
#### Service
1.  `service`: MUST it have `id`?  And if so, is it `@id` or `id`, or does that depend on the service? And does `(@)id` always need to be a URI that can be dereferenced?

2.  `service`: MUST it have `@context`?  For example:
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

   Also, does it deserve its own heading somewhere, even though it's not a "Resource"?  

3.  There is an example in the spec doc that includes a `height` attribute ... but that is verboten for Service, no?  (search on "book1-page2")


#### Manifest
1.  `manifest`: MUST it have `items`?  MUST each item be a `Sequence` ? can it be empty?

2.  `manifest`: did legal `viewingHint` lose the `none` value for `manifest` in v3?

#### Sequence
1.  `sequence`: MUST have `items`?  (can it be empty?)

#### Canvas
1.  `canvas`: does it still use `content`?

2.  It's not clear to me if height + width and/or duration must *always* be supplied.  We have .txt files in our manifests ... how should they be included, if not in a canvas?

3.  for 3d objects, a Canvas could have a `depth`

#### Annotation
1.  `id` - MUST it be a URI?
2. `target` - must it be an URI, in the context of IIIF?  "Although it seems redundant, when there is an annotation, the URI of the canvas must be repeated in the target field of the Annotation."  Or, must one of the targets be a URI?  (can there be multiple targets?
3. `target` and `body` are not really described anywhere in the spec doc ... but they seem to be the JSON properties used ... 

#### Properties

##### Descriptive Properties
1. `label` - must be an Array as it is sometimes multi-valued?
2. `metadata` - must be an Array with entries as Hashes?  Each Hash entry MUST have (only?) `label` and `value` keys, with their values to be JSON objects?
3. `description` - must be an Array as it can be multi-valued??
4. `thumbnail` - must be an Array?  each item in the array must be a JSON object with at least an id and type property?

##### Rights and Licensing Properties
1. `attribution` - must be an Array as it can be multi-valued?
2.  `rights` - must be an Array as it can be multi-valued? The text and the example don't match.  http://prezi3.iiif.io/api/presentation/3.0/#rights:  

      ```The value must be an array of strings, each being a URI.```  
      vs.  
      ```{"rights": [{"id": "http://example.org/rights/copyright.html", "format": "text/html"}]}```
3. `logo` - must be an Array?

##### Technical Properties
1. `id`: must be a String as it may not be multivalued?
2. `type`: must be a String as it may not be multivalued?
3. `format`: must be a String as it may not be multivalued?
4. `duration` - clarify that it MUST be given in seconds as a non-negative floating point number.

##### Linking Properties
0. values: must it be an Array of Hashes?  For each entry, which properties are required for each value?  (`id`? `format`?) Are additional properties allowed?  When does `id` need to be a URI?  When does `id` need to be http(s)?  When does it need to be dereferencable?

1. `rendering`: ```A label and the format of the rendering resource must be supplied``` - the shown example is

      ```json{"rendering": [{"id": "https://example.org/1.pdf", "format": "application/pdf"}]}```

      which doesn't have `label`.   Or does that sentence mean when you dereference the `id`, then you will see a `label` and a `format`?
2. `seeAlso` - example says `rendering` and doesn't have `profile`, which is a SHOULD have
3. `startCanvas` - MUST be a string that is an id that MUST be http(s) URI? id MUST dereference to a Canvas?  May that Canvas be embedded here, and if so, must it have an id?
4. `contentAnnotations` - MUST be a string that is an id that MUST be http(s) URI? id MUST dereference to a AnnotaitonCollection?  May that AnnotationCollection be embedded here, and if so, must it have an id?

##### Paging Properties
0. replace `layer` and `annotation list` with ... `AnnotationCollection`?  (also note Capitalization conventions?)
1. `first`, `last`, `next`, `prev` - must be single value, the value MUST be a hash containing `id`, `id` value must be a URI starting http(s)?  Also, the below is contradictory: 
      ```The page resource should be referenced by just its URI (from id) but may also have more information associated with it as an object```
      perhaps it should read more like
      ```The page resource should be available from its URI (as `id`) but may also have more information associated with it as an object```

##### Structural Properties
0. Please provide some guidance.  What are `structures`?  Has `content` been replaced by `items` in all classes?


### Regarding the V3 Specification Document

1.  clarify the MUST and SHOULD properties of Annotation (and EACH of the other resource types (service, manifest, annotationpage, etc);  allowable values, etc.  (the way the document is structured, it's difficult to figure out how to validate resource types)

