**Create Drupal client**

First we need to create DrupalClient, where we pass base server url and context.

```java
DrupalClient client = new DrupalClient("http:\\my.server.com", getContext());
```

You can also use alternative constructors to specify request queue or login manager.

**Implement Drupal Entity**

In order to implement drupa entity you need to extend `AbstractDrupalEntity` or `AbstractDrupalArrayEntity` and implement abstract methods:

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