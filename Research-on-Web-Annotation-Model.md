### Definition:

Web annotation model is a way that provides a standard description model to enable annotations to be shared between systems. To do this, the model uses a structured pre-defined serialized model that includes key objects.

### General Properties:

Annotations are enabled by relations of systems as rooted and directed graphs. The main parts of the resource are bodies and targets. There must be at least one or more targets, on the contrary there may not be a body. The body includes the resources which are related to the target. Bodies and targets may have their own properties. They may be specific segment of the resource, styled, at a specific state or combination of them to play a specific role.

### Model:

A model can consisting of multiple types. There are 9 different types in the context of the model.

| **Type** | **Description** |
| ------------- | ------------- |
| **IRI** | IRI is an extended version of URI which allows to use unicode whereas URI's use context as a subset of ASCII characters. |
| **Resource** | The item which is represented by an IRI. |
| **Web Resource** | The specific resource which is represented by an IRI according to webarch. |
| **External Web Source** | The specific resources that are not part of annotation itself but refer the address of an item |
| **Property** | Property is a feature of a resource which is particularly a datatype. |
| **Relationship** | A relationship implies the type of relation to distinguish the features. |
| **Class** | Classes define the classes of the resources as IRI. |
| **Type** | Types associate an Instance of a class to the Class it belongs to. |
| **Instance** | An element of a group of Resources represented by a particular Class. |

### Example Model:
| Term | Type | Description |
| ------------- | ------------- | ------------- |
| @context | Property |	The context that determines the meaning of the JSON as an Annotation. The Annotation must have 1 or more @context values and http://www.w3.org/ns/anno.jsonld must be one of them. If there is only one value, then it must be provided as a string. |
| id |	Property |	The identity of the Annotation. An Annotation must have exactly 1 IRI that identifies it. |
| type | Relationship |	The type of the Annotation. An Annotation must have 1 or more types, and the Annotation class must be one of them. |
| Annotation | Class |	The class for Web Annotations. The Annotation class must be associated with an Annotation using type. |
| body | Relationship |	The relationship between an Annotation and its Body. There should be 1 or more body relationships associated with an Annotation but there may be 0. |
| target | Relationship |The relationship between an Annotation and its Target. There must be 1 or more target relationships associated with an Annotation. |


### Example:

<pre><code>
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno2",
  "type": "Annotation",
  "body": {
    "id": "http://example.org/analysis1.mp3",
    "format": "audio/mpeg",
    "language": "fr"
  },
  "target": {
    "id": "http://example.gov/patent1.pdf",
    "format": "application/pdf",
    "language": ["en", "ar"],
    "textDirection": "ltr",
    "processingLanguage": "en"
  }
}
</code></pre>

### References and Links:

1. [W3C Web Annotation Model Publication](https://www.w3.org/TR/annotation-model/)<br/>
2. [Sample Use Cases are published by W3C](https://w3c.github.io/dpub-annotation/)
