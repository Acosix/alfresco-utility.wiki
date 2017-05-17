The Acosix Alfresco Utility addon currently provides the following features:

### Common
- [Spring bean factory / bean definition registry post processors](Spring Post-Processing) - easier Spring customisations
- [Thread-safe SSL socket factory](SSL Socket Factory)
- [Enhanced declarative web script](Web Script Customisation) - correct lookup of JS post processors / customisation files

### Repository-tier
- [Enhanced subsystem factory/manager](Enhanced Subsystem) - reverse-lookup of "self-identity" for subsystem
- [Custom classloading subsystem](Subsystem with ClassLoader) - support subsystem specific classes / JARs / different JAR versions
- [Subsystem properties factory bean](Subsystem Properties) - more flexible access to subsystem properties
- [Enhanced web script container](Extensible Web Script Container) - allow 3rd-party web script customisation
- [Simple override to site.get/site.put/sites.post JSON FTL](Site Data Web Scripts) - allow 3rd-party web script customisation

### Share-tier
- [share-global.properties](Share Global Properties) - simple configuration key-value configuration for Share similar to alfresco\-global.properties
- [Share log4j.properties](Share Log4J Hierarchy) - simple initialisation precedence rules for including custom Log4J configuration from modules or global administrator overrides in Share similar to Repository-tier log4j.properties file variants
- [Enhanced Surf CSS theme handlers](Surf CSS Theme Handlers)
- [Enhanced Surf Dojo widget dependency collection](Surf Dojo Widget Dependency Collection)
- [Enhanced Surf CSS dependency collection](Surf Dojo CSS Dependency Collection)
