The Acosix Alfresco Utility addon currently provides the following features:

### Common
- [Spring bean factory / bean definition registry post processors](https://github.com/Acosix/alfresco-utility/wiki/Spring-Post-Processing) - easier Spring customisations
- [Thread-safe SSL socket factory](https://github.com/Acosix/alfresco-utility/wiki/SSL-Socket-Factory)
- [Enhanced declarative web script](https://github.com/Acosix/alfresco-utility/wiki/Web-Script-Customisation) - correct lookup of JS post processors / customisation files

### Repository-tier
- [Enhanced subsystem factory/manager](https://github.com/Acosix/alfresco-utility/wiki/Enhanced-Subsystem) - reverse-lookup of "self-identity" for subsystem
- [Custom classloading subsystem](https://github.com/Acosix/alfresco-utility/wiki/Subsystem-with-ClassLoader) - support subsystem specific classes / JARs / different JAR versions
- [Subsystem properties factory bean](https://github.com/Acosix/alfresco-utility/wiki/Subsystem-Properties) - more flexible access to subsystem properties
- [Enhanced web script container](https://github.com/Acosix/alfresco-utility/wiki/Extensible-Web-Script-Container) - allow 3rd-party web script customisation
- [Simple override to site.get/site.put/sites.post JSON FTL](https://github.com/Acosix/alfresco-utility/wiki/Extensible-Site-Data-Web-Scripts) - allow 3rd-party web script customisation

### Share-tier
- [share-global.properties](https://github.com/Acosix/alfresco-utility/wiki/Share-Global-Properties) - simple configuration key-value configuration for Share similar to alfresco\-global.properties
- [Share log4j.properties](https://github.com/Acosix/alfresco-utility/wiki/Share-Log4J-Hierarchy) - simple initialisation precedence rules for including custom Log4J configuration from modules or global administrator overrides in Share similar to Repository-tier log4j.properties file variants
- [Enhanced Surf CSS theme handlers](https://github.com/Acosix/alfresco-utility/wiki/Surf-CSS-Theme-Handlers)
- [Enhanced Surf Dojo widget dependency collection](https://github.com/Acosix/alfresco-utility/wiki/Surf-Dojo-Widget-Dependency-Collection)
- [Enhanced Surf CSS dependency collection](https://github.com/Acosix/alfresco-utility/wiki/Surf-Dojo-CSS-Dependency-Collection)
