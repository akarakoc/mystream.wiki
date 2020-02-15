# W3C Activity Stream

## Introduction

Activity stream is basically list of activities completed by an individual on a web site. This structure actually is a model that contains detailed information in JSON format.

Activity stream provides a specification for structure to store metadata of activities in a machine processable and human friendly manner. 

Activity Streams 2.0 has new evolved features differently from Activity streams 1.0 and these are : 

1 - Multi-lingual representation of activities
2 - Unification of "verb" and "objectType" to "type"
3 - Removal of activity types and object types that weren't core to social use cases
4 - Introduction of the Link type for richly-described links
5 - Incorporation of audience targeting into the core spec
6 - The generalized "Undo" activity type, so all activities can be undone
7 - Consistent collection and paging representation
8 - Formalizing the namespace of the base vocabulary of object types and activity types
8 - Extensibility framework for other types and properties
9 - Compatibility with JSON-LD

## Serialization 

Activity stream document is a json object whose root value is an Activity Stream Object of any type and whose MIME media type is "application/activity+json".

Activity stream document could be serialized and in case of absent properties, there are two alternative actions : 

1. Null value could be set the property
1. Property could be declared at the option of publisher. 

Serialized activity stream should conform with some standards.

### JSON-LD

This standard forces the serialized activity streams to include at least the normatice JSON-LD @context definition in json document.

Sample context definitions

Context with a string

    {
      "@context": "https://www.w3.org/ns/activitystreams",
      "summary": "A note",
      "type": "Note",
      "content": "My dog has fleas."
    }

Context with an object

    {
      "@context": {
      "@vocab": "https://www.w3.org/ns/activitystreams",
      "ext": "https://canine-extension.example/terms/",
      "@language": "en"
    },
    "summary": "A note",
    "type": "Note",
    "content": "My dog has fleas.",
    "ext:nose": 0,
    "ext:smell": "terrible"
    }

Context with an array

    {
      "@context": [
         "https://www.w3.org/ns/activitystreams",
         {
          "css": "http://www.w3.org/ns/oa#styledBy"
         }
      ],
     "summary": "A note",
     "type": "Note",
     "content": "My dog has fleas.",
     "css": "http://www.csszengarden.com/217/217.css?v=8may2013"
    }

### IRIs and URLs

URL is abstraction for Uniform Resource Locator and is a reference to a web source that specifies its location on a computer network and mechanism for retrieving it. 

IRI is abstraction for Internationalized Resource Identifier and extends the charset permitted by URI ( Uniform Resource Identifier ).

Serialization of these items requires to take 2 considerations into account. 

1. when an IRI that is not also a URI is given for dereferencing, it must be mapped to a URI 
1. when an IRI is serving as an "id" value, it must not be so mapped.

`Relative IRI (and URL) references should not be used within an Activity Streams 2.0 document due to the fact that many JSON parser implementations are not capable of reliably preserving the base context necessary to properly resolve relative references.`

### Date and Times

## Vocabulary Items in Activity Streams 

[Vocabulary Items Content](https://www.w3.org/ns/activitystreams#class-definitions)

### Class Definitions

Object
Activities
Links and Relationships

### Property Definitions

### Extensions

[All definitions for elements](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-add)






