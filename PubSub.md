This package adds the PubSub state store sources.

## Installation

    <dependency>
      <groupId>io.github.askmeagain</groupId>
      <artifactId>meshinery-pubsub-connector</artifactId>
      <version>0.1.3</version>
      <type>module</type>
    </dependency>

## Getting started

1. Create a complete PubSubProperties data object, with all informations.
2. Create a PubSubConnector object by using one of the two constructors.

## PubSubNameResolver

Eventkeys are mapped to PubSub topics, but you need to read from *subscriptions* to get actual data in pubsub. This is why a pubsubNameResolver is needed, which maps from PubSub topic to PubSubSubscription. The default behaviour is that any topic name is mapped to the following subscription: topicname_subscription, you can provide your own PubSubNameResolver to change the mapping