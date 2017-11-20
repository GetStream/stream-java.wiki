# FAQ

## How to change Region

You can easily change the Stream Region's endpoint by doing:

```java
  StreamClient streamClient = new StreamClientImpl(new ClientConfiguration(StreamRegion.EU_WEST), 
     API_KEY, API_SECRET);
```

## How to use a custom endpoint

Enterprise customers can ask for a custom endpoint.
Have a look at the following snippet to use the custom endpoint from the Java client:

```java
  ClientConfiguration clientConfiguration = new ClientConfiguration();
  clientConfiguration.setDefaultEndpoint("https://mycompany.stream-io-api.com/api");

  StreamClient streamClient = new StreamClientImpl(clientConfiguration, API_KEY, API_SECRET);
```

## Change HTTP connection settings

```java
        ClientConfiguration clientConfiguration = new ClientConfiguration();
        clientConfiguration.setConnectionTimeout(3000); // connection timeout (in ms)
        clientConfiguration.setTimeout(2000); // socket timeout (in ms)
        clientConfiguration.setKeepAlive(5000); // keep alive (in ms)
```