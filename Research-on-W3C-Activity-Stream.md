# W3C Activity Stream

## Introduction

Activity stream is basically list of activities completed by an individual on a web site. This structure actually is a model that contains detailed information in JSON format.

Activity stream provides a specification for structure to store metadata of activities in a machine processable and human friendly manner. 

Activity Streams 2.0 has new evolved features differently from Activity streams 1.0 and these are : 

1. Multi-lingual representation of activities
1. Unification of "verb" and "objectType" to "type"
1. Removal of activity types and object types that weren't core to social use cases
1. Introduction of the Link type for richly-described links
1. Incorporation of audience targeting into the core spec
1. The generalized "Undo" activity type, so all activities can be undone
1. Consistent collection and paging representation
1. Formalizing the namespace of the base vocabulary of object types and activity types
1. Extensibility framework for other types and properties
1. Compatibility with JSON-LD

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


***

# Vocabulary Items in Activity Streams 

[Vocabulary Items Content](https://www.w3.org/ns/activitystreams#class-definitions)

There are 8 core types in activity streams and other types are extended from them to compose activity stream json document. 

Object,
Link,
Activity,
IntransitiveActivity,
Collection,
OrderedCollection,
CollectionPage, and
OrderedCollectionPage.

## Class Definitions

There are detailed  [documentation](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-activity) for each class.

### Object

1. Activity
1. Application
1. Article
1. Audio
1. Collection
1. CollectionPage
1. Relationship
1. Document
1. Event
1. Group
1. Image
1. IntransitiveActivity
1. Note
1. Object
1. OrderedCollection
1. OrderedCollectionPage
1. Organization
1. Page
1. Person
1. Place
1. Profile
1. Question
1. Service
1. Tombstone
1. Video

###  Activities

1. Accept
1. Add
1. Announce
1. Arrive
1. Block
1. Create
1. Delete
1. Dislike
1. Follow
1. Flag
1. Ignore
1. Invite
1. Join
1. Leave
1. Like
1. Listen
1. Move
1. Offer
1. Read
1. Reject
1. Remove
1. TentativeAccept
1. TentativeReject
1. Travel
1. Undo
1. Update
1. View

###  Links and Relationships

1. Link
1. Mention
1. IsFollowing
1. IsFollowedBy
1. IsContact
1. IsMember


### Property Definitions

1. subject (@id)
1. relationship (@id)
1. actor (@id)
1. attributedTo (@id)
1. attachment (@id)
1. attachments (@id)
1. author (@id)
1. bcc (@id)
1. bto (@id)
1. cc (@id)
1. context (@id)
1. current (@id)
1. first (@id)
1. generator (@id)
1. icon (@id)
1. image (@id)
1. inReplyTo (@id)
1. items (@id)
1. instrument (@id)
1. orderedItems (@id)
1. last (@id)
1. location (@id)
1. next (@id)
1. object (@id)
1. oneOf (@id)
1. anyOf (@id)
1. closed (xsd:dateTime)
1. origin (@id)
1. accuracy (xsd:float)
1. prev (@id)
1. preview (@id)
1. provider (@id)
1. replies (@id)
1. result (@id)
1. audience (@id)
1. partOf (@id)
1. tag (@id)
1. tags (@id)
1. target (@id)
1. to (@id)
1. url (@id)
1. altitude (xsd:float)
1. content
1. contentMap
1. name
1. nameMap
1. downstreamDuplicates
1. duration (xsd:duration)
1. endTime (xsd:dateTime)
1. height (xsd:nonNegativeInteger)
1. href (@id)
1. hreflang
1. latitude (xsd:float)
1. longitude (xsd:float)
1. mediaType
1. published (xsd:dateTime)
1. radius (xsd:float)
1. rating (xsd:float)
1. rel
1. startIndex (xsd:nonNegativeInteger)
1. startTime (xsd:dateTime)
1. summary
1. summaryMap
1. totalItems (xsd:nonNegativeInteger)
1. units
1. updated (xsd:dateTime)
1. upstreamDuplicates
1. verb
1. width (xsd:nonNegativeInteger)
1. describes (@id)
1. formerType (@id)
1. deleted (xsd:dateTime)

### Extensions

[All definitions for elements](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-add)






