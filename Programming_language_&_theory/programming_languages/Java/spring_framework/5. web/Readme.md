# Web Layer

- The Web layer consists of the Web, Web-Servlet, WebSocket and Web-Portlet modules.
  - `Spring’s Web module` provides basic web-oriented integration features such as multipart file-upload functionality and the initialization of the IoC container using servlet listeners and a web-oriented application context. It also contains the web-related parts of Spring’s remoting support.
  - `The Web-Servlet module` contains Spring’s model-view-controller (MVC) implementation for web applications. Spring’s MVC framework provides a clean separation between domain model code and web forms, and integrates with all the other features of the Spring Framework.
  - `The Web-Portlet module` provides the MVC implementation to be used in a portlet environment and mirrors the functionality of Web-Servlet module.
  - `WebSocket module` Support for Web Socket style messaging.

---

# Web module

Spring provides support for developing web application by using Web module. This module is built on application context module that provides context for web-based applications.
This module also supports web-oriented integration features like- transparently handling multipart requests for uploading files,programmatically binding request parameters to business objects etc.
This module also supports integration with popular web frameworks like Jakarta Struts, JSF, and Tapestry etc.

**Spring web annotations**:- Annotations for binding requests to controllers and handler methods as well as for binding request parameters to method arguments.Defined in the package **org.springframework.web.bind.**

It includes:

- @BindParam - Annotation to bind values from a web request such as request parameters or path variables to fields of a Java object.
- @CookieValue - Annotation to indicate that a method parameter is bound to an HTTP cookie.
- @CrossOrigin - Annotation for permitting cross-origin requests on specific handler classes and/or handler methods.
- @InitBinder - Annotation that identifies methods that initialize the WebDataBinder which will be used for populating command and form object arguments of annotated handler methods.
- @Mapping - Meta annotation that indicates a web mapping annotation.
- @MatrixVariable - Annotation which indicates that a method parameter should be bound to a name-value pair within a path segment.
- @RequestHeader - Annotation which indicates that a method parameter should be bound to a web request header.
- @RequestPart - Annotation that can be used to associate the part of a "multipart/form-data" request with a method argument.
- @SessionAttribute - Annotation to bind a method parameter to a session attribute.
- @SessionAttributes - Annotation that indicates the session attributes that a specific handler uses.
  ValueConstants - Common value constants shared between bind annotations.

---

## WebSockets

The WebSocket protocol, RFC 6455, provides a standardized way to establish a full-duplex, two-way communication channel between client and server over a single TCP connection. It is a different TCP protocol from HTTP but is designed to work over HTTP, using ports 80 and 443 and allowing re-use of existing firewall rules.

`A WebSocket interaction` begins with an HTTP request that uses the HTTP Upgrade header to upgrade or, in this case, to switch to the WebSocket protocol. The following example shows such an interaction:

```h
GET /spring-websocket-portfolio/portfolio HTTP/1.1
Host: localhost:8080
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: Uc9l9TMkWGbHFD2qnFHltg==
Sec-WebSocket-Protocol: v10.stomp, v11.stomp
Sec-WebSocket-Version: 13
Origin: http://localhost:8080
```

Instead of the usual 200 status code, a server with WebSocket support returns output similar to the following:

```r
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: 1qVdfYHU9hPOl4JYYNXF623Gzn0=
Sec-WebSocket-Protocol: v10.stomp
```

`After a successful handshake`, the TCP socket underlying the HTTP upgrade request remains open for both the client and the server to continue to send and receive messages.

Note that, if a WebSocket server is running behind a web server (e.g. nginx), you likely need to configure it to pass WebSocket upgrade requests on to the WebSocket server. Likewise, if the application runs in a cloud environment, check the instructions of the cloud provider related to WebSocket support.

HTTP Versus WebSocket

Even though WebSocket is designed to be HTTP-compatible and starts with an HTTP request, it is important to understand that the two protocols lead to very different architectures and application programming models.

In HTTP and REST, an application is modeled as many URLs. To interact with the application, clients access those URLs, request-response style. Servers route requests to the appropriate handler based on the HTTP URL, method, and headers.

By contrast, in WebSockets, there is usually only one URL for the initial connect. Subsequently, all application messages flow on that same TCP connection. This points to an entirely different asynchro nous, event-driven, messaging architecture.

WebSocket is also a low-level transport protocol, which, unlike HTTP, does not prescribe any semantics to the content of messages. That means that there is no way to route or process a message unless the client and the server agree on message semantics.

WebSocket clients and servers can negotiate the use of a higher-level, messaging protocol (for example, STOMP), through the Sec-WebSocket-Protocol header on the HTTP handshake request. In the absence of that, they need to come up with their own conventions.

When to Use WebSockets

WebSockets can make a web page be dynamic and interactive. However, in many cases, a combination of AJAX and HTTP streaming or long polling can provide a simple and effective solution.

For example, news, mail, and social feeds need to update dynamically, but it may be perfectly okay to do so every few minutes. Collaboration, games, and financial apps, on the other hand, need to be much closer to real-time.

Latency alone is not a deciding factor. If the volume of messages is relatively low (for example, monitoring network failures) HTTP streaming or polling can provide an effective solution. It is the combination of low latency, high frequency, and high volume that make the best case for the use of WebSocket.

Keep in mind also that over the Internet, restrictive proxies that are outside of your control may preclude WebSocket interactions, either because they are not configured to pass on the Upgrade header or because they close long-lived connections that appear idle. This means that the use of WebSocket for internal applications within the firewall is a more straightforward decision than it is for public facing applications.

WebSocket API

The Spring Framework provides a WebSocket API that you can use to write client- and server-side applications that handle WebSocket messages.

`WebSocketHandler` - Creating a WebSocket server is as simple as implementing WebSocketHandler or, more likely, extending either TextWebSocketHandler or BinaryWebSocketHandler. The following example uses TextWebSocketHandler:

```java
public class MyHandler extends TextWebSocketHandler {
 @Override
 public void handleTextMessage(WebSocketSession session, TextMessage message) {
  // ...
 }

}

```

There is dedicated WebSocket Java configuration and XML namespace support for mapping the preceding WebSocket handler to a specific URL, as the following example shows:

```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

 @Override
 public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
  registry.addHandler(myHandler(), "/myHandler");
 }

 @Bean
 public WebSocketHandler myHandler() {
  return new MyHandler();
 }

}
```

The following example shows the XML configuration equivalent of the preceding example:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:websocket="http://www.springframework.org/schema/websocket"
 xsi:schemaLocation="
  http://www.springframework.org/schema/beans
  https://www.springframework.org/schema/beans/spring-beans.xsd
  http://www.springframework.org/schema/websocket
  https://www.springframework.org/schema/websocket/spring-websocket.xsd">

 <websocket:handlers>
  <websocket:mapping path="/myHandler" handler="myHandler"/>
 </websocket:handlers>

 <bean id="myHandler" class="org.springframework.samples.MyHandler"/>

</beans>
```

The preceding example is for use in Spring MVC applications and should be included in the configuration of a DispatcherServlet. However, Spring’s WebSocket support does not depend on Spring MVC. It is relatively simple to integrate a WebSocketHandler into other HTTP-serving environments with the help of WebSocketHttpRequestHandler.

When using the WebSocketHandler API directly vs indirectly, e.g. through the STOMP messaging, the application must synchronize the sending of messages since the underlying standard WebSocket session (JSR-356) does not allow concurrent sending. One option is to wrap the WebSocketSession with ConcurrentWebSocketSessionDecorator.

WebSocket Handshake

See equivalent in the Reactive stack

The easiest way to customize the initial HTTP WebSocket handshake request is through a HandshakeInterceptor, which exposes methods for “before” and “after” the handshake. You can use such an interceptor to preclude the handshake or to make any attributes available to the WebSocketSession. The following example uses a built-in interceptor to pass HTTP session attributes to the WebSocket session:

```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

 @Override
 public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
  registry.addHandler(new MyHandler(), "/myHandler")
   .addInterceptors(new HttpSessionHandshakeInterceptor());
 }

}
```

The following example shows the XML configuration equivalent of the preceding example:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:websocket="http://www.springframework.org/schema/websocket"
 xsi:schemaLocation="
  http://www.springframework.org/schema/beans
  https://www.springframework.org/schema/beans/spring-beans.xsd
  http://www.springframework.org/schema/websocket
  https://www.springframework.org/schema/websocket/spring-websocket.xsd">

 <websocket:handlers>
  <websocket:mapping path="/myHandler" handler="myHandler"/>
  <websocket:handshake-interceptors>
   <bean class="org.springframework.web.socket.server.support.HttpSessionHandshakeInterceptor"/>
  </websocket:handshake-interceptors>
 </websocket:handlers>

 <bean id="myHandler" class="org.springframework.samples.MyHandler"/>

</beans>
```

STOMP

The WebSocket protocol defines two types of messages (text and binary), but their content is undefined. The protocol defines a mechanism for client and server to negotiate a sub-protocol (that is, a higher-level messaging protocol) to use on top of WebSocket to define what kind of messages each can send, what the format is, the content of each message, and so on. The use of a sub-protocol is optional but, either way, the client and the server need to agree on some protocol that defines message content.

STOMP (Simple Text Oriented Messaging Protocol) was originally created for scripting languages (such as Ruby, Python, and Perl) to connect to enterprise message brokers. It is designed to address a minimal subset of commonly used messaging patterns. STOMP can be used over any reliable two-way streaming network protocol, such as TCP and WebSocket. Although STOMP is a text-oriented protocol, message payloads can be either text or binary.

STOMP is a frame-based protocol whose frames are modeled on HTTP. The following listing shows the structure of a STOMP frame:

COMMAND
header1:value1
header2:value2

Body^@

Clients can use the SEND or SUBSCRIBE commands to send or subscribe for messages, along with a destination header that describes what the message is about and who should receive it. This enables a simple publish-subscribe mechanism that you can use to send messages through the broker to other connected clients or to send messages to the server to request that some work be performed.

When you use Spring’s STOMP support, the Spring WebSocket application acts as the STOMP broker to clients. Messages are routed to @Controller message-handling methods or to a simple in-memory broker that keeps track of subscriptions and broadcasts messages to subscribed users. You can also configure Spring to work with a dedicated STOMP broker (such as RabbitMQ, ActiveMQ, and others) for the actual broadcasting of messages. In that case, Spring maintains TCP connections to the broker, relays messages to it, and passes messages from it down to connected WebSocket clients. Thus, Spring web applications can rely on unified HTTP-based security, common validation, and a familiar programming model for message handling.

The following example shows a client subscribing to receive stock quotes, which the server may emit periodically (for example, via a scheduled task that sends messages through a SimpMessagingTemplate to the broker):

SUBSCRIBE
id:sub-1
destination:/topic/price.stock.\*

^@

The following example shows a client that sends a trade request, which the server can handle through an @MessageMapping method:

SEND
destination:/queue/trade
content-type:application/json
content-length:44

{"action":"BUY","ticker":"MMM","shares",44}^@

After the execution, the server can broadcast a trade confirmation message and details down to the client.

The meaning of a destination is intentionally left opaque in the STOMP spec. It can be any string, and it is entirely up to STOMP servers to define the semantics and the syntax of the destinations that they support. It is very common, however, for destinations to be path-like strings where /topic/.. implies publish-subscribe (one-to-many) and /queue/ implies point-to-point (one-to-one) message exchanges.

STOMP servers can use the MESSAGE command to broadcast messages to all subscribers. The following example shows a server sending a stock quote to a subscribed client:

MESSAGE
message-id:nxahklf6-1
subscription:sub-1
destination:/topic/price.stock.MMM

{"ticker":"MMM","price":129.45}^@

A server cannot send unsolicited messages. All messages from a server must be in response to a specific client subscription, and the subscription header of the server message must match the id header of the client subscription.

The preceding overview is intended to provide the most basic understanding of the STOMP protocol. We recommended reviewing the protocol specification in full.

Benefits

Using STOMP as a sub-protocol lets the Spring Framework and Spring Security provide a richer programming model versus using raw WebSockets. The same point can be made about HTTP versus raw TCP and how it lets Spring MVC and other web frameworks provide rich functionality. The following is a list of benefits:

    No need to invent a custom messaging protocol and message format.

    STOMP clients, including a Java client in the Spring Framework, are available.

    You can (optionally) use message brokers (such as RabbitMQ, ActiveMQ, and others) to manage subscriptions and broadcast messages.

    Application logic can be organized in any number of @Controller instances and messages can be routed to them based on the STOMP destination header versus handling raw WebSocket messages with a single WebSocketHandler for a given connection.

    You can use Spring Security to secure messages based on STOMP destinations and message types.

Annotations

1. @EnableWebSocketMessageBroker - This annotation enables WebSocket message handling, backed by a message broker.Typically placed on a configuration class.

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    // Configuration methods
}
```

2. @MessageMapping - Maps a WebSocket message to a specific method in a controller. Similar to @RequestMapping for HTTP requests.Used On methods within a controller class that handles incoming messages.

```java
@MessageMapping("/send")
@SendTo("/topic/messages")
public String sendMessage(String message) {
    return message;
}
```

3. @SendTo - Specifies the destination to which the return value from a @MessageMapping method should be sent. This is where the response will be broadcasted.Used in conjunction with @MessageMapping.

```java
    @SendTo("/topic/messages")
    public String sendMessage(String message) {
        return message;
    }
```

4. @SubscribeMapping - Used to handle subscription requests from clients. It allows you to process logic when a client subscribes to a particular destination.On methods within a controller that handle subscription messages.

```java
    @SubscribeMapping("/user/queue/reply")
    public String handleSubscription() {
        return "Welcome!";
    }
```

5. @MessageExceptionHandler

   Usage: Handles exceptions that occur during message handling. You can define a method that will respond to specific exceptions.

   Where to Use: On methods within a controller to catch and handle exceptions.

```java
    @MessageExceptionHandler
    public String handleException(Throwable exception) {
        return "Error: " + exception.getMessage();
    }
```

6. @SendToUser - Used to send a message back to a specific user. This is typically used in conjunction with user sessions.Used Within a message-handling method.

```java
@MessageMapping("/private")
@SendToUser("/queue/reply")
public String sendPrivateMessage(String message) {
    return message;
}
```

**WebSocketMessageBrokerConfigurer**

WebSocketMessageBrokerConfigurer is an interface provided by Spring that allows you to configure WebSocket messaging. By implementing this interface, you can customize various aspects of the WebSocket message broker, including the message broker configuration, endpoint registration, and STOMP protocol settings

Here are the main methods you typically override when implementing WebSocketMessageBrokerConfigurer:

1. configureMessageBroker(MessageBrokerRegistry config) -Configures the message broker used for routing messages. You can specify options such as enabling a simple in-memory broker, setting prefixes for destinations, and enabling a full-featured message broker like RabbitMQ.

```java
    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic", "/queue"); // Configure simple broker
        config.setApplicationDestinationPrefixes("/app"); // Prefix for client messages
    }
```

2. registerStompEndpoints(StompEndpointRegistry registry)

   PurpRegisters STOMP endpoints that clients can connect to. You can also configure SockJS fallback options here.
   Example:

```java

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOrigins("*").withSockJS(); // Endpoint with SockJS fallback
    }
```

3. configureClientInboundChannel(ChannelRegistration registration)

   Purpose: Customize the inbound channel for messages sent by clients. You can add interceptors here to handle or modify messages.
   Example:

```java
@Override
    public void configureClientInboundChannel(ChannelRegistration registration) {
        registration.interceptors(new MyChannelInterceptor()); // Custom interceptor
    }
```

4. configureClientOutboundChannel(ChannelRegistration registration)

   Purpose: Customize the outbound channel for messages sent to clients. Similar to the inbound channel configuration.
   Example:

```java

@Override
public void configureClientOutboundChannel(ChannelRegistration registration) {
    registration.interceptors(new MyOutboundChannelInterceptor()); // Custom interceptor
}
```

---

### Web on servlet stack(Spring MVC)

Servlet-stack applications are built on Servlet API and deployed to Servlet Containers.The Web-Servlet module contains Spring’s model-view-controller (MVC) implementation for web applications.

**Spring Web MVC** is the original web framework built on the Servlet API and has been included in the Spring Framework from the very beginning.Servlets and JSP can develop web apps but has alot of boilerplate code and mixing of business logic and presentation logic.The formal name, “Spring Web MVC,” comes from the name of its source module (spring-webmvc), but it is more commonly known as “Spring MVC”.
Spring’s MVC framework is a powerful web framework that is part of Spring ecosystem.It provides a clean separation between domain model code and web forms, and integrates with all the other features of the Spring Framework.Used to develop `web applications` and `distributed applications`.

Spring MVC simplifies web development with its separation of concern and robust and scalable capabilities.It provides a variety of annotations that simplify the development of web applications by allowing developers to define behavior and configurations directly in their code.

_Features of Spring Web MVC_:- Spring’s web module includes many unique web support features:

1. Clear separation of role: In Spring MVC, each role like- controller, validator, command object, form object, model object, DispatcherServlet, handler mapping, view resolver etc. is fulfilled by a specialized object.
2. Reusability: Spring MVC promotes reusable business code that reduces the need for duplication. We can use existing business objects as command or form objects instead of copying them to extend a particular framework base class.
3. Flexible Model Transfer: Spring MVC Model transfer supports easy integration with other view technologies as well.
4. Customizable binding and validation: In Spring MVC, we can to custom binding between Requests and Controllers.Even validation can be done on non-String values as well.
5. JSP form tag library: From Spring 2.0, there is a powerful JSP form tag library that makes writing forms in JSP pages much easier.
6. Customizable locale, time zone and theme resolution:Spring MVC supports customization in locale, timezone etc.
7. Powerful and straightforward configuration of both framework and application classes as JavaBeans.This configuration capability includes easy referencing across contexts, such as from web controllers to business objects and validators.

_The Benefits of Spring MVC_:- Spring MVC is an MVC framework that employs a dispatcher servlet that invokes methods in controllers and forwards control to a view. This is the first benefit of using Spring MVC: You don’t need to write your own dispatcher servlet. Here is the list of features that Spring MVC is equipped with to make development more rapid.

1. Spring MVC provides a dispatcher servlet, saving your writing one.
2. Spring MVC employs an XML-based configuration file that you can edit without recompiling the application.
3. Spring MVC instantiates controller classes and populates beans with user inputs.
4. Spring MVC automatically binds user input with the correct type. For example, Spring MVC can automatically parse a string and sets a property of type float or decimal.
5. Spring MVC validates user input and redirects the user back to the input form if validation failed. Input validation is optional and can be done programmatically or declaratively. On top of that, Spring MVC provides built-in validators for most of the tasks you may encounter when building a web application.
6. Spring MVC is part of the Spring framework. You get everything Spring has to offer.
7. Spring MVC supports internationalization and localization. This means, you can display messages in multiple languages depending on the user locale.
8. Spring MVC supports multiple view technologies. Most of the time you’ll be using JSP, but other technologies are supported, including Velocity and FreeMarker.

Using servlets and JSPs we can develop web apps but dev has to write lots of boiler-plate codes.Boiler-plate code is code common for all apps,i.e

1. Converting HTTP request params into java bean.i.e getting email = req.getParameter("email") from HttpRequest ,then converting it into Java Object i.e ,setting fields with req params customer.setMail("email").Suppose in a project there is 100 servlets then we'll need to prepare 100 java Beans.
2. There's mixing of business logic and presentation logics.In servlet class you write both business and presentation logics,hence changing business or presentation logic is difficult.

To overcome those problems,Spring MVC was introduced.

- Spring MVC helps to remove boilerplate code with help of FrontController(DispatcherServlet).
- It separates business logic from presentation logics.
- Its one of Gang of Four design Pattern.It includes 3 design patterns: trategy,Observer and Composite.

The `Spring Web model-view-controller (MVC)` framework is designed around a `DispatcherServlet` that dispatches requests to handlers, with configurable handler mappings, view resolution, locale, timezone and theme resolution as well as support for uploading files. The default handler is based on the @Controller and @RequestMapping annotations, offering a wide range of flexible handling methods.With the introduction of Spring 3.0, the @Controller mechanism also allows you to create RESTful Web sites and applications, through the @PathVariable annotation and other features.

Spring’s view resolution is extremely flexible. A `Controller` is typically responsible for preparing a model `Map` with data and selecting a view name but it can also write directly to the response stream and complete the request. View name resolution is highly configurable through file extension or Accept header content type negotiation, through bean names, a properties file, or even a custom `ViewResolver` implementation. The model (the M in MVC) is a Map interface, which allows for the complete abstraction of the view technology. You can integrate directly with template based rendering technologies such as JSP, Velocity and Freemarker, or directly generate XML, JSON, Atom, and many other types of content. The model Map is simply transformed into an appropriate format, such as JSP request attributes, a Velocity template model.

- **MVC Architecture**:- Has 5 components -
  1. `FrontController(DispatcherServlet)`-Spring MVC is designed around the front controller pattern where a central Servlet, the DispatcherServlet, provides a shared algorithm for request processing, while actual work is performed by configurable delegate components. This model is flexible and supports diverse workflows.
     Takes care common processing logic that should be applied to all request coming into applications.It will bind URL patterns i.e _.htm,_.web,_.mvc,_.do,\*.action..etc
     The DispatcherServlet needs to be declared and mapped according to the Servlet specification by using Java configuration or in web.xml. In turn, the DispatcherServlet uses Spring configuration to discover the delegate components it needs for request mapping, view resolution, exception handling, and more.
  2. `Handler Mapping(RequestMapping)`-Helps in identifying the controller to be used for a request.Based on URI,Handler Mapping will return controller name then DispatcherServlet will execute the controller.
  3. `Controller`-Responsible for processing logics to handle the request.Always gives logical name as response to DispatcherServlet.The DispatcherServlet will send logical name to ViewResolver.
  4. `ViewResolver`-Converts logical name into physical names.i.e fail---fail.jsp,orders---order.jsp.
  5. `View`-Views is rendering/displaying the data.i.e what format to display data.Different views are available ie pdf,webpage,excel.We can change one view to another in view layer. i.e Jsp----------->Thymeleaf

```
                                        |<------> Handler Mapping
Request   ----->                        |
                 Dispatcher Servlet     |
                 (Front Controller)     |<-----> Controller  <-------- > Service  <-----> Repository <------> Dtatabase
                                        |
Response  <-----                        |
                                        |<------> View Resolver
                                        |
                                        |
                                        |<-------> View
```

The first stop in the request’s travels is at Spring’s DispatcherServlet. Like most Java-based web frameworks, Spring MVC funnels requests through a single front controller servlet. A front controller is a common web application pattern where a single servlet delegates responsibility for a request to other components of an application to perform actual processing. In the case of Spring MVC, DispatcherServlet is the front controller.

The DispatcherServlet’s job is to send the request on to a Spring MVC controller.A controller is a Spring component that processes the request. But a typical application may have several controllers, and DispatcherServlet needs some help deciding which controller to send the request to. So the DispatcherServlet consults one or more handler mappings to figure out where the request’s next stop will be. The handler mapping pays particular attention to the URL carried by the request when making its decision.
Once an appropriate controller has been chosen, DispatcherServlet sends the request to the chosen controller. At the controller, the request drops off its payload (the information submitted by the user) and patiently waits while the controller processes that information. (Actually, a well-designed controller performs little or no processing itself and instead delegates responsibility for the business logic to one or more service objects.)
The logic performed by a controller often results in some information that needs to be carried back to the user and displayed in the browser. This information is referred to as the model. But sending raw information back to the user isn’t sufficient—it needs to be formatted in a user-friendly format, typically HTML. For that, the information needs to be given to a view, typically a JavaServer Page (JSP).
One of the last things a controller does is package up the model data and identify the name of a view that should render the output. It then sends the request, along with the model and view name, back to the DispatcherServlet.

So that the controller doesn’t get coupled to a particular view, the view name passed back to DispatcherServlet doesn’t directly identify a specific JSP. It doesn’t even necessarily suggest that the view is a JSP. Instead, it only carries a logical name that will be used to look up the actual view that will produce the result. The DispatcherServlet consults a view resolver to map the logical view name to a specific view implementation, which may or may not be a JSP.

Now that DispatcherServlet knows which view will render the result, the request’s job is almost over. Its final stop is at the view implementation, typically a JSP, where it delivers the model data. The request’s job is finally done. The view will use the model data to render output that will be carried back to the client by the response object.

**Dispatcher Servlet**: Spring’s web MVC framework is, like many other web MVC frameworks, request-driven, designed around a central Servlet that dispatches requests to controllers and offers other functionality that facilitates the development of web applications.
Spring’s `DispatcherServlet` however, does more than just that. It is completely integrated with the Spring IoC container and as such allows you to use every other feature that Spring has.DispatcherServlet is the centerpiece of Spring MVC. It’s where the request first hits the framework, and it’s responsible for routing the request through all the other components.In turn, the DispatcherServlet uses Spring configuration to discover the delegate components it needs for request mapping, view resolution,exception handling, and more.
Its fully qualified name is org.springframework.web.servlet.DispatcherServlet.

- When writing a Model 2 application without a framework, it is your responsibility to write a dispatcher servlet and controller classes. Your dispatcher servlet must be capable of doing these things:
  1. Determine from the URI what action to invoke.
  2. Instantiate the correct controller class.
  3. Populate a form bean with request parameter values.
  4. Call the correct method in the controller object.
  5. Forward control to a view (JSP page).

The `DispatcherServlet` is an actual Servlet (it inherits from the HttpServlet base class), and as such is declared in the web.xml of your web application.Central dispatcher for HTTP request handlers/controllers, for example, for web UI controllers or HTTP-based remote service exporters. Dispatches to registered handlers for processing a web request, providing convenient mapping and exception handling facilities.

- This servlet is very flexible: It can be used with just about any workflow, with the installation of the appropriate adapter classes. It offers the following functionality that distinguishes it from other request-driven web MVC frameworks:
  - It is based around a JavaBeans configuration mechanism.
  - It can use any HandlerMapping implementation - pre-built or provided as part of an application - to control the routing of requests to handler objects. Default is BeanNameUrlHandlerMapping and RequestMappingHandlerMapping. HandlerMapping objects can be defined as beans in the servlet's application context, implementing the HandlerMapping interface, overriding the default HandlerMapping if present. HandlerMappings can be given any bean name (they are tested by type).
  - It can use any HandlerAdapter; this allows for using any handler interface. Default adapters are HttpRequestHandlerAdapter, SimpleControllerHandlerAdapter, for Spring's HttpRequestHandler and Controller interfaces, respectively. A default RequestMappingHandlerAdapter will be registered as well. HandlerAdapter objects can be added as beans in the application context, overriding the default HandlerAdapters. Like HandlerMappings, HandlerAdapters can be given any bean name (they are tested by type).
  - The dispatcher's exception resolution strategy can be specified via a HandlerExceptionResolver, for example mapping certain exceptions to error pages. Default are ExceptionHandlerExceptionResolver, ResponseStatusExceptionResolver, and DefaultHandlerExceptionResolver. These HandlerExceptionResolvers can be overridden through the application context. HandlerExceptionResolver can be given any bean name (they are tested by type).
  - Its view resolution strategy can be specified via a ViewResolver implementation, resolving symbolic view names into View objects. Default is InternalResourceViewResolver. ViewResolver objects can be added as beans in the application context, overriding the default ViewResolver. ViewResolvers can be given any bean name (they are tested by type).
  - If a View or view name is not supplied by the user, then the configured RequestToViewNameTranslator will translate the current request into a view name. The corresponding bean name is "viewNameTranslator"; the default is DefaultRequestToViewNameTranslator.
  - The dispatcher's strategy for resolving multipart requests is determined by a MultipartResolver implementation. An implementation for standard Servlet multipart processing is included. The MultipartResolver bean name is "multipartResolver"; default is none.
  - Its locale resolution strategy is determined by a LocaleResolver. Out-of-the-box implementations work via HTTP accept header, cookie, or session. The LocaleResolver bean name is "localeResolver"; default is AcceptHeaderLocaleResolver.

NOTE: The @RequestMapping annotation will only be processed if a corresponding HandlerMapping (for type-level annotations) and/or HandlerAdapter (for method-level annotations) is present in the dispatcher. This is the case by default. However, if you are defining custom HandlerMappings or HandlerAdapters, then you need to make sure that a corresponding custom RequestMappingHandlerMapping and/or RequestMappingHandlerAdapter is defined as well - provided that you intend to use @RequestMapping.
A web application can define any number of DispatcherServlets. Each servlet will operate in its own namespace, loading its own application context with mappings, handlers, etc. Only the root application context as loaded by ContextLoaderListener, if any, will be shared.

DispatcherServlet may be injected with a web application context, rather than creating its own internally. This is useful in Servlet 3.0+ environments, which support programmatic registration of servlet instances. See the DispatcherServlet(WebApplicationContext) javadoc for details.

You need to map requests that you want the DispatcherServlet to handle, by using a URL mapping in the same web.xml file. This is standard Java EE Servlet configuration; the following example shows such a DispatcherServlet declaration and mapping:

```xml
<web-app>
    <servlet>
        <servlet-name>example</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>example</servlet-name>
        <url-pattern>/example/*</url-pattern>
    </servlet-mapping>
</web-app>
```

The load-on-startup element under <servlet> is optional. If it is present, it will load the servlet and call its init method when the application is started. Without the load-on-startup element, the servlet will be loaded when it is first requested.
By itself the dispatcher servlet will use many default components that come with Spring MVC. In addition, at initialization it will look for a configuration file in the WEB-INF directory of the application. The name of the XML file must conform to this pattern `servletName-servlet.xml` where servletName is the name given to the Spring dispatcher servlet in the deployment descriptor. If you have given the servlet the name dispatcher, you will need to have a dispatcher-servlet.xml file under the WEB-INF directory of your application directory.

However, you can place your Spring MVC configuration file anywhere within your application directory as long as you tell the dispatcher servlet where to find it. You do this by using an init-param element under the servlet declaration. The init-param element would have a param-name element that has the value contextConfigLocation. It would also have a param-value element containing the path to your configuration file. For example, you can change the default name and location of the configuration file to /WEB-INF/config/simple-config.xml by using this init-param element.

```xml
<servlet>
   <servlet-name>springmvc</servlet-name>
   <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>

   <init-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>/WEB-INF/config/simple-config.xml</param-value>
   </init-param>
   <load-on-startup>1</load-on-startup>
</servlet>
```

In the preceding example, all requests starting with /example will be handled by the DispatcherServlet instance named example. In a Servlet 3.0+ environment, you also have the option of configuring the Servlet container programmatically.

```java
public class MyWebApplicationInitializer implements WebApplicationInitializer {
    @Override
    public void onStartup(ServletContext container) {
        ServletRegistration.Dynamic registration = container.addServlet("dispatcher", new DispatcherServlet());
        registration.setLoadOnStartup(1);
        registration.addMapping("/example/*");
    }
}
```

`WebApplicationInitializer` is an interface provided by Spring MVC that ensures your code-based configuration is detected and automatically used to initialize any Servlet 3 container. An abstract base class implementation of this interace named `AbstractDispatcherServletInitializer` makes it even easier to register the DispatcherServlet by simply specifying its servlet mapping.The above is only the first step in setting up Spring Web MVC. You now need to configure the various beans used by the Spring Web MVC framework (over and above the DispatcherServlet itself).

In the Web MVC framework, each DispatcherServlet has its own WebApplicationContext, which inherits all the beans already defined in the root WebApplicationContext. These inherited beans can be overridden in the servlet-specific scope, and you can define new scope-specific beans local to a given Servlet instance.The WebApplicationContext is an extension of the plain ApplicationContext that has some extra features necessary for web applications. It differs from a normal ApplicationContext in that it is capable of resolving themes and that it knows which Servlet it is associated with (by having a link to the ServletContext). The WebApplicationContext is bound in the ServletContext, and by using static methods on the RequestContextUtils class you can always look up the WebApplicationContext if you need access to it.

DispatcherServlet <--------------------------------------->WebApplicationContext <-------------------------------------------------------->WebApplicationContext(s)
(awaiting incoming HttpServletRequests) (contains controllers,view resolvers,locale resolvers and other web-related beans) (contains middle-tier services,datasources)

Upon initialization of a DispatcherServlet, Spring MVC looks for a file named `[servlet-name]-servlet.xml` in the WEB-INF directory of your web application and creates the beans defined there, overriding the definitions of any beans defined with the same name in the global scope.

Spring MVC web application can have more than one DispatcherServlets.Each DispatcherServlet has to operate in its own namespace. It has to load its own ApplicationContext with mappings, handlers, etc.Only the root application context will be shared among these Servlets.

_Special Bean Types_:- The Spring DispatcherServlet uses special beans to process requests and render the appropriate views/responses. These beans are part of Spring MVC. You can choose which special beans to use by simply configuring one or more of them in the WebApplicationContext. However, you don’t need to do that initially since Spring MVC maintains a list of default beans to use if you don’t configure any.
By special beans we mean Spring-managed Object instances that implement framework contracts. Those usually come with built-in contracts, but you can customize their properties and extend or replace them.

1. HandlerMapping - Map a request to a handler along with a list of interceptors for pre- and post-processing. The mapping is based on some criteria, the details of which vary by HandlerMapping implementation.The two main HandlerMapping implementations are RequestMappingHandlerMapping (which supports @RequestMapping annotated methods) and SimpleUrlHandlerMapping (which maintains explicit registrations of URI path patterns to handlers).
2. HandlerAdapter - Help the DispatcherServlet to invoke a handler mapped to a request, regardless of how the handler is actually invoked. For example, invoking an annotated controller requires resolving annotations. The main purpose of a HandlerAdapter is to shield the DispatcherServlet from such details.
3. HandlerExceptionResolver- Strategy to resolve exceptions, possibly mapping them to handlers, to HTML error views, or other targets.
4. ViewResolver - Resolve logical String-based view names returned from a handler to an actual View with which to render to the response.
5. LocaleResolver, LocaleContextResolver - Resolve the Locale a client is using and possibly their time zone, in order to be able to offer internationalized views.
6. ThemeResolver - Resolve themes your web application can use — for example, to offer personalized layouts. See Themes.
7. MultipartResolver - Abstraction for parsing a multi-part request (for example, browser form file upload) with the help of some multipart parsing library.
8. FlashMapManager - Store and retrieve the input and the output FlashMap that can be used to pass attributes from one request to another, usually across a redirect.

`Default DispatcherServlet Configuration` - For each special bean the DispatcherServlet maintains a list of implementations to use by default. This information is kept in the file DispatcherServlet.properties in the package org.springframework.web.servlet.
All special beans have some reasonable defaults of their own. Sooner or later though you’ll need to customize one or more of the properties these beans provide. For example it’s quite common to configure an InternalResourceViewResolver settings its prefix property to the parent location of view files.Once you configure a special bean such as an InternalResourceViewResolver in your WebApplicationContext, you effectively override the list of default implementations that would have been used otherwise for that special bean type. For example if you configure an InternalResourceViewResolver, the default list of ViewResolver implementations is ignored.

_DispatcherServlet Processing Sequence_ - After you set up a DispatcherServlet, and a request comes in for that specific DispatcherServlet, the DispatcherServlet starts processing the request as follows:

1. The WebApplicationContext is searched for and bound in the request as an attribute that the controller and other elements in the process can use. It is bound by default under the key DispatcherServlet.WEB_APPLICATION_CONTEXT_ATTRIBUTE.
2. The locale resolver is bound to the request to enable elements in the process to resolve the locale to use when processing the request (rendering the view, preparing data, and so on). If you do not need locale resolving, you do not need it.
3. The theme resolver is bound to the request to let elements such as views determine which theme to use. If you do not use themes, you can ignore it.
4. If you specify a multipart file resolver, the request is inspected for multiparts; if multiparts are found, the request is wrapped in a MultipartHttpServletRequest for further processing by other elements in the process.
5. An appropriate handler is searched for. If a handler is found, the execution chain associated with the handler (preprocessors, postprocessors, and controllers) is executed in order to prepare a model or rendering.
6. If a model is returned, the view is rendered. If no model is returned, (may be due to a preprocessor or postprocessor intercepting the request, perhaps for security reasons), no view is rendered, because the request could already have been fulfilled.

Handler exception resolvers that are declared in the WebApplicationContext pick up exceptions that are thrown during processing of the request. Using these exception resolvers allows you to define custom behaviors to address exceptions.
The Spring DispatcherServlet also supports the return of the last-modification-date, as specified by the Servlet API. The process of determining the last modification date for a specific request is straightforward: the DispatcherServlet looks up an appropriate handler mapping and tests whether the handler that is found implements the LastModified interface. If so, the value of the long getLastModified(request) method of the LastModified interface is returned to the client.

You can customize individual DispatcherServlet instances by adding Servlet initialization parameters ( init-param elements) to the Servlet declaration in the web.xml file.

**Controllers**:- Controllers provide access to the application behavior that you typically define through a service interface. Controllers interpret user input and transform it into a model that is represented to the user by the view. Spring implements a controller in a very abstract way, which enables you to create a wide variety of controllers.
In Spring MVC, controllers are just classes with methods that are annotated with `@Controller` or extends `Controller interface` to declare the kind of requests they’ll handle.A component that handles incoming requests.

`Legacy Controller (implements Controller interface)`:- Used before annotations. Mapping was defined in XML, not on the controller class.Controller is an interface in Spring MVC. It receives HttpServletRequest and HttpServletResponse in web app just like an HttpServlet, but it is able to participate in an MVC flow.Controllers are similar to a Struts Action in a Struts based Web application.
Spring recommends that the implementation of Controller interface should be a reusable, thread-safe class, capable of handling multiple HTTP requests throughout the lifecycle of an application.It is preferable to implement Controller by using a JavaBean.Controller interprets user input and transforms it into a model. The model is represented to the user by a view.
Spring implements a controller in a very generic way. This enables us to create a wide variety of controllers.

After a DispatcherServlet has received a request and has done its work to resolve locales, and suchlike, it then tries to resolve a Controller, using a HandlerMapping. When a Controller has been found to handle the request, the handleRequest method of the located Controller will be invoked; the located Controller is then responsible for handling the actual request and — if applicable — returning an appropriate ModelAndView. So actually, this method is the main entry point for the DispatcherServlet which delegates requests to controllers.
So basically any direct implementation of the Controller interface just handles HttpServletRequests and should return a ModelAndView, to be further interpreted by the DispatcherServlet. Any additional functionality such as optional validation, form handling, etc. should be obtained through extending AbstractController or one of its subclasses.

```java
public interface Controller{
    ModelandView handleRequest(HttpServletRequest req,HttpServletResponse res)
}
```

```java
public class HomeController implements Controller{

   @Override
   ModelandView handleRequest(HttpServletRequest req,HttpServletResponse res){
   ModelandView mav= new ModelandView();
   mav.setViewName("/home")

   return mav;
 }
}

public class UserController extends MultiActionController {

    public ModelAndView list(HttpServletRequest req, HttpServletResponse res) {
        return new ModelAndView("user-list");
    }

    public ModelAndView add(HttpServletRequest req, HttpServletResponse res) {
        return new ModelAndView("user-add");
    }
}
```

`Defining a controller with @Controller`:- Spring 2.5 introduced an annotation-based programming model for MVC controllers that uses annotations such as @RequestMapping, @RequestParam, @ModelAttribute, and so on. This annotation support is available for both Servlet MVC and Portlet MVC. Controllers implemented in this style do not have to extend specific base classes or implement specific interfaces. Furthermore, they do not usually have direct dependencies on Servlet or Portlet APIs, although you can easily configure access to Servlet or Portlet facilities.
The @Controller annotation indicates that a particular class serves the role of a controller. Spring does not require you to extend any controller base class or reference the Servlet API. However, you can still reference Servlet-specific features if you need to.

The @Controller annotation acts as a stereotype for the annotated class, indicating its role. The dispatcher scans such annotated classes for mapped methods and detects @RequestMapping annotations.Classes annotated with the @Controller, handle HTTP requests and return responses. They can contain methods that process input and return view names with model data through ModelAndView objects or String view names.

```java
@Controller
public class HelloWorldController {

}
```

You can define annotated controller beans explicitly, using a standard Spring bean definition in the dispatcher’s context. However, the @Controller stereotype also allows for autodetection, aligned with Spring general support for detecting component classes in the classpath and auto-registering bean definitions for them.
To enable autodetection of such annotated controllers, you add component scanning to your configuration.Add the controller in the controller subpackage so that it is picked up by the @ComponentScan annotation: Use the spring-context schema as shown in the following XML snippet:

```xml
<context:component-scan base-package="com.kipcollo.conroller"/>
```

One of the advantages of using the Controller annotation type is that a controller class can contain multiple request-handling methods.
The spring-test module offers first class support for testing annotated controllers.

**Handler Mapping**:- The mechanism that decides which controller method handles which URL.It maps incoming HTTP requests to specific handler classes or handler methods within a controller.
In previous versions of Spring, users were required to define one or more HandlerMapping beans in the web application context to map incoming web requests to appropriate handlers.With the introduction of annotated controllers, you generally don’t need to do that because the RequestMappingHandlerMapping automatically looks for `@RequestMapping` annotations on all `@Controller` beans.

`Using xml`:-

```xml
<bean id="userController" class="com.example.UserController"/>
<bean class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="mappings">
        <props>
            <prop key="/user/list">userController</prop>
            <prop key="/user/add">userController</prop>
        </props>
    </property>
</bean>
```

`Using Annotations`:- In Spring MVC, we use @RequestMapping annotation to map a web request to either a class or a handler method.In @RequestMapping we can specify the path of URL as well as HTTP method like- GET, PUT, POST etc.@RequestMapping also supports specifying HTTP Headers as attributes.We can also map different media types produced by a controller in @RequestMapping. We use HTTP Header Accepts for this purpose.
You can use the @RequestMapping annotation to map requests to controllers methods. It has various attributes to match by URL, HTTP method, request parameters, headers, and media types. You can use it at the class level to express shared mappings or at the method level to narrow down to a specific endpoint mapping.
A @RequestMapping on the class level is not required. Without it, all paths are simply absolute, and not relative.

All modern annotations:

1. @RequestMapping
2. @GetMapping
3. @PostMapping
4. @PutMapping
5. @DeleteMapping
6. @PatchMapping

- @RequestMapping - Annotation for mapping web requests onto methods in request-handling classes with flexible method signatures.Both Spring MVC and Spring WebFlux support this annotation.Can be used both at the class and at the method level.Cannot be used in conjunction with other @RequestMapping annotations that are declared on the same element (class, interface, or method)
  1. String[] consumes- Narrows the primary mapping by media types that can be consumed by the mapped handler.
  2. String[] headers - The headers of the mapped request, narrowing the primary mapping.
  3. RequestMethod[] method - The HTTP request methods to map to, narrowing the primary mapping: GET, POST, HEAD, OPTIONS, PUT, PATCH, DELETE, TRACE.
  4. String name - Assign a name to this mapping.
  5. String[] params - The parameters of the mapped request, narrowing the primary mapping.
  6. String[] path - The path mapping URIs — for example, "/profile".
  7. String[] produces - Narrows the primary mapping by media types that can be produced by the mapped handler.
  8. String[] value - The path mapping URIs — for example, "/profile".

```java
@Controller
@RequestMapping("/api")//class level
public class Customer {

    @RequestMapping("/home")// Method level
    public String hello(){
        return "home";
    }

    @RequestMapping(value={"/student","/teacher"},//Multiple URI
         method=RequestMethod.GET//HTTP Methods
         produces={MediaType.APPLICATION_XML_VALUE,MediaType.APPLICATION_JSON_VALUE},
         consumes=MediaType.APPLICATION_XML_VALUE)
    public Student getStudent(){
        Student student = new Student(1, "Collins", "Finalist");
        return student;
    }
}
```

```java
@RequestMapping(value = "/home", method = RequestMethod.GET)

@PostMapping(value="/save", consumes="application/json", produces="application/json")
public User save(@RequestBody User user) { }

@RequestMapping(value="/info", method={RequestMethod.GET, RequestMethod.POST},headers = "Accept=application/json")
public String info() { }
```

- @PostMapping - Annotation for mapping HTTP POST requests onto specific handler methods.Is a composed annotation that acts as a shortcut for @RequestMapping(method = RequestMethod.POST).It maps HTTP POST requests to specific handler methods and is ideally used to create new resources and form submissions.
- @PutMapping - Annotation for mapping HTTP PUT requests onto specific handler methods.Is a composed annotation that acts as a shortcut for @RequestMapping(method = RequestMethod.PUT).It maps HTTP PUT requests to specific handler methods and is ideally used to update existing resources.
- @RequestAttribute - Annotation to bind a method parameter to a request attribute.
- @GetMapping - Annotation for mapping HTTPET requests onto specific handler methods. Is a composed annotation that acts as a shortcut for @RequestMapping(method = RequestMethod.GET).It maps HTTP GET requests to specific handler methods and is ideally used for read/retrieve operations.Supports all @RequestMapping attributes.
- @DeleteMapping - Annotation for mapping HTTP DELETE requests onto specific handler methods.IIs a composed annotation that acts as a shortcut for @RequestMapping(method = RequestMethod.DELETE).It maps HTTP DELETE requests to specific handler methods and is ideally used to remove resources.
- @PatchMapping - Annotation for mapping HTTP PATCH requests onto specific handler methods.IIs a composed annotation that acts as a shortcut for @RequestMapping(method = RequestMethod.PATCH).It maps HTTP PATCH requests to specific handler methods and is ideally used to update and process resources partially.

_URI Template Patterns_ - URI templates can be used for convenient access to selected parts of a URL in a @RequestMapping method.
A URI Template is a URI-like string, containing one or more variable names. When you substitute values for these variables, the template becomes a URI. The proposed RFC for URI Templates defines how a URI is parameterized.

In Spring MVC you can use the `@PathVariable annotation` on a method argument to bind it to the value of a URI template variable:

```java
@RequestMapping(value="/owners/{ownerId}", method=RequestMethod.GET)
public String findOwner(@PathVariable String ownerId, Model model) {}
```

To process the @PathVariable annotation, Spring MVC needs to find the matching URI template variable by name. You can specify it in the annotation:

```java
public String findOwner(@PathVariable("ownerId") String theOwner, Model model) {}
```

A method can have any number of @PathVariable annotations:

```java
@RequestMapping(value="/owners/{ownerId}/pets/{petId}", method=RequestMethod.GET)
public String findPet(@PathVariable String ownerId, @PathVariable String petId, Model model) {}
```

When a @PathVariable annotation is used on a Map<String, String> argument, the map is populated with all URI template variables.

_Defining @RequestMapping handler methods_:- An @RequestMapping handler method can have a very flexible signatures.Most arguments can be used in arbitrary order with the only exception of `BindingResult` arguments.

Note:- Spring 3.1 introduced a new set of support classes for @RequestMapping methods called `RequestMappingHandlerMapping` and `RequestMappingHandlerAdapter` respectively.They are recommended for use and even required to take advantage of new features in Spring MVC 3.1 and going forward. The new support classes are enabled by default from the MVC namespace and with use of the MVC Java config but must be configured explicitly if using neither.

Supported method argument types - The following are the supported method arguments:

1. Request or response objects (Servlet API). Choose any specific request or response type, for example ServletRequest or HttpServletRequest.
2. Session object (Servlet API): of type HttpSession. An argument of this type enforces the presence of a corresponding session. As a consequence, such an argument is never null.
3. java.util.Locale for the current request locale, determined by the most specific locale resolver available, in effect, the configured LocaleResolver in a Servlet environment.
4. @PathVariable annotated parameters for access to URI template variables.
5. org.springframework.http.HttpMethod for the HTTP request method.
6. java.io.OutputStream / java.io.Writer for generating the response’s content. This value is the raw OutputStream/Writer as exposed by the Servlet API.
7. java.security.Principal containing the currently authenticated user.
8. @MatrixVariable annotated parameters for access to name-value pairs located in URI path segments.
9. @RequestParam annotated parameters for access to specific Servlet request parameters. Parameter values are converted to the declared method argument type.

- A request-handling method can return one of these objects:-
  1. A ModelAndView object
  2. A Model object
  3. A Map containing the attributes of the model
  4. A View object
  5. A String representing the logical view name
  6. void
  7. An HttpEntity or ResponseEntity object to provide access to the Servlet response HTTP headers and contents
  8. A Callable
  9. A DeferredResult
  10. Any other return type. In this case, the return value will be considered a model attribute to be exposed to the view

Spring MVC creates a `Model instance` every time a request-handling method is invoked, whether or not you’ll use the instance in your method. The main purpose of having a Model is for adding attributes that will be displayed in the view.

```java
model.addAttribute("product", product);
```

The `Errors` or `BindingResult` parameters have to follow the model object that is being bound immediately as the method signature might have more that one model object and Spring will create a separate BindingResult instance for each of them so the following sample won’t work:

```java
@RequestMapping(method = RequestMethod.POST)
public String processSubmit(@ModelAttribute("pet") Pet pet, Model model, BindingResult result) { ... }
```

Note, that there is a Model parameter in between Pet and BindingResult. To get this working you have to reorder the parameters as follows:

```java
@RequestMapping(method = RequestMethod.POST)
public String processSubmit(@ModelAttribute("pet") Pet pet, BindingResult result, Model model) { ... }
```

`@ModelAttribute on a method`:- The @ModelAttribute annotation can be used on methods or on method arguments.Binds a method parameter or method return value to a named model attribute and automatically populates the object with data from the form submissions.
An @ModelAttribute on a method indicates the purpose of that method is to add one or more model attributes. Such methods support the same argument types as @RequestMapping methods but cannot be mapped directly to requests. Instead @ModelAttribute methods in a controller are invoked before @RequestMapping methods, within the same controller.

```java
// Add one attribute
// The return value of the method is added to the model under the name "account"
// You can customize the name via @ModelAttribute("myAccount")
@ModelAttribute
public Account addAccount(@RequestParam String number) {
    return accountManager.findAccount(number);
}

// Add multiple attributes
@ModelAttribute
public void populateModel(@RequestParam String number, Model model) {
    model.addAttribute(accountManager.findAccount(number));
    // add more ...
}
```

@ModelAttribute methods are used to populate the model with commonly needed attributes for example to fill a drop-down with states or with pet types, or to retrieve a command object like Account in order to use it to represent the data on an HTML form.

A controller can have any number of @ModelAttribute methods. All such methods are invoked before @RequestMapping methods of the same controller.@ModelAttribute methods can also be defined in an @ControllerAdvice-annotated class and such methods apply to many controllers.
The @ModelAttribute annotation can be used on @RequestMapping methods as well. In that case the return value of the @RequestMapping method is interpreted as a model attribute rather than as a view name. The view name is derived from view name conventions instead much like for methods returning void.

- `Passing model data to the view`: The method is given a `Model` as a parameter so that it can populate the model with the data list it retrieves.
  The Model is essentially a map (that is, a collection of key-value pairs) that will be handed off to the view so that the data can be rendered to the client. When addAttribute() is called without specifying a key, the key is inferred from the type of object being set as the value.

```java
@Controller
@RequestMapping("/students")
public class HomeController{

   @RequestMapping(method=GET)
   public String students(Model model){
      model.addAttribute("key",value)
      return "students";
 }
}
```

Likewise, if you’d prefer to work with a non-Spring type, you can ask for a java.util.Map instead of Model.

```java
public String students(Map model)
```

Now that there’s data in the model,when the view is a JSP, the model data is copied into the request as request attributes.
Therefore, the .jsp file can use JavaServer Pages Standard Tag Library’s (JSTL) <c:forEach> tag to render the list.

- _Accepting request input_: Spring MVC provides several ways that a client can pass data into a controller’s handler method. These include
  1. Query parameters
  2. Form parameters
  3. Path variables

Taking query parameters - Query parameters are a common way to pass information to a controller in a request.Query strings are used to extract the query string data from uri.In query string data is optional,if you will not send then default value will be used.

- `@PathVariable Annotation` which indicates that a method parameter should be bound to a URI template variable.Extracts values from URL template variables, and binds them to the method parameters.It can be used to make dynamic URLs.
  Here’s a handler method that uses placeholders to accept a Spittle ID as part of the path:

```java
@RequestMapping(value="/{spittleId}", method=RequestMethod.GET)
public String spittle(@PathVariable("spittleId") long spittleId,Model model) {
   model.addAttribute(spittleRepository.findOne(spittleId));
   return "spittle";
}
```

Taking input via path parameters:- Used to etract uri path data from uri.Data is mandatory,if you will not send data 404 error is thrown.
To accommodate path variables, Spring MVC allows for placeholders in an @RequestMapping path. The placeholders are names surrounded by curly braces ({ and }). Although all the other parts of the path need to match exactly for the request to be handled, the placeholder can carry any value.

- `@RequestParam Annotation` indicates that a method parameter should be bound to a web request parameter.Binds request parameters to the method parameters and extracts query parameters from the URL. It can handle multiple parameter types. It supports the following attributes:-
  1. required: Specifies if the parameter is mandatory
  2. defaultValue: Default value if the parameter is missing
  3. value/name: Parameter name

```java
@RequestMapping(method=RequestMethod.GET)
public List<Spittle> spittles(
      @RequestParam(name="max",required=false,default="10") long max,
      @RequestParam("count") int count) {
   return spittleRepository.findSpittles(max, count);
}
```

Query parameters and path parameters are fine for passing small amounts of data on a request. But often you need to pass a lot of data (perhaps data coming from a form submission), and query parameters are too awkward and limited for that.

- Processing forms: Web applications typically do more than just push content out to the user. Most also let users participate in the conversation by filling out forms and submitting data back into the application. Spring MVC controllers are well-suited for form processing as well as serving content.
  There are two sides to working with forms: displaying the form and processing the data the user submits from the form.

```java
@RequestMapping(value="/register", method=GET)
public String showRegistrationForm() {
   return "registerForm";
}
```

Because the view name is registerForm, you’ll need a JSP named registerForm.jsp. This JSP must include an HTML <form> where the user will enter information to sign up with the application.

- Writing a form-handling controller: When processing the POST request from the registration form, the controller needs to accept the form data and save the form data. Finally, in order to prevent a duplicate submission (such as might happen if the user clicked their browser’s Refresh button), it should redirect the browser.
  As part of that POST request, user information is passed as parameters on the request to simulate a form being submitted.

When handling a POST request, it’s usually a good idea to send a redirect after the POST has completed processing so that a browser refresh won’t accidentally submit the form a second time.

`@RequestHeader`binds HTTP request header to method parameter and is useful when extracting specific headers.Request headers can be marked as required or optional and support default values.

```java
@GetMapping
public String getHeaders(@RequestHeader("user-agent") String userAgent){
    return "User-agent: " + userAgent;
}
```

_SessionAttributes_ specifies attributes that are stored in the session,which enables maintaining the sate between requests.It is used for multi-step forms and session-bound tasks.

```java
@Controller
@SessionAttribute
public class UserController{}
```

_CookieValue_ binds cookie values to handler method parameters.It supports following attributes:-

- required - specifies if cookie is mandatory.
- defaultValue - Default value if cookie is missing.
- name/value - Cookie name.

`Validation, Data Binding, and Type Conversion` - There are pros and cons for considering validation as business logic, and Spring offers a design for validation and data binding that does not exclude either one of them. Specifically, validation should not be tied to the web tier and should be easy to localize, and it should be possible to plug in any available validator. Considering these concerns, Spring provides a Validator contract that is both basic and eminently usable in every layer of an application.

Data binding is useful for letting user input be dynamically bound to the domain model of an application (or whatever objects you use to process user input). Spring provides the aptly named DataBinder to do exactly that. The Validator and the DataBinder make up the validation package, which is primarily used in but not limited to the web layer.

The BeanWrapper is a fundamental concept in the Spring Framework and is used in a lot of places. However, you probably do not need to use the BeanWrapper directly. Because this is reference documentation, however, we feel that some explanation might be in order. We explain the BeanWrapper in this chapter, since, if you are going to use it at all, you are most likely do so when trying to bind data to objects.

Spring’s DataBinder and the lower-level BeanWrapper both use PropertyEditorSupport implementations to parse and format property values. The PropertyEditor and PropertyEditorSupport types are part of the JavaBeans specification and are also explained in this chapter. Spring’s core.convert package provides a general type conversion facility, as well as a higher-level format package for formatting UI field values. You can use these packages as simpler alternatives to PropertyEditorSupport implementations. They are also discussed in this chapter.

Spring supports Java Bean Validation through setup infrastructure and an adaptor to Spring’s own Validator contract. Applications can enable Bean Validation once globally, as described in Java Bean Validation, and use it exclusively for all validation needs. In the web layer, applications can further register controller-local Spring Validator instances per DataBinder, as described in Configuring a DataBinder, which can be useful for plugging in custom validation logic.
Resources

- Validating forms: You can take advantage of Spring’s support for the Java Validation API (a.k.a. JSR-303). Starting with Spring 3.0, Spring supports the Java Validation API in Spring MVC. No extra configuration is required to make Java Validation work in Spring MVC. You just need to make sure an implementation of the Java API, such as Hibernate Validator, is in the project’s classpath.
  The Java Validation API defines several annotations that you can put on properties to place constraints on the values of those properties. All of these annotations are in the javax.validation.constraints package.
  The controller is annotated with @Valid to indicate to Spring that the command object has validation constraints that should be enforced.
  @ModelAttribute - Annotation that binds a method parameter or method return value to a named model attribute, exposed to a web view.Binds a method parameter or method return value to a named model attribute and automatically populates the object with data from the form submissions.

Validation ensures:

1. Data integrity in your APIs.
2. Better user experience with meaningful error messages.
3. Reduced bugs in the business logic.

Handle Errors with @ExceptionHandler:- Customize error responses for invalid data.

```java
@ControllerAdvice
public class GlobalExceptionHandler{
   @ExceptionHandler(MethodArgumentNotValidException.class)
   public ResponseEntity<Map<String,String>> handleValidationExceptions(@MethodArgumentNotValidException ex){
      Map<String,String> errors = new HashMap<>();
      ex.getBindingResult().getFieldErrors().forEach(error -> errors.put(
         error.getField(), error.getDefaultMessage()
      ));
      return new ResponseEntity<>(errors,HttpStatus.BAD_REQUEST);
   }
}
```

Extracts validation errors and returns them as a structured JSON response.

- Best Practices for Validation
  1.  Validate at the DTO level using annotations.
  2.  Use custom constraints for specific requirements.
  3.  Handle exceptions globally with @ControllerAdvice.
  4.  Avoid mixing validation logic with business logic.

Bean Validation:- Bean Validation provides a common way of validation through constraint declaration and metadata for Java applications. To use it, you annotate domain model properties with declarative validation constraints which are then enforced by the runtime. There are built-in constraints, and you can also define your own custom constraints.

```java
public class User{
    @NotNull
    private String username;
    @NotNull
    private String password
}
---
@RequestMapping("/user")
public String login(@Valid @ModelAttribute User user,BindingResult result,Model model){
    if(result.hasErrors()){
        model.addAttrribute("status","false");
        return user;
    }

    model.addAttribute("status","true");
    return user;
}

```

```jsp
<form action="<%=contextPath%>/sample/form" method="post">
    <c:if test="${status== false}">
        <p>Error</p>
    <c:if test="${status== true}">
        <p>Successful</p>
```

In Spring MVC framework we can use MultipartResolver interface to upload a file. We need to make configuration changes to make it work. After uploading the file, we have to create Controller handler method to process the uploaded file in application.

- _Reading Data from Request Body_:- Generally,HTTP request body will send data in from of POST method.ModelAttribute will take care of reading form data and bind to JavaBean,during binding,if any errors are found then `BindingResult` will be executed which will hold all errors details.

When a request hits i.e <http://localhost:8080/login.htm>,a new Servlet container is created and creates an object of DispatcherSevlet class.DispatcherServlet always looks for <servlet-name>-servlet.xml file e.g dispatcher-servlet.xml and creates a spring container.In spring container there is controllers,viewresolver,handlermapping beans.

**VIEW RESOLVER(Rendering web views)**:- All MVC frameworks for web applications provide a way to address views. Spring provides view resolvers, which enable you to render models in a browser without tying you to a specific view technology. Out of the box, Spring enables you to use JSPs, Velocity templates and XSLT views, for example. See Chapter 18, View technologies for a discussion of how to integrate and use a number of disparate view technologies.
The two interfaces that are important to the way Spring handles views are ViewResolver and View. The ViewResolver provides a mapping between view names and actual views. The View interface
addresses the preparation of the request and hands the request over to one of the view technologies.Controllers populate the model with some data and then pass the model off to a view for rendering.
Decoupling request-handling logic in the controller from the view-rendering of a view is an important feature of Spring MVC. If the controller methods were directly responsible for producing HTML, it would be difficult to maintain and update the view without getting your hands dirty in request-handling logic. At most, the controller methods and view implementations should agree on the contents of the model; apart from that, they should keep an arms-length distance from each other.

Spring’s view resolvers helps Spring determine which actual view implementation it should use to render the model.
Spring MVC defines an interface named `ViewResolver` that looks a little something like this:

```java
public interface ViewResolver {
   View resolveViewName(String viewName, Locale locale)
      throws Exception;
}
```

The resolveViewName() method, when given a view name and a Locale, returns a View instance. View is another interface that looks like this:

```java
public interface View {
   String getContentType();
   void render(Map<String, ?> model,
      HttpServletRequest request,
      HttpServletResponse response) throws Exception;
}
```

The View interface’s job is to take the model, as well as the servlet request and response objects, and render output into the response.

Although you can write your own custom implementations of ViewResolver and View, and although there are some special cases where that’s necessary, typically you needn’t worry yourself with these interfaces.
Spring comes with 13 view resolvers to translate logical view names into physical view implementations:-

1. BeanNameViewResolver - Resolves views as beans in the Spring application context whose ID is the same as the view name.
2. ContentNegotiatingViewResolver - Resolves views by considering the content type desired by the client and delegating to another view resolver that can produce that type.
3. FreeMarkerViewResolver - Resolves views as FreeMarker templates.
4. InternalResourceViewResolver - Resolves views as resources internal to the web application (typically JSPs).
5. JasperReportsViewResolver - Resolves views as JasperReports definitions.
6. ResourceBundleViewResolver - Resolves views from a resource bundle (typically a properties file).
7. TilesViewResolver - Resolves views as Apache Tile definitions, where the tile ID is the same as the view name. Note that there are two different TilesViewResolver implementations, one each for Tiles 2.0 and Tiles 3.0.
8. UrlBasedViewResolver - Resolves views directly from the view name, where the view name matches the name of a physical view definition.
9. VelocityLayoutViewResolver - Resolves views as Velocity layouts to compose pages from different Velocity templates.
10. VelocityViewResolver - Resolves views as Velocity templates.
11. XmlViewResolver - Resolves views as bean definitions from a specified XML file. Similar to BeanNameViewResolver.
12. XsltViewResolver - Resolves views to be rendered as the result of an XSLT transformation.

Spring MVC is not used in developing web applications commonly nowadays coz:-

1. Web container is required.
2. Takes more processing time.
3. Not lightweight.

Market is using Javascript MVC frameworks to develop web applications instead of Java MVC e.g Angular,React,Vue.

**Locales**:- Most parts of Spring’s architecture support internationalization, just as the Spring web MVC framework does. `DispatcherServlet` enables you to automatically resolve messages using the client’s locale.This is done with `LocaleResolver` objects.
When a request comes in, the DispatcherServlet looks for a locale resolver, and if it finds one it tries to use it to set the locale. Using the `RequestContext.getLocale()` method, you can always retrieve the locale that was resolved by the locale resolver.

In addition to automatic locale resolution, you can also attach an interceptor to the handler mapping to change the locale under specific circumstances, for example, based on a parameter in the request.

Locale resolvers and interceptors are defined in the `org.springframework.web.servlet.i18n` package and are configured in your application context in the normal way.

**Spring’s multipart (file upload) support8**:- Spring’s built-in multipart support handles file uploads in web applications. You enable this multipart support with pluggable `MultipartResolver` objects, defined in the `org.springframework.web.multipart package`. Spring provides one MultipartResolver implementation for use with Commons FileUpload and another for use with Servlet 3.0 multipart request parsing.
By default, Spring does no multipart handling, because some developers want to handle multiparts themselves. You enable Spring multipart handling by adding a multipart resolver to the web application’s context. Each request is inspected to see if it contains a multipart. If no multipart is found, the request continues as expected. If a multipart is found in the request, the MultipartResolver that has been declared in your context is used. After that, the multipart attribute in your request is treated like any other attribute.

**CORS** - Spring MVC lets you handle CORS (Cross-Origin Resource Sharing).
For security reasons, browsers prohibit AJAX calls to resources outside the current origin. For example, you could have your bank account in one tab and evil.com in another. Scripts from evil.com should not be able to make AJAX requests to your bank API with your credentials — for example withdrawing money from your account.
Cross-Origin Resource Sharing (CORS) is a W3C specification implemented by most browsers that lets you specify what kind of cross-domain requests are authorized, rather than using less secure and less powerful workarounds based on IFRAME or JSONP.

**Models** -

**Configuring Spring MVC** - The MVC Java config and the MVC namespace provide similar default configuration that overrides the DispatcherServlet defaults. The goal is to spare most applications from having to having to create the same configuration and also to provide higher-level constructs for configuring Spring MVC that serve as a simple starting point and require little or no prior knowledge of the underlying configuration.
You can choose either the MVC Java config or the MVC namespace depending on your preference.

_MVC Java Config_ - To enable MVC Java config add the annotation @EnableWebMvc to one of your @Configuration classes:

```java
@Configuration
@EnableWebMvc
public class WebConfig {}
```

To achieve the same in XML use the mvc:annotation-driven element in your DispatcherServlet context (or in your root context if you have no DispatcherServlet context defined):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:mvc="http://www.springframework.org/schema/mvc"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/mvc
        http://www.springframework.org/schema/mvc/spring-mvc.xsd">

    <mvc:annotation-driven />

</beans>
```

The above registers a RequestMappingHandlerMapping, a RequestMappingHandlerAdapter, and an ExceptionHandlerExceptionResolver (among others) in support of processing requests with annotated controller methods using annotations such as @RequestMapping,@ExceptionHandler, and others.
It also enables the following:

1. Spring 3 style type conversion through a ConversionService instance in addition to the JavaBeans PropertyEditors used for Data Binding.
2. Support for formatting Number fields using the @NumberFormat annotation through the ConversionService.
3. Support for formatting Date, Calendar, Long, and Joda Time fields using the @DateTimeFormat annotation.
4. Support for validating @Controller inputs with @Valid, if a JSR-303 Provider is present on the classpath.
5. HttpMessageConverter support for @RequestBody method parameters and @ResponseBody method return values from @RequestMapping or @ExceptionHandler methods.This is the complete list of HttpMessageConverters set up by mvc:annotation-driven:
   - ByteArrayHttpMessageConverter converts byte arrays.
   - StringHttpMessageConverter converts strings.
   - ResourceHttpMessageConverter converts org.springframework.core.io.Resource for all media types. to/from
   - SourceHttpMessageConverter converts to/from a javax.xml.transform.Source.
   - FormHttpMessageConverter converts form data to/from a MultiValueMap<String,String>.
   - Jaxb2RootElementHttpMessageConverter converts Java objects to/from XML — added if JAXB2 is present and Jackson 2 XML extension is not present on the classpath.
   - MappingJackson2HttpMessageConverter converts to/from JSON — added if Jackson 2 is present on the classpath.
   - MappingJackson2XmlHttpMessageConverter converts to/from XML — added if Jackson 2 XML extension is present on the classpath.
   - AtomFeedHttpMessageConverter converts Atom feeds — added if Rome is present on the classpath.
   - RssChannelHttpMessageConverter converts RSS feeds — added if Rome is present on the classpath.

_Customizing the Provided Configuration_ - To customize the default configuration in Java you simply implement the WebMvcConfigurer interface or more likely extend the class WebMvcConfigurerAdapter and override the methods you need.

```java
@Configuration
@EnableWebMvc
public class WebConfig extends WebMvcConfigurerAdapter {
    @Override
    protected void addFormatters(FormatterRegistry registry) {
        // Add formatters and/or converters
    }
    @Override
    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        // Configure the list of HttpMessageConverters to use
    }
}
```

To customize the default configuration of <mvc:annotation-driven /> check what attributes and sub-elements it supports.

```xml
<mvc:annotation-driven conversion-service="conversionService">
    <mvc:message-converters>
        <bean class="org.example.MyHttpMessageConverter"/>
        <bean class="org.example.MyOtherHttpMessageConverter"/>
    </mvc:message-converters>
</mvc:annotation-driven>
```

`View Resolvers` - The MVC config simplifies the registration of view resolvers.

`Java Config`:- When web container starts,it will look for web.xml,if not found it looks for ServletContainerInitializer.This will internally call SpringServletContainerInitializer which internally calls WebApplicationInitializer then AbstractContextLoaderListener then AbstractDispatcherServletInitializer then AbstractAnnotationConfigDispatcherServletInitializer.

```java
import org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer;

public class SpittrWebAppInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {
   @Override
   protected String[] getServletMappings() {
      return new String[] { "/" };
   }
   @Override
   protected Class<?>[] getRootConfigClasses() {
      return new Class<?>[] { RootConfig.class };
   }

   @Override
   protected Class<?>[] getServletConfigClasses() {
      return new Class<?>[] { WebConfig.class };
   }
}
```

The first method, getServletMappings(), identifies one or more paths that DispatcherServlet will be mapped to. In this case, it’s mapped to /, indicating that it will be the application’s default servlet. It will handle all requests coming into the application.
Under the covers, AbstractAnnotationConfigDispatcherServletInitializer creates both a DispatcherServlet and a ContextLoaderListener. The @Configuration classes returned from getServletConfigClasses() will define beans for DispatcherServlet’s application context. Meanwhile, the @Configuration class’s returned getRootConfigClasses() will be used to configure the application context created by ContextLoaderListener.
In this case, your root configuration is defined in RootConfig, whereas DispatcherServlet’s configuration is declared in WebConfig.

`ENABLING SPRING MVC` - Just as there are several ways of configuring DispatcherServlet, there’s more than one way to enable Spring MVC components. Historically, Spring has been configured using XML, and there’s an <mvc:annotation-driven> element that you can use to enable annotation-driven Spring MVC.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
           http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd">

    <context:component-scan base-package="com.kipcollo.controller"/>

    <mvc:annotation-driven/>

    <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/jsp/"/>
        <property name="suffix" value=".jsp"/>
    </bean>

</beans>
```

This will work, and it will enable Spring MVC. But it leaves a lot to be desired:

1. No view resolver is configured. As such, Spring will default to using BeanNameViewResolver, a view resolver that resolves views by looking for beans whose
   ID matches the view name and whose class implements the View interface.
2. Component-scanning isn’t enabled. Consequently, the only way Spring will find any controllers is if you declare them explicitly in the configuration.
3. As it is, DispatcherServlet is mapped as the default servlet for the application and will handle all requests, including requests for static resources, such as images and stylesheets (which is probably not what you want in most cases).
   Therefore, you need to add a bit more configuration in WebConfig on top of this bare minimum Spring MVC configuration to make it useful.

```java
@Configuration
@EnableWebMvc
@ComponentScan("spitter.web")
public class WebConfig extends WebMvcConfigurerAdapter{

   @Bean
   public ViewResolver viewResolver() {
   InternalResourceViewResolver resolver = new InternalResourceViewResolver();
   resolver.setPrefix("/WEB-INF/views/");
   resolver.setSuffix(".jsp");
   resolver.setExposeContextBeansAsAttributes(true);
   return resolver;
}

   @Override
   public void configureDefaultServletHandling(
      DefaultServletHandlerConfigurer configurer) {
   configurer.enable();
   }
}
```

WebConfig class extends WebMvcConfigurerAdapter and overrides its configureDefaultServletHandling() method. By calling enable() on the given
DefaultServletHandlerConfigurer, you’re asking DispatcherServlet to forward requests for static resources to the servlet container’s default servlet and not to try to
handle them itself.

Applications can declare the infrastructure beans listed in Special Bean Types that are required to process requests. The DispatcherServlet checks the WebApplicationContext for each special bean. If there are no matching bean types, it falls back on the default types listed in DispatcherServlet.properties.

In most cases, the MVC Config is the best starting point. It declares the required beans in either Java or XML and provides a higher-level configuration callback API to customize it.Spring Boot relies on the MVC Java configuration to configure Spring MVC and provides many extra convenient options.
In Spring container there is:controllers,viewressolver,handler mapping.
The following example of the Java configuration registers and initializes the DispatcherServlet, which is auto-detected by the Servlet container

```java
public class MyWebApplicationInitializer implements WebApplicationInitializer {

 @Override
 public void onStartup(ServletContext servletContext) {

  // Load Spring web application configuration
  AnnotationConfigWebApplicationContext context = new AnnotationConfigWebApplicationContext();
  context.register(AppConfig.class);

  // Create and register the DispatcherServlet
  DispatcherServlet servlet = new DispatcherServlet(context);
  ServletRegistration.Dynamic registration = servletContext.addServlet("app", servlet);
  registration.setLoadOnStartup(1);
  registration.addMapping("/app/*");
 }
}
```

Spring Boot follows a different initialization sequence. Rather than hooking into the lifecycle of the Servlet container, Spring Boot uses Spring configuration to bootstrap itself and the embedded Servlet container. Filter and Servlet declarations are detected in Spring configuration and registered with the Servlet container.

Child container --Spring MVC related bean like Controller,RequestMapping classes,ViewResolver are created in child container.Will be created by DispatcherServlet with help of xml or Java config.
Container parent --Non-MVC classes e.g Service,DAO,Transaction will be created in Parent container.ContextLoaderListener is responsible for creating parent container with help of `applicationContext.xml`
If we create independent container then they can't share object,that's why we should go for hierarchial containers.If there are any non-MVC classes present in classpath,DispatcherServlet looks for ParentContainer,if it is created then only child container will be created.

`Context Hierarchy`:- DispatcherServlet expects a WebApplicationContext (an extension of a plain ApplicationContext) for its own configuration. WebApplicationContext has a link to the ServletContext and the Servlet with which it is associated. It is also bound to the ServletContext such that applications can use static methods on RequestContextUtils to look up the WebApplicationContext if they need access to it.

For many applications, having a single WebApplicationContext is simple and suffices. It is also possible to have a context hierarchy where one root WebApplicationContext is shared across multiple DispatcherServlet (or other Servlet) instances, each with its own child WebApplicationContext configuration.

The root WebApplicationContext typically contains infrastructure beans, such as data repositories and business services that need to be shared across multiple Servlet instances. Those beans are effectively inherited and can be overridden (that is, re-declared) in the Servlet-specific child WebApplicationContext, which typically contains beans local to the given Servlet.
When DispatcherServlet starts up, it creates a Spring application context and starts loading it with beans declared in the configuration files or classes that it’s given. With the getServletConfigClasses() method, you’ve asked that DispatcherServlet load its application context with beans defined in the WebConfig configuration class (using Java configuration).

WebApplicationContext is the child of plain ApplicationContext. It is used in web applications. It provides features to deal with web-related components like-controllers, view resolvers etc.A Web Application can have multiple WebApplicationContext to handle requests.Each DispatcherServlet is associated with one WebApplicationContext.
Creating a spring container.

```java
//Normal Container creation - Standalone apps:- Creating a container for standalone application:
ApplicationContext context= new XMLApplicationContext();
ApplicationContext context= new AnnotationConfigApplicationContext();
ApplicationContext context= new ClassPathXmlApplicationContext();

//Web Container Creation
ApplicationContext context= new XMLWebApplicationContext();
AnnotationConfigWebApplicationContext context = new AnnotationConfigWebApplicationContext();
```

But in Spring web applications, there’s often another application context. This other application context is created by ContextLoaderListener.Whereas DispatcherServlet is expected to load beans containing web components such as controllers, view resolvers, and handler mappings, ContextLoaderListener is expected to load the other beans in your application. These beans are typically the middle-tier and data-tier components that drive the back end of the application.
In case we have enabled annotations in Spring config file, it also scans the packages and configures any bean annotated with @Component, @Controller, @Repository or @Service annotations.
ContextLoaderListener is a listener to start up and shut down Spring’s root WebApplicationContext. ContextLoaderListener links the lifecycle of ApplicationContext to the lifecycle of the ServletContext. It automates the creation of ApplicationContext. It can also be used to define shared beans used across different spring contexts.

If an application context hierarchy is not required, applications can return all configuration through getRootConfigClasses() and null from getServletConfigClasses().
If an application context hierarchy is not required, applications may configure a “root” context only and leave the contextConfigLocation Servlet parameter empty.

```xml
<!--applicationContext.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">

    <context:component-scan base-package="com.kipcollo.service"/>
    <context:annotation-config/>

</beans>
```

```java
@Configuration
@ComponentScan(basePackages={"com.kipcollo.service"},excludeFilters={@Filter(type=FilterType.ANNOTATION, value=EnableWebMvc.class)})
public class RootConfig {
}
```

**VIEWS**:- One of the areas in which Spring excels is in the separation of view technologies from the rest of the MVC framework. For example, deciding to use Velocity or XSLT in place of an existing JSP is primarily a matter of configuration.

_JSP & JSTL_ - Spring provides a couple of out-of-the-box solutions for JSP and JSTL views. Using JSP or JSTL is done using a normal view resolver defined in the WebApplicationContext. Furthermore, of course you need to write some JSPs that will actually render the view.

`Creating JSP views`:- Spring supports JSP views in two ways:

- InternalResourceViewResolver can be used to resolve view names into JSP files. Moreover, if you’re using JavaServer Pages Standard Tag Library (JSTL)
  tags in your JSP pages, InternalResourceViewResolver can resolve view names into JSP files fronted by JstlView to expose JSTL locale and resource bundle
  variables to JSTL’s formatting and message tags.
- Spring provides two JSP tag libraries, one for form-to-model binding and one providing general utility features.

Whether or not you use JSTL or intend to use Spring’s JSP tag libraries, it’s important to configure a view resolver to resolve JSP views. Although a few of Spring’s other view resolvers could be used to map view names to JSP files, InternalResourceViewResolver is the simplest and most commonly used view resolver for this task.

`Configuring a JSP-ready view resolver`: Whereas some view resolvers, such as ResourceBundleViewResolver, directly map a logical view name to a specific implementation of the View interface, InternalResourceViewResolver takes a more indirect approach. It follows a convention whereby a prefix and a suffix are attached to the view name to determine the physical path to a view resource in the same web application.

As an example, consider the simple case where the logical view name is home. It’s a common practice to place JSP files under the web application’s WEB-INF folder to prevent direct access.
If you were to keep all your JSP files in /WEB-INF/views/, and if your home page JSP is named home.jsp, then you could derive the physical view path by prefixing the logical
view name home with /WEB-INF/views/ and adding a suffix of .jsp.

You can configure InternalResourceViewResolver to apply this convention when resolving views by configuring it with this @Bean-annotated method:

```java
@Bean
public ViewResolver viewResolver() {
   InternalResourceViewResolver resolver = new InternalResourceViewResolver();
   resolver.setPrefix("/WEB-INF/views/");
   resolver.setSuffix(".jsp");
   return resolver;
}
```

Optionally, if you prefer to use Spring’s XML-based configuration, you can configure InternalResourceViewResolver like this:

```xml
<bean id="viewResolver"
   class="org.springframework.web.servlet.view.InternalResourceViewResolver"
   p:prefix="/WEB-INF/views/"
   p:suffix=".jsp" />
```

With this configuration of InternalResourceViewResolver in place, you can expect it to resolve logical view names into JSP files such as this:

- home resolves to /WEB-INF/views/home.jsp
- productList resolves to /WEB-INF/views/productList.jsp
- books/detail resolves to /WEB-INF/views/books/detail.jsp

_Tiles_ - It is possible to integrate Tiles - just as any other view technology - in web applications using Spring.

_Velocity & FreeMarker_ - Velocity and FreeMarker are two templating languages that can be used as view technologies within Spring MVC applications.The languages are quite similar and serve similar needs.

_XSLT_ - XSLT is a transformation language for XML and is popular as a view technology within web applications. XSLT can be a good choice as a view technology if your application naturally deals with XML, or if your model can easily be converted to XML.

_Document views (PDF/Excel)_ - Returning an HTML page isn’t always the best way for the user to view the model output, and Spring makes it simple to generate a PDF document or an Excel spreadsheet dynamically from the model data. The document is the view and will be streamed from the server with the correct content type to (hopefully) enable the client PC to run their spreadsheet or PDF viewer application in response.
In order to use Excel views, you need to add the poi library to your classpath, and for PDF generation, the iText library.

_JasperReports_ - JasperReports ( http://jasperreports.sourceforge.net) is a powerful open-source reporting engine that supports the creation of report designs using an easily understood XML file format. JasperReports is capable of rendering reports in four different formats: CSV, Excel, HTML and PDF.

_Thymeleaf_ - Thymeleaf is a modern server-side Java template engine for both web and standalone environments, capable of processing HTML, XML, JavaScript, CSS and even plain text.The main goal of Thymeleaf is to provide an elegant and highly-maintainable way of creating templates. To achieve this, it builds on the concept of Natural Templates to inject its logic into template files in a way that doesn’t affect the template from being used as a design prototype. This improves communication of design and bridges the gap between design and development teams.
Thymeleaf has also been designed from the beginning with Web Standards in mind – especially HTML5 – allowing you to create fully validating templates if that is a need for you.

Out-of-the-box, Thymeleaf allows you to process six kinds of templates, each of which is called a Template Mode:- HTML,XML,TEXT,JAVASCRIPT,CSS,RAW.
There are two `markup template modes ( HTML and XML )`, three `textual template modes ( TEXT , JAVASCRIPT and CSS )` and a `no-op template mode ( RAW )`.
The HTML template mode will allow any kind of HTML input, including HTML5, HTML 4 and XHTML. No validation or well-formedness check will be performed, and template code/structure will be respected to the biggest possible extent in output.The XML template mode will allow XML input. In this case, code is expected to be well-formed – no unclosed tags, no unquoted attributes, etc – and the parser will throw exceptions if well-formedness violations are found. Note that no validation (against a DTD or XML Schema) will be performed.

`Standard Expression Syntax` -

- Simple expressions:
  1. Variable Expressions: ${...}
  2. Selection Variable Expressions: \*{...}
  3. Message Expressions: #{...}
  4. Link URL Expressions: @{...}
  5. Fragment Expressions: ~{...}

---

---

### Spring MVC REST

Starting with Spring 3.0, Spring introduced first-class support for creating REST APIs. And Spring’s REST implementation has continued to evolve through Spring.
The REST capabilities are provided by the Spring MVC module (same module that provides model-view-controller capabilities). It is not a JAX-RS implementation and can be seen as a Spring alternative to the JAX-RS standard.

Spring has long had some of the ingredients needed for exposing REST resources.Starting with version 3.0, however, Spring began adding enhancements to Spring MVC to provide first-class REST support.Spring supports the creation of REST resources in the following ways:

1. Controllers can handle requests for all HTTP methods, including the four primary REST methods: GET, PUT, DELETE, and POST. Spring 3.2 and higher also supports the PATCH method.
2. The @PathVariable annotation enables controllers to handle requests for parameterized URLs (URLs that have variable input as part of their path).
3. Resources can be represented in a variety of ways using Spring views and view resolvers, including View implementations for rendering model data as XML,JSON, Atom, and RSS.
4. The representation best suited for the client can be chosen using ContentNegotiatingViewResolver.
5. View-based rendering can be bypassed altogether using the @ResponseBody annotation and various HttpMethodConverter implementations.
6. Similarly, the @RequestBody annotation, along with HttpMethodConverter implementations, can convert inbound HTTP data into Java objects passed in to a controller’s handler methods.
7. Spring applications can consume REST resources using RestTemplate.

NOTE:- Although Spring supports a variety of formats for representing resources, you aren’t obligated to use them all when defining your REST API.JSON and XML are often sufficient representations expected by most clients.
Certainly, if you’ll be presenting content to be consumed by a human, you should probably support HTML formatted resources. Depending on the nature of the resource and the requirements of your application, you may even choose to present the resource as a PDF document or an Excel spreadsheet.For non-human consumers, such as other applications or code that invokes your REST endpoints, the leading choices for resource representation are XML and JSON.
It’s easy enough to support both of these options using Spring, so there’s no need to make a choice.

```
Request   ----->                        |<------> Handler Mapping
                 Dispatcher Servlet     |
                 (Front Controller)     |
Response  <-----                        |<-----> Rest Controller  <-------- > Service  <-----> Repository <------> Dtatabase

```

Spring offers two options to transform a resource’s Java representation into the representation that’s shipped to the client:

- `Content negotiation` — A view is selected that can render the model into a representation to be served to the client.
- `Message conversion` — A message converter transforms an object returned from the controller into a representation to be served to the client.

**Negotiating resource representation**:- When a controller’s handler method finishes, a logical view name is usually returned. If the method doesn’t directly return a logical view name (if the method returns void, for example), the logical view name is derived from the request’s URL. DispatcherServlet then passes the view name to a view resolver, asking it to help determine which view should render the results of the request.

In a human-facing web application, the view chosen is almost always rendered as HTML; view resolution is a one-dimensional activity. If the view name matches a view,then that’s the view you go with.When it comes to resolving view names into views that can produce resource representations, there’s an additional dimension to consider. Not only does the view need to match the view name, but the view also needs to be chosen to suit the client. If the client wants JSON data, then an HTML-rendering view won’t do—even if the view name matches.

Spring’s ContentNegotiatingViewResolver is a special view resolver that takes the content type that the client wants into consideration. In it’s simplest possible form, ContentNegotiatingViewResolver can be configured like this:

```java
@Bean
public ViewResolver cnViewResolver() {
return new ContentNegotiatingViewResolver();
}
```

A lot is going on in that simple bean declaration. Understanding how ContentNegotiatingViewResolver works involves getting to know the content-negotiation two-step:

1. Determine the requested media type(s).
2. Find the best view for the requested media type(s).

`DETERMINING THE REQUESTED MEDIA TYPES`:- The first step in the content-negotiation two-step is determining what kind of resource representation the client wants.
ContentNegotiatingViewResolver considers the Accept header and uses whatever media types it asks for, but only after it first looks at the URL’s file extension. If the URL has a file extension on the end, ContentNegotiatingViewResolver tries to figure out the desired type based on that extension. If the extension is .json, then the desired content type must be application/json. If it’s .xml, then the client is asking for application/xml. Of course, an .html extension indicates that the client wants the resource represented as HTML (text/html).

If the file extension doesn’t produce any usable clues for the media type, then the Accept header in the request is considered. In that case, the Accept header’s value indicates the MIME type(s) that the client wants; there’s no need to look it up. In the end, if there is no Accept header and the extension is no help, ContentNegotiatingViewResolver falls back to / as the default content type, meaning the client has to take whatever representation the server sends it.

Once a content type has been determined, it’s time for ContentNegotiatingViewResolver to resolve the logical view name into a View for rendering the model. Unlike Spring’s other view resolvers, ContentNegotiatingViewResolver doesn’t resolve views on its own. Instead, it delegates to other view resolvers, asking them to resolve the view.
ContentNegotiatingViewResolver asks the other view resolvers to resolve the logical view name into a view. Every view that’s resolved is added to a list of candidate views. With the candidate view list assembled, ContentNegotiatingViewResolver cycles through all the requested media types, trying to find a view from among the candidate views that produces a matching content type. The first match found is the one that’s used to render the model.

`INFLUENCING HOW MEDIA TYPES ARE CHOSEN`:-

The key benefit of using ContentNegotiatingViewResolver is that it layers REST resource representation on top of the Spring MVC with no change in controller code.The same controller method that serves human-facing HTML content can also serve JSON or XML to a non-human client.
Content negotiation is a convenient option when there’s a great deal of overlap between your human and non-human interfaces. In practice, though, human-facing views rarely deal at the same level of detail as a REST API. The benefit of ContentNegotiatingViewResolver isn’t realized when there isn’t much overlap between the human and non-human interfaces.
ContentNegotiatingViewResolver also has a serious limitation. As a ViewResolver implementation, it only has an opportunity to determine how a resource is rendered to a client. It has no say in what representations a controller can consume from the client. If the client is sending JSON or XML, then ContentNegotiatingViewResolver isn’t much help.

Because of these limitations, it is not generally preferred to use ContentNegotiatingViewResolver. Instead,I lean heavily toward using Spring’s message converters for producing resource representations.

**HTTP message converters**:- Message conversion is a more direct way to transform data produced by a controller into a representation that’s served to a client. When using message conversion,DispatcherServlet doesn’t bother with ferrying model data to a view. In fact, there is no model, and there is no view. There is only data produced by the controller and a resource representation produced when a message converter transforms that data.
Spring comes with a variety of message converters to handle the most common object-to-representation conversion needs.

1. AtomFeedHttpMessageConverter - Converts Rome Feed objects to and from Atom feeds (media type application/atom+xml).Registered if the Rome library is present on the classpath.
2. BufferedImageHttpMessageConverter - Converts BufferedImage to and from image binary data.
3. ByteArrayHttpMessageConverter - Reads and writes byte arrays. Reads from all media types (_/_), and writes as application/octet-stream.
4. FormHttpMessageConverter - Reads content as application/x-www-form-urlencoded into a MultiValueMap<String,String>. Also writes MultiValueMap<String,String> as application/x-www-form-urlencoded and MultiValueMap<String, Object> as multipart/form-data.
5. Jaxb2RootElementHttpMessage - ConverterReads and writes XML (either text/xml or application/xml) to and from JAXB2-annotated objects. Registered if JAXB v2 libraries are present on the classpath.
6. MappingJacksonHttpMessageConverter - Reads and writes JSON to and from typed objects or untyped HashMaps. Registered if the Jackson JSON library is present on the classpath.
7. MappingJackson2HttpMessageConverter - Reads and writes JSON to and from typed objects or untyped HashMaps. Registered if the Jackson 2 JSON library is present on the classpath.
8. MarshallingHttpMessageConverter - Reads and writes XML using an injected marshaler and unmarshaler. Supported (un)marshalers include Castor, JAXB2, JIBX, XMLBeans, and XStream.
9. ResourceHttpMessageConverter - Reads and writes org.springframework.core.io.Resource.
10. RssChannelHttpMessageConverter - Reads and writes RSS feeds to and from Rome Channel objects. Registered if the Rome library is present on the classpath.
11. SourceHttpMessageConverter - Reads and writes XML to and from javax.xml.transform.Source objects.
12. StringHttpMessageConverter - Reads all media types (_/_) into a String. Writes String to text/plain.
13. XmlAwareFormHttpMessageConverter - An extension of FormHttpMessageConverter that adds support for XML-based parts using a SourceHttpMessageConverter.

For example, suppose the client has indicated via the request’s Accept header that it can accept application/json. Assuming that the Jackson JSON library is in the application’s classpath, the object returned from the handler method is given to MappingJacksonHttpMessageConverter for conversion into a JSON representation to be returned to the client. On the other hand, if the request header indicates that the client prefers text/xml, then Jaxb2RootElementHttpMessageConverter is tasked with producing an XML response to the client.

Note that all but five of the HTTP message converters are registered by default, so no Spring configuration is required to use them. But you may need to add additional libraries to your application’s classpath to support them. For instance, if you want to use MappingJacksonHttpMessageConverter to convert JSON messages to and from Java objects, you’ll need to add the Jackson JSON Processor library to the classpath. Similarly, the JAXB library is required for Jaxb2RootElementHttpMessageConverter to convert messages between XML and Java objects. And the Rome library is required for AtomFeedHttpMessageConverter and RssChannelHttpMessageConverter when the message comes in Atom or RSS format.

**RESTful controllers** - REST APIs aren’t much different from websites. Both involve responding to HTTP requests. But the key difference is that instead of responding to those requests with HTML, as websites do, REST APIs typically respond with a data-oriented format such as JSON or XML.
Same annotations used in Spring MVC will still come in handy as you define your REST API.Spring MVC’s HTTP request-handling annotations:-

1. `@GetMapping` - HTTP GET requests.Used in reading resource data.
2. `@PostMapping` - HTTP POST requests. Used in creating a resource.
3. `@PutMapping` - HTTP PUT requests. Used for updating a resource.
4. `@PatchMapping` - HTTP PATCH requests. Used for updating a resource.
5. `@DeleteMapping` - HTTP DELETE requests. Used to delete a resource.
6. `@RequestMapping` - General-purpose request handling; HTTP method specified in the method attribute.

_Returning resource state in the Response body_:- Normally, when a handler method returns a Java object (anything other than String or an implementation of View), that object ends up in the model for rendering in the view. But if you’re going to employ message conversion, you need to tell Spring to skip the normal model/view flow and use a message converter instead. There are a handful of ways to do this, but the simplest is to annotate the controller method with `@ResponseBody`.
The `@ResponseBody annotation` tells Spring that you want to send the returned object as a resource to the client, converted into some representational form that the client can accept by bypassing the view resolution. More specifically, DispatcherServlet considers the request’s Accept header and looks for a message converter that can give the client the representation it wants.
@ResponseBody - Annotation that indicates a method return value should be bound to the web response body.Indicates that the method returns the data directly to the HTTP response body,bypassing the view resolution. This is used in RESTful APIs and can automatically serialize objects to JSON/XML.

```java
@RequestMapping(method=RequestMethod.GET,produces="application/json")
public @ResponseBody List<Spittle> spittles(){}
```

If the client’s Accept header specifies that the client will accept application/json, and if the Jackson JSON library is in the application’s classpath, then either `MappingJacksonHttpMessageConverter` or `MappingJackson2HttpMessageConverter` will be chosen (depending on which version of Jackson is in the classpath). The message converter will convert the Spittle list returned from the controller into a JSON document that will be written to the body of the response.

The @ResponseBody and @RequestBody annotations are powerful ways to engage Spring’s message converters when handling requests but if you’re writing a controller that has several methods, all of which should use message conversion, then those annotations get somewhat repetitive.

Spring 4.0 introduced the `@RestController annotation` to help with that. If you annotate your controller class with @RestController instead of @Controller, Spring applies message conversion to all handler methods in the controller. You don’t need to annotate each method with @ResponseBody.
@RestController - A convenience annotation that is itself annotated with @Controller and @ResponseBody.Used to develop RESTful web apps.Used to define a controller class that handles RESTful web services. It returns data directly (like JSON) instead of views,eliminating the need for @ResponseBody on each method.It is a specialized version of the @Controller that combines @Controller and @ResponseBody. It is specifically designed for RESTful web services where every method returns data rather than a view.

```java
@RestController
@RequestMapping("/spittles")
public class SpittleController {
    @RequestMapping(method=RequestMethod.GET,produces="application/json")
    public List<Spittle> spittles(){}

    @RequestMapping(method=RequestMethod.POST,consumes="application/json")
    public Spittle saveSpittle(@RequestBody Spittle spittle) {}
}
```

Neither of the handler methods are annotated with @ResponseBody. But because the controller is annotated with @RestController, the objects returned from those methods will still go through message conversion to produce a resource representation for the client.

The @ResponseBody annotation is helpful in transforming a Java object returned from a controller to a resource representation to send to the client.A good REST API does more than transfer resources between the client and server. It also gives the client additional metadata to help the client understand the resource or know what has just taken place in the request.

`ResponseEntity`:- Is an alternative to @ResponseBody, controller methods can return a ResponseEntity.ResponseEntity is an object that carries metadata (such as headers and the status code) about a response in addition to the object to be converted to a resource representation.Used to customize HTTP responses.
ResponseEntity represents the whole HTTP response,status code,headers and body.ResponseEntity is a generic type.Consequently,we can use any type as the response type.

```java
return new ResponseEntity<>("Custom header set",headers,HttpStatus.OK)
```

Furthermore,ResponseEntity provides two nested builder interfaces: HeadersBuilder and its subinterface, BodyBuilder.Therefore,we can access their capabilities through static methods of ResponseEntity.
The simplest case is a response with a body and HTTP 200 response code.

```java
return ResponseEntity.ok("Created user");
```

In addition,we can use the BodyBuilder status(HttpStatus status) and the BodyBuilder status(int status) methods to set any HTTP status.

```java
return ResponseEntity.status(HttpStatus.CREATED).body("User created");
return ResponseEntity.status(HttpStatus.CREATED).build();
```

We can also set custom headers:-

```java
return ResponseEntity.ok().header("Custom-Header","foo").body("User created");
```

Since BodyBuilder.body() returns a ResponseEntity instead of BodyBuilder, it should be last call.
NOTE: In HeaderBuilder we can't set any properties of the response body.

In addition to carrying response headers, a status code, and a payload, ResponseEntity implies the semantics of @ResponseBody, so the payload will be rendered into the response body just as if the method were annotated with @ResponseBody. There’s no need to annotate the method with @ResponseBody if it returns ResponseEntity.

_Receiving resource state in Request Body_:- A REST API can also receive resource representations from the client. It’d be inconvenient if your controller had to convert a JSON or XML representation sent from a client into an object it can use.

The `@RequestBody` tells Spring to find a message converter to convert a resource representation coming from a client into an object.Maps request JSON data to a Java object.
@RequestBody - Annotation indicating a method parameter should be bound to the body of the web request.Spring treats result of method as response.Converts response to JSON.Binds HTTP request body to method parameter and automatically deserialize JSON/XML. It is used in POST or PUT requests to read data sent by the client and supports content negotiations.

```java
@RequestMapping(method=RequestMethod.POST,consumes="application/json")
public ResponseEntity<User> saveUser(@RequestBody User user) {}
```

Taking query parameters - Query parameters are a common way to pass information to a controller in a request.Query strings are used to extract the query string data from uri.In query string data is optional,if you will not send then default value will be used.

`@PathVariable Annotation` which indicates that a method parameter should be bound to a URI template variable.Extracts values from URL template variables, and binds them to the method parameters.It can be used to make dynamic URLs.

```java
@GetMapping("/{userId}")
public User getUser(@PathVariable("userId") int userId) {}
```

Taking input via path parameters:- Used to etract uri path data from uri.Data is mandatory,if you will not send data 404 error is thrown.
To accommodate path variables, Spring MVC allows for placeholders in an @RequestMapping path. The placeholders are names surrounded by curly braces ({ and }). Although all the other parts of the path need to match exactly for the request to be handled, the placeholder can carry any value.

- `@RequestParam Annotation` indicates that a method parameter should be bound to a web request parameter.Extracts query parameters from the request.Binds request parameters to the method parameters and extracts query parameters from the URL. It can handle multiple parameter types. It supports the following attributes:-
  1. required: Specifies if the parameter is mandatory
  2. defaultValue: Default value if the parameter is missing
  3. value/name: Parameter name

```java
@RequestMapping(method=RequestMethod.GET)
public List<Spittle> spittles(
      @RequestParam(name="max",required=false,default="10") long max,
      @RequestParam("count") int count) {
   return spittleRepository.findSpittles(max, count);
}
```

Query parameters and path parameters are fine for passing small amounts of data on a request. But often you need to pass a lot of data (perhaps data coming from a form submission), and query parameters are too awkward and limited for that.

Defines a global exception handler for all contollers.It is used for centralized exception handling.It supports:-

- basePackages - Limits scanning to specific packages.
- annotations - Limits to controllers with specific annotations.
- assignableTypes - Limits to specific controller types.

When a method returns more than one error,e.g getUserBetween can return two errors at once.

```java
@ExceptionHandler(ConstraintViolationException.class)
public ResponseEntity<List<ErrorDTO>> handleInternalError(ConstraintViolationException exception){
    List<ErrorDTO> errorDTO = exception.getConstraintViolations()
            .stream()
            .map(error -> ErrorDTO.builder()
                .message(error.getMessage())
                .code(HttpStatus.BAD_REQUEST.value())
                .status(HttpStatus.BAD_REQUEST)
                .timestamp(LocalDateTime.now())
                .build())
            .toList();

    return ResponseEntity.status(errorDTO.get(0).getStatus()).body(errorDTO);
}

    @ExceptionHandler
    public ResponseEntity<List<ErrorDTO>> methodArg(MethodArgumentNotValidException exception){
        List<ErrorDTO> errorDTO = exception.
                getBindingResult().getAllErrors().stream()
                .map(error -> ErrorDTO.builder()
                        .message(error.getDefaultMessage())
                        .code(HttpStatus.BAD_REQUEST.value())
                        .status(HttpStatus.BAD_REQUEST)
                        .timestamp(LocalDateTime.now())
                        .build())
                .toList();

        return ResponseEntity.status(errorDTO.get(0).getStatus()).body(errorDTO);
    }
```

**Pagination**:- Spring Boot provides many features to support Pagination natively.Pagination is implemented using Spring Data JPA’s Pageable interface.
As of Spring version 3.3, a class PagedModel is available to enable the serialization of a page in the API.

```java
@GetMapping("/tutorials")
public ResponseEntity<Map<String, Object>> getAllTutorialsPage(
    @RequestParam(required = false) String title,
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "3") int size,
    @RequestParam(defaultValue = "id,desc") String[] sort)
```

**Data Transfer Object (DTO)**:- is a design pattern used to transfer data between software application subsystems or layers, particularly over a network or between different parts of a system like a client and a server. Think of DTOs as specialized containers that carry data from one place to another without containing any business logic.
A DTO is typically a simple object with no business logic — just fields and corresponding getters/setters. It acts as a structured data container that defines exactly what information should be shared between different parts of your application.

```java
// Simple DTO example
public class UserDTO {
    private String name;
    private String email;

    public UserDTO(String name, String email) {
        this.name = name;
        this.email = email;
    }

    // Getters and Setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

DTOs solve several critical problems in modern software development by creating a clear boundary between your internal domain models and the data you expose externally. This separation is particularly valuable when building APIs, microservices, or any system where different layers need to communicate.
Key scenarios where DTOs shine:

1. API Communication: REST APIs, GraphQL endpoints, and RPC calls
2. Serialization/Deserialization: Converting objects to JSON, XML, or other formats
3. Data Privacy: Controlling what sensitive information gets exposed
4. Network Optimization: Reducing payload size by including only necessary fields
5. Version Management: Maintaining API compatibility while evolving internal models

Benefits of Using DTOs:-

1. `Encapsulation and Security` - DTOs act as a protective barrier around your internal domain models. They expose only the necessary data fields, protecting sensitive information like passwords, internal IDs, or business logic details.
2. `Simplified API Responses` - DTOs allow you to craft responses that include exactly what your API consumers need, reducing payload size and improving performance.
3. `Decoupling Layers` - DTOs create a clean separation between your data persistence layer (database entities) and your presentation layer (API responses), making your application more maintainable and flexible.
4. `Improved Testability` - By isolating data structures, DTOs make unit testing easier and more focused. You can test your API layer independently from your domain logic.
5. `Validation and Transformation` - DTOs serve as excellent input models where you can apply validation rules and transform raw user input into domain-specific structures.

Records can be used for DTOs to avoid relying on Lombok. Records automatically give us a concise syntax, built-in immutability, generated equals, hashCode, and toString methods, and clear intent without extra boilerplate.

```java
// Java Record (Java 14+) - Immutable, concise
public record UserRecord(String name, String email, LocalDateTime createdAt, boolean active) {

    // Compact constructor for validation and normalization
    public UserRecord {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name cannot be blank");
        }
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email format");
        }
        // Normalize name
        name = name.trim();
        email = email.toLowerCase().trim();
    }
}
```

`@CrossOrigin` enables cross-origin requests and can be applied at the class or method level;.It supports following attributes.

- origins- Allowed origins.
- methods - Allowed methods.
- allowedHeaders - Allowed headers.
- exposedHeaders - Axposed Headers.
- allowedCredentials - Allowed credentials.

**Serving more than resources**:- The @ResponseBody annotation is helpful in transforming a Java object returned from a controller to a resource representation to send to the client.A good REST API does more than transfer resources between the client and server. It also gives the client additional metadata to help the client understand the resource or know what has just taken place in the request.

`Communicating errors to the client`:-

```java
@RequestMapping(value="/{id}", method=RequestMethod.GET)
public @ResponseBody Spittle spittleById(@PathVariable long id) {
return spittleRepository.findOne(id);
}
```

That ID is passed in to the id parameter and used to look up a Spittle from the repository by calling findOne(). The Spittle returned from findOne() will be returned from the handler method, and message conversion will take care of producing a resource representation consumable by the client.If spittleById() returns null, the body of the response is empty. No useful data is returned to the client. Meanwhile, the default HTTP status code carried on the response is 200 (OK), which means everything is fine.
But everything is not fine. The client asks for a Spittle, but it gets nothing. It receives neither a Spittle nor any indication that anything is wrong.At the least, the status code shouldn’t be 200. It should be 404 (Not Found) to tell the client that what they asked for wasn’t found. And it would be nice if the response body carried an error message instead of being empty.
Spring offers a few options for dealing with such scenarios:

1. Status codes can be specified with the @ResponseStatus annotation.
2. Controller methods can return a ResponseEntity that carries more metadata concerning the response.
3. An exception handler can deal with the error cases, leaving the handler methods to focus on the path.

```java
public User getUserById(Integer userId) {
    return userRepository.findById(userId).orElseThrow(()-> new UsernotFoundException("User with ID " + userId + " NOT FOUND"));
}
```

```java
public class UsernotFoundException extends RuntimeException {
    public UsernotFoundException(String message) {
        super(message);
    }
}
```

`RESPONSEENTITY`:- As an alternative to @ResponseBody, controller methods can return a ResponseEntity.ResponseEntity is an object that carries metadata (such as headers and the status code) about a response in addition to the object to be converted to a resource representation.
ResponseEntity represents the whole HTTP response,status code,headers and body.
ResponseEntity is a generic type.Consequently,we can use any type as the response type.

```java
return new ResponseEntity<>("Custom header set",headers,HttpStatus.OK)
```

Furthermore,ResponseEntity provides two nested builder interfaces: HeadersBuilder and its subinterface, BodyBuilder.Therefore,we can access their capabilities through static methods of ResponseEntity.
The simplest case is a response with a body and HTTP 200 response code.

```java
return ResponseEntity.ok("Created user");
```

In addition,we can use the BodyBuilder status(HttpStatus status) and the BodyBuilder status(int status) methods to set any HTTP status.

```java
return ResponseEntity.status(HttpStatus.CREATED).body("User created");
```

We can also set custom headers:-

```java
return ResponseEntity.ok().header("Custom-Header","foo").body("User created");
```

Since BodyBuilder.body() returns a ResponseEntity instead of BodyBuilder, it should be last call.
NOTE: In HeaderBuilder we can't set any properties of the response body.

**API Versioning**:- At the core of server-side handling is the ApiVersionStrategy, a key contract with knowledge of all application preferences for API versioning. It can resolve, parse, and validate request versions; it knows about the range of supported versions; and it can help to send deprecation hints in the response.

You configure it through the MVC config or the WebFlux config.

```java
@Configuration
public class WebConfiguration implements WebMvcConfigurer {

	@Override
	public void configureApiVersioning(ApiVersionConfigurer configurer) {
		configurer.useRequestHeader("API-Version");
	}
}
```

For Spring Boot applications, there are equivalent properties for the same. For example:

```java
spring.mvc.apiversion.use.header=API-Version
```

Once configured, this is then available to support API versioning in request handling.
For annotated controllers, you can use the new version attribute of the @RequestMapping annotation and its specialized forms such as @GetMapping:

```java
@RestController
public class AccountController {
	@GetMapping(path = "/account/{id}", version = "1.1")
	public Account getAccount() {
	}
}
```

If the API version is in a request header, query param, or media type, there is nothing further to do in the mappings.
If the API version is in the path, it must be declared as a URI variable (with any name), for example, "/api/{version}". Typically, this is best configured externally as a common path prefix for all handlers through the Path Matching options, so that it does not need to be repeated in every mapping.
By default, the request version is parsed into a semantic version with major, minor, and patch values where minor and patch values are set to 0 if not present. This is important in order to be able to compare versions. The parser can be customized or replaced if you want to use a date or any other format.

```java
@GetMapping
@GetMapping("v2")

@GetMapping
@GetMapping(header="version-2")
```

**Internalization**:-

```java
@GetMapping(path = "/hello-world-internationalized")
	public String helloWorldInternationalized() {
		Locale locale = LocaleContextHolder.getLocale();
		return messageSource.getMessage("good.morning.message", null, "Default Message", locale );

		//return "Hello World V2";

		//1:
		//2:
//		- Example: `en` - English (Good Morning)
//		- Example: `nl` - Dutch (Goedemorgen)
//		- Example: `fr` - French (Bonjour)
//		- Example: `de` - Deutsch (Guten Morgen)

}
```

**Consuming REST services** - A Spring application can consume a REST API with the following:

1. RestTemplate—A straightforward, synchronous REST client provided by the core Spring Framework.
2. Traverson—A wrapper around Spring’s RestTemplate, provided by Spring HATEOAS, to enable a hyperlink-aware, synchronous REST client. Inspired from a JavaScript library of the same name.
3. OpenFeign - A tool offered by Spring Cloud.
4. Traverson—A hyperlink-aware, synchronous REST client provided by Spring HATEOAS. Inspired from a JavaScript library of the same name.
5. WebClient—A reactive, asynchronous REST client introduced in Spring 5.Uses different programming approach named reactive programming.

It’s not uncommon for Spring applications to both provide an API and make requests to another application’s API. In fact, this is becoming prevalent in the world of microservices.

_RestTemplate_:- Working with low-level HTTP libraries, the client needs to create a client instance and a request object, execute the request, interpret the response, map the response to domain objects, and handle any exceptions that may be thrown along the way. And all of this boilerplate is repeated, regardless of what HTTP request is sent.

```java
HttpClient client = HttpClients.createDefault();

HttpGet request = new HttpGet("http://graph.facebook.com/" + id);
request.setHeader("Accept", "application/json");

HttpResponse response = client.execute(request);

HttpEntity entity = response.getEntity();
ObjectMapper mapper = new ObjectMapper();
return mapper.readValue(entity.getContent(), Profile.class);
```

To avoid such boilerplate code, Spring provides RestTemplate which frees you from dealing with the tedium of consuming REST resources.
RestTemplate provides 41 methods for interacting with REST resources.It defines 12 unique operations, each of which is overloaded, providing a total of 41 methods.

1. delete(…) - Performs an HTTP DELETE request on a resource at a specified URL
2. exchange(…) - Executes a specified HTTP method against a URL, returning a ResponseEntity containing an object mapped from the response body
3. execute(…) - Executes a specified HTTP method against a URL, returning an object mapped from the response body
4. getForEntity(…) - Sends an HTTP GET request, returning a ResponseEntity containing an object mapped from the response body
5. getForObject(…) - Sends an HTTP GET request, returning an object mapped from a response body
6. headForHeaders(…) - Sends an HTTP HEAD request, returning the HTTP headers for the specified resource URL
7. optionsForAllow(…) - Sends an HTTP OPTIONS request, returning the Allow header for the specified URL
8. patchForObject(…) - Sends an HTTP PATCH request, returning the resulting object mapped from the response body
9. postForEntity(…) - POSTs data to a URL, returning a ResponseEntity containing an object mapped from the response body
10. postForLocation(…) - POSTs data to a URL, returning the URL of the newly created resource
11. postForObject(…) - POSTs data to a URL, returning an object mapped from the response body
12. put(…) - PUTs resource data to the specified URL

With the exception of TRACE, RestTemplate has at least one method for each of the standard HTTP methods. In addition, execute() and exchange() provide lower-level, general-purpose methods for sending requests with any HTTP method.

Most of the methods are overloaded into three method forms:

- One accepts a String URL specification with URL parameters specified in a variable argument list.
- One accepts a String URL specification with URL parameters specified in a Map<String,String>.
- One accepts a java.net.URI as the URL specification, with no support for parameterized URLs.

`GETting resources`:- There are two kinds of methods for performing GET requests: getForObject() and getForEntity().
Except for the return type, the getForEntity() methods are mirror images of the getForObject() methods. And they work much the same way. They both perform a GET request, retrieving a resource given a URL. And they both map that resource to an instance of some type specified by the responseType parameter. The only difference is that getForObject() returns an object of the type requested, whereas getForEntity() returns that object along with extra information about the response.

_Spring Cloud OpenFeign_:- To implement the REST endpoint call using OpenFeign, we only need to define an interface and use annotations to instruct OpenFeign on how to implement this interface.
Openfeign implements the given interface and defines a bean of the implementation in the Spring context.You can inject the bean from the Spring context anywhere you need it in your app.

**Securing a Spring Boot REST API** -

- JWT (JSON Web Token) – Token-based authentication.
- OAuth 2.0 – Secure access delegation.
- Spring Security – Manages authentication & authorization.
- API Keys – Secure APIs using a unique key.
- HTTPS – Encrypt data in transit.

**API Gateway in Spring** - An API Gateway acts as an entry point for all client requests, handling authentication, load balancing, and routing.
`Spring Cloud Gateway` is the most used gateway in Spring Boot microservices.

---

## Web on Reative Stack

Parallel to Spring Web MVC, Spring Framework 5.0 introduced a reactive-stack web framework, `Spring WebFlux`,which is also based on its source module (spring-webflux).

`Spring Web Flow` - Spring Web Flow (SWF) aims to be the best solution for the management of web application page flow.SWF integrates with existing frameworks like Spring MVC and JSF, in both Servlet and Portlet environments. If you have a business process (or processes) that would benefit from a conversational model as opposed to a purely request model, then SWF may be the solution.
SWF allows you to capture logical page flows as self-contained modules that are reusable in different situations, and as such is ideal for building web application modules that guide the user through controlled navigations that drive business processes.

---

## Spring Boot Web

Spring Boot is well suited for web application development. You can create a self-contained HTTP server by using embedded Tomcat, Jetty, Undertow, or Netty. Most web applications use the `spring-boot-starter-web` module to get up and running quickly. You can also choose to build reactive web applications by using the `spring-boot-starter-webflux` module.

Initialization steps are typically as follows:

1. Initializing the DispatcherServlet of Spring MVC.
2. Setting up an encoding filter to ensure that client requests are encoded correctly.
3. Setting up a view resolver to tell Spring where to find our views and in which dialect they are written (jsp, Thymeleaf templates, and so on).
4. Configuring static resources locations (css, js).
5. Configuring supported locales and resource bundles.
6. Configuring a multipart resolver for file uploads to work.
7. Including tomcat or jetty to run our application on a web server.
8. Setting up the error pages (For example 404).

However, Spring Boot handles all that work for us. Because this configuration is typically up to your application, you can come up with an unlimited amount of combinations.
Spring boot, in a way, is an opinionated Spring project configurator. It is based on conventions and will enforce them on your project by default.

`Spring MVC Auto-configuration`:- Spring Boot provides auto-configuration for Spring MVC that works well with most applications.
The auto-configuration adds the following features on top of Spring’s defaults:

1. Inclusion of ContentNegotiatingViewResolver and BeanNameViewResolver beans.
2. Support for serving static resources, including support for WebJars.
3. Automatic registration of Converter, GenericConverter, and Formatter beans.
4. Support for HttpMessageConverters.
5. Automatic registration of MessageCodesResolver.
6. Static index.html support.
7. Automatic use of a ConfigurableWebBindingInitializer bean.

If you want to keep those Spring Boot MVC customizations and make more MVC customizations (interceptors, formatters, view controllers, and other features), you can add your own @Configuration class of type WebMvcConfigurer but without @EnableWebMvc.

To make Spring web app:

1. Create a maven project
2. Add dependencies to pom.xml(spring core,MVC,jackson,validator)
3. Configure required beans in configuration using xml or java-config(DispatcherServlet,Viewresolver,Controller)
4. Write web.xml
5. Write controller class
6. configure annotations e,g(@RequestBody)

**RESTful APIs** - Spring Boot provides excellent support for creating RESTful APIs using `Spring MVC` and `embedded HTTP servers` like Tomcat, Jetty, or Undertow. Developers can define RESTful endpoints using `@RestController` and `@RequestMapping` annotations, handle request and response payloads with ease, and leverage features like content negotiation, validation, and error handling.

_Document Spring Boot REST API_ - API documentation is done using: Swagger (Springdoc OpenAPI).
