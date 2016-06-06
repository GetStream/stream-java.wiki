Once you have properly configured your maven or gradle project it's time to get your feet wet writing the typical HelloWorld application:

## Requirements

Once you have signed up on GetStream.io website, get the credentials from the Stream's dashboard:

![Credentials dashboard](https://cloud.githubusercontent.com/assets/1384900/15831752/62d35bcc-2c1f-11e6-9ecf-5210167645b5.png)

The API key and secret are required in order to initialize the Java client as shown in the example below.

## HelloWorld!

First of all, let's write some code

```java
public class HelloWorld {

    public static void main(String[] args) throws IOException, 
            StreamClientException {

        /**
         * Create client using api key and secret key.
         */
        StreamClient streamClient = new StreamClientImpl(new ClientConfiguration(), 
                        "API_KEY", "API_SECRET");

        /**
         * Get the feed's reference
         */
        Feed feed = streamClient.newFeed("user", "2");

        /**
         * Create a new activity
         */
        SimpleActivity helloWorld = new SimpleActivity();
        helloWorld.setActor("Me");
        helloWorld.setObject("Message");
        helloWorld.setTarget("");
        helloWorld.setTo(Arrays.asList("user:1"));
        helloWorld.setVerb("verb");

        /**
         * Create a service to add (or get) into a flat feed
         */
        FlatActivityServiceImpl<SimpleActivity> flatActivityService = 
feed.newFlatActivityService(SimpleActivity.class);
        flatActivityService.addActivity(helloWorld);

        /**
         * Shutdown the client.
         */
        streamClient.shutdown();
    }
}
```

Ok, let's go through the code to understand what we have just done:

### Step 1

```java
StreamClient streamClient = new StreamClientImpl(new ClientConfiguration(), 
                "API_KEY", "API_SECRET");
```

In order to interact with the Stream.io you need to initialize the [StreamClient](https://getstream.github.io/stream-java/io/getstream/client/StreamClient.html) it will set up the HTTP client you have chosen before and will propagate the credential to the underlaying objects.

In the above example we used the default configuration (i.e `new ClientConfiguration()`) but you can modify connection and socket related settings to meet your needs. For detailed instruction please looks at this section.

Furthermore, you can easily change the region by providing the [StreamRegion](https://getstream.github.io/stream-java/io/getstream/client/config/StreamRegion.html) name as first argument to the constructor, as shown below:

```  
new ClientConfiguration(StreamRegion.EU_WEST)
```

### Step 2

![dashboard](https://cloud.githubusercontent.com/assets/1384900/15708183/66a951dc-27fd-11e6-8d0f-7deb387670a6.png)

In the second step of our code we create a reference to the feed called `user:2`, the first argument `user` identifies the type of the feed as configured on Stream's dashboard (look at the above screenshot), the second argument is the instance of the feed. In short term we have just asked to create a reference to feed of type `user` called `user:2`. Here is the code:

```java
Feed feed = streamClient.newFeed("user", "2");
```

As side note, the above call does not trigger any server-side event.

Stream supports three different types of feed: 
* flat
* aggregated
* notification

It's beyond the scope of this tutorial to explain what they are but you can read [about it](https://getstream.io/docs/#creating-feeds) on the Stream's docs.

### Step 3

Basically a feed is a collection of activities then, to go ahead, we need to create a new activity first and then push it into the feed.

Let's create the activity:

```java
SimpleActivity helloWorld = new SimpleActivity();
helloWorld.setActor("Me");
helloWorld.setObject("Message");
helloWorld.setTarget("");
helloWorld.setTo(Arrays.asList("user:1"));
helloWorld.setVerb("verb");
```

So what's a `SimpleActivity`?


Activities on Stream have few mandatory fields which are included into the [BaseActivity](https://getstream.github.io/stream-java/io/getstream/client/model/activities/BaseActivity.html), because of that, every custom activity must inherit from the BaseActivity class. [SimpleActivity](https://getstream.github.io/stream-java/io/getstream/client/model/activities/SimpleActivity.html) is just an implementation of BaseActivity, it doesn't add any extra attributes to its superclasses.

What if I want to add some extra fields to my activity? Of course you can do it, this topic is discussed in more detail in the [Custom activities](Custom Activities) wiki page.

### Step 4

It's now time to add some activities. In order to do that you need to instantiate a mediator service that exposes a friendly operate with activities.

Stream-java offers three different services (all of them subclasses of [AbstractActivityService](https://getstream.github.io/stream-java/io/getstream/client/service/AbstractActivityService.html)), matching 1-to-1 the feed types offered by Stream.io:
* FlatActivityServiceImpl (for Flat feed)
* AggregatedActivityServiceImpl (for Aggregated feed)
* NotificationActivityServiceImpl (for Notification feed)

UserActivityServiceImpl is also included in the client but it's now deprecated.

In the above example, we were dealing with a Flat feed then we have created a new FlatActivityServiceImpl as follow:

```java
FlatActivityServiceImpl<SimpleActivity> flatActivityService = 
feed.newFlatActivityService(SimpleActivity.class);
```

ActivityService needs to know which type of the activity it is supposed to deal with, that's the reason why `SimpleActivity.class` is given as argument to the factory method.

Finally, you can push your activity to the feed `user:2`, the following code is pretty intuitive:

```java
flatActivityService.addActivity(helloWorld);
```

### Step 5

Disposing the client will shutdown the thread pool used by the underlying HTTP client. Do it only when you are going to shutdown your own application.

***

Learn more how to [create custom activities](Custom activities)