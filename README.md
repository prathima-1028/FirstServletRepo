servlet == server+applet
if user requested static page then return by apache server
dynamic page then it is processed at runtime and get executed by server and returns so for handling the requests we have different servlet classes and 
stored in a container tomcat containing our .class files so like that it get executed
tomcat container has servlets Actually a servlet is nothing but a class that handles http request object and returns response
Note : Http is a stateless protocol so every new request from user is not properly acknowledged by server that they are from same servlet
init,load,service,destroy phases of servlet
