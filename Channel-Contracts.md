Each channel can be used for a unique purpose that is defined in a "contract".  This contract determines several things about who can send and receive messages, pricing for things done by various parties (including creator, service provider, and participants), features available (such as history), etc.  

The first job of the contract is for the negotiation between the channel creator and the service provider.  The channel creator defines a contract that they want and may ask one or more service providers to respond as to whether they are willing to provide services defined in the contract, and at what price.  The channel creator can then choose one of the providers and accept the terms negotiated.  For example, the proposed contract may suggest that the creator wants a channel that is many-to-many (where messages sent by any participant will be delivered to all other participants), supports up to 100 participants, will have a history of 1000 messages or 3 months (whichever is less), and where messages may be up to 32 kBytes in length, with per-message-delivered pricing.  The service provider responds that the setup cost is X and the per-message-delivered price is Y.  The service provider also restricts the peak delivery data rate to 1Mbps.  The creator finds these terms acceptable and asks the provider to set it up accordingly.

A channel creator is able to send any contract terms desired to a service provider.  The provider can reject the request or propose alternate terms and pricing.  What defines the scope of these contracts?  Perhaps different providers may want to constrain channels in unique ways.  How can that work?

We introduce the notion of "channel components".  A channel component can be hosted in a GitHub project.  (More strictly, it is any package that can be installed using Bower.)  There may be as many different contracts as you want.  You can define a new contract by cloning an existing contract project and modifying the terms.  In many cases, the terms of the contract may be configurable.  For example, the contract might define the outlines of the contract, but the end-user is allowed to configure, say, the price per message, or the maximum history.  This configuration, if needed for that contract, is done using a web component that is part of the channel component project.  When a user asks to "create a channel", the client is probably going to offer a droplist of recent contracts to choose from, plus a place for the user to enter the package (or URL) for one of their own.  At this point, the client will fetch the project and will use the web component to configure (or at least view) the terms.  Then the user selects a service provider and the client sends the configured contract (returned from the web component) to that service provider for a price.  If the user accepts the price (and perhaps modified terms), the channel is then created accordingly.

This is also a contract between the participants in the channel.  For example, it may include the cost/reward to send a message, the cost/reward when you receive one, etc.  It may also limit the type of channel components that are allowed on the channel -- effectively restricting how communication is done on this channel.  

When a participant gets a share code, their client can fetch the contract component and display information about it to the end user before they decide to join the channel.

Some service providers may define their own contracts and could choose to reject all other types of contracts.  There are likely to be standard contracts of various types that emerge that providers can compete on for that business.

The final contract is a JSON object that looks like this:

    {
      "package":  "https://github.com/JohnDoe/my-custom-channel-contract.git",
      "switching": {
        "topology": "many-to-many",
        "maxParticipants": 100,
        "maxMessageLength: 65535,
        "maxSendDataRate": 1000000,
        "maxMessageDeliveryRate": 100,
        "history": {
          "count": 1000,
          "duration": 7776000
        },
        "priority": "mixed",
        "pricing": {
          "setup": 0.0000002415,
          "perMessageDelivered": 0.00000000531
        }
      },
      "participants": {
        "protocol": "https://channelelements.com/channel-protocols/std1",
        "cards": [{
          "package": "https://github.com/JohnDoe/my-survey.git",
          "pricing": {
            "send": {
              "amount": 0.000000000141
            },
            "receive": {
              "divisor": "active-participants",
              "amount": -0.00000000000021
            }
          }
        }, {
          "package": "*",
          "pricing": {
            "send": {
              "amount": 0.000000000000451
            },
            "receive": {
              "divisor": "active-participants",
              "amount": 0
            }
          }
        }]
      }
    }

The **package** allows anyone to see where the original contract is defined.

The **switching** object is the agreement with the service provider about how this channel will be handled.

The **participants** object is the agreement between the participants of the channel.  Its **protocol** is a URL, but is just a unique identifier so that all clients can agree on the basic operation of the channel, including how message payloads are structured, and how to interpret them.  The URL referenced here is the first client protocol that we are defining as part of ChannelElements itself and is standardized elsewhere.

The **cards** array in the **participants** object is part of the **std1** protocol and is described in more detail there.

You'll see that the **switching** and **participants** objects including pricing information.  The former determines how much the channel creator will have to pay the service provider for hosting the channel.  The latter determines how much each participant in the channel will have to pay or be rewarded based on their actions.