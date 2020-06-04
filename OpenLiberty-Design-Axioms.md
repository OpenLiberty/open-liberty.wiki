### When writing new features for OpenLiberty it is useful to consider the following points which have been established over the many years of developement.

* The right size of app server...
    * Always deliver features that keep OpenLiberty componentised and maintain the ability to shrink package the server from stripped out Servlet container to full JEE/Microprofile
    * Provided for reusable cross feature chunks, internal features can be used by more than one external feature
* Always seek to have simple configuration that is
    * Minimised to real work use cases
    * With sensible defaults
    * Simple to understand and documented
    * Maintains the same look and feel across OpenLiberty
* Maintain OpenLiberty's ability to self-tune
    * Users should not have to tune for different applications or different loads over time
* Enable zero migration cost across releases
    * CI/CD pipelines and others should always be able to upgrade OpenLiberty with no impact and no exceptions
    * Easy migration from traditional Websphere, JBoss EAP and other JEE servers is valuable
* OpenLiberty implements full JEE and MicroProfile specifications
    * This makes it easier for users to understand what they are getting.
    * Innovaton is great but seek to standardize to help users have portable apps
* OpenLiberty has always had great developer experience ever since 'develop on Liberty, run on (traditional) WebSphere' and we will never degrade this, all features:
    * Must work well in loose applications
    * Must support source code debug (including any 3rd party jar libraries used)
    * Need to be able to 'step-into' their code (including protocol endpoints and reactive streams)
    * Logging that enables user's data flow to be traced
* Fast start, high throughput
    * Do not implement features that degrade performance or which perfom noticably worse than equivalent alternatives.
* Class leading Kubernetes and Container integration - we seek to make keep OpenLiberty the 'best in breed' JEE/MP app server for the container environment. This means:
    * Always consider how the OpenLiberty OpenShift Operator can delight its users
    * Support for container metrics and tracing
    * Look at auxilliary tools support in MicroShed/TestContainers
* Continuous integration and service:
    * OpenLiberty ships drivers every 4 weeks, rolling up service fixes along with new features - are all upstream dependencies similarly actively maintained?
    * Is there a clear route for 'responsible disclosure', for example using CVE's, for any vulnerabilities in dependency's libraries?
* A Hardcore App Server
    * Many users have successfully ported large applications from traditional Websphere to Liberty. OpenLiberty will never stop being a great codebase for high load, large enterprise applications whether running natively or in OpenShift/Kubernetes. Any feature or design that weakens that will not be approved. 
    * There is zero toleration of any thread, memory, connection, or bandwidth etc. leaks under long running and high loads - under any circumstances whether transitory, exceptional or unexpected. No exceptions.
    * Soft feature shutdown with polite work quiesing
    * Tolerance of overload with managed ingress/concurrency and polite stress signalling
    * Instrumentation that enables customers, and at worse service teams, recover from the unexpected
    * No 'dark matter' - full oversight of threads, ports, files, and other resources used available to developers and service reliability engineers.
    * Full support for first-failure data capture and collecting 'must-gather' information.
* Licences OK on all OSS and 3rd party libraries
* Accessibility - any screen interfaces follow our accessibility conventions
* I18N - translation of user messages supported where relevant