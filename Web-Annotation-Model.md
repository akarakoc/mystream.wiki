web annotation model

Definition:

Web annontation model is a way that provides a standard description model to enable annontations to be shared between systems. To do this, the model uses a structured pre-defined serialized model that includes key objects.

General Properties:

Annotatios are enabled by relations of systems as rooted and directed graphs. The main parts of the resource are bodies and targets. There must be at least one or more targets, on the contraty there may be no body. The body includes the resources which are related to the target. Bodies and targets may have their own properties. They may be spesific segment of the resource, styled, at a spesific state or combination of them to play a spesific role.

Model 

| Term | Type | Description |
| ------------- | ------------- | ------------- |
| @context | Property |	The context that determines the meaning of the JSON as an Annotation. The Annotation must have 1 or more @context values and http://www.w3.org/ns/anno.jsonld must be one of them. If there is only one value, then it must be provided as a string. |
| id |	Property |	The identity of the Annotation. An Annotation must have exactly 1 IRI that identifies it. |
| type | Relationship |	The type of the Annotation. An Annotation must have 1 or more types, and the Annotation class must be one of them. |
| Annotation | Class |	The class for Web Annotations. The Annotation class must be associated with an Annotation using type. |
| body | Relationship |	The relationship between an Annotation and its Body. There should be 1 or more body relationships associated with an Annotation but there may be 0. |
| target | Relationship |The relationship between an Annotation and its Target. There must be 1 or more target relationships associated with an Annotation. |
| ------------- | ------------- | ------------- |