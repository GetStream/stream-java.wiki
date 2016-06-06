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
