container: it creates the objects which is needed to run a spring application. Spring manages these objects like creation, destruction etc. These objects are beans like servlets in tomcat container.

Factory pattern :Objects may be both from inside and outside container. outside objects can ask spring to create objects managed by spring using spring's factory patterns.
so, instead of using new keyword to create an object, an object asks Object Factory to give the required object. Object factory searches that object using a xml config. If it finds the object,then it returns the object to the asking object and this factory is available in spring library  

scope of beans:
singletone: only one instance per spring container. By default all beans are singletone 