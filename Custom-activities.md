# Implementing custom activities

It's a common need to add some extra fields to the activity you want to persist on your feeds.

As mentioned in the "Write your first app!" wiki page, activities on Stream have few mandatory fields which are included into the [BaseActivity](https://getstream.github.io/stream-java/io/getstream/client/model/activities/BaseActivity.html), because of that, every custom activity must inherit from the BaseActivity class.

It's simple like that.

Look at the example below:

```java
import io.getstream.client.model.activities.BaseActivity;

public class MessageActivity extends BaseActivity {
    
    private String message;

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }
}
```

We have just created a custom activity that supports one more filed called `message`.

Let's try to use it:

```java
/**
 * Create new custom activity.
 */
MessageActivity newMessage = new MessageActivity();
newMessage.setActor("Me");
newMessage.setObject("Message");
newMessage.setTo(Arrays.asList("user:1"));
newMessage.setVerb("saidSomething");
newMessage.setMessage("Hello World!");

/**
 * Create a flat service to add MessageActivity
 */
FlatActivityServiceImpl<MessageActivity> flatActivityService =
   feed.newFlatActivityService(MessageActivity.class);

/**
 * Add it
 */
flatActivityService.addActivity(newMessage);
```

> Bare in mind that Stream-java uses [Jackson](https://github.com/FasterXML/jackson) underneath in order to serialize/deserialize to/from json, therefore you can use Jackson's annotations in your custom activity whether you need to describe a more advanced data structure

### Adding a collection to your custom activity

Assuming that we want to handle a list of actions performed by the user, for example the user send a message related to a couple of pictures that he previously liked. In order do that we create a new class called `Action`:

```java
public class Action {
    private String name;
    private String resource;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getResource() {
        return resource;
    }

    public void setResource(String resource) {
        this.resource = resource;
    }
}
``` 

Then, a List of Actions is referenced from within the `MessageActivity` object, as follow:

```java
/** ... */

private List<Action> actions;

public List<Action> getActions() {
    return actions;
}

public void setActions(List<Action> actions) {
    this.actions = actions;
}

/** ... */
```

Finally, that's the way we use it:

```java

/**
 * Create activity service
 */
FlatActivityServiceImpl<MessageActivity> flatActivityService =
feed.newFlatActivityService(MessageActivity.class);

MessageActivity messageWithActions = new MessageActivity();
messageWithActions.setActor("Me");
messageWithActions.setObject("object");
messageWithActions.setTarget("target");
messageWithActions.setVerb("verb");
messageWithActions.setMessage("this is a message");

Action action1 = new Action();
action1.setName("like");
action1.setResource("picture2312241241");

Action action2 = new Action();
action2.setName("like");
action2.setResource("picture2312122122");

List<Action> actions = new ArrayList<>();
actions.add(action1);
actions.add(action2);

messageWithActions.setActions(actions);

/**
 * Add to the feed
 */
MessageActivity messageActivity = 
     flatActivityService.addActivity(messageWithActions);
```

Under the hood, Jackson will convert our object to the following json representation:

```json
{
  "actor": "Me",
  "verb": "verb",
  "object": "object",
  "target": "target",
  "time": null,
  "to": [],
  "message": "this is a message",
  "actions": [
    {
      "name": "like",
      "resource": "picture2312241241"
    },
    {
      "name": "like",
      "resource": "picture2312122122"
    }
  ],
  "score": null,
  "foreign_id": null
}
```