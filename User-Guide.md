## Quickstart

**Create Drupal client**

First we need to create DrupalClient, where we pass base server url and context.

```java
DrupalClient client = new DrupalClient("http:\\my.server.com", getContext());
```

You can also use alternative constructors to specify request queue or login manager.

**Implement Drupal Entity**

In order to implement drupa entity you need to extend `AbstractDrupalEntity` or `AbstractDrupalArrayEntity` and implement abstract methods.

```java
public class MyDrupalEntity extends AbstractDrupalEntity {

    private String pageNumber;

    public MyDrupalEntity(DrupalClient client) {
        super(client);
    }

    /**
     * @return relative path to entity on the server.
     */
    @Override
    protected String getPath() {
        return "entities/" + entityId;
    }

    /**
     * @return item post parameters if needed. 
     * Note: method will be called for post request only and in case 
     * if null is returned - serialized object will be posted.
     */
    @Override
    protected Map<String, String> getItemRequestPostParameters() {
        return null;
    }

    /**
     * @return parameters for each request type get/post/delete or patch
     */
    @Override
    protected Map<String, String> getItemRequestGetParameters(BaseRequest.RequestMethod method) {
        switch (method) {
            case GET:
                Map<String, String> result = new HashMap<String, String>();
                result.put("page", pageNumber);
                return result;
            case POST:
            case PATCH:
            case DELETE:
            default:
                return null;
        }
    }

    public void setPageNumber(String pageNumber) {
        this.pageNumber = pageNumber;
    }
}
```

**Instantiate Drupal Entity**

```java
MyDrupalEntity entity = new MyDrupalEntity(client);
entity.setPageNumber(104);
```

**Perform server requests**

Synchronous

```java
Class<?> myResponseClass = MyResponseClass.class;
boolean isSynchronous = true;

// Fetch entity from server
ResponseData response = entity.pullFromServer(isSynchronous, null, null);

// Post entity to server
ResponseData response = entity.pushToServer(isSynchronous, myResponseClass , null, null);

// Patch entity on server
entity.createSnapshot();
entity.setValue1(...);
entity.setValie2(...);
if(entity.isModified()) {
    ResponseData response = entity.patchServerData(isSynchronous, myResponseClass , null, null);
}

// Remove entity from server
ResponseData response = entity.deleteFromServer(isSynchronous, myResponseClass , null, null);
```

Asynchronous

```java
Class<?> myResponseClass = MyResponseClass.class;
final Tag myTag = new Tag(); // TODO provide more details
OnEntityRequestListener listener = new OnEntityRequestListener() {

    @Override
    public void onRequestCompleted(AbstractBaseDrupalEntity entity, Object tag, ResponseData data) {
        if (tag == myTag) {
            //Handle response;
        }
    }

    @Override
    public void onRequestCanceled(AbstractBaseDrupalEntity entity, Object tag) {
        if (tag == myTag) {
            //Handle response cancel;
        }
    }

    @Override
    public void onRequestFailed(AbstractBaseDrupalEntity entity, Object tag, VolleyError error) {
        if (tag == myTag) {
            //Handle response failure;
        }
    }
};

boolean isSynchronous = false;

// Fetch entity from server
entity.pullFromServer(isSynchronous, listener, myTag );

// Post entity to server
entity.pushToServer(isSynchronous, myResponseClass , listener, myTag );

// Patch entity on server
entity.createSnapshot();
entity.setValue1(...);
entity.setValie2(...);
if(entity.canPatch()) {
    entity.patchServerData(isSynchronous, myResponseClass , listener, myTag );
}

// Remove entity from server
entity.deleteFromServer(isSynchronous, myResponseClass , listener, myTag );
```
