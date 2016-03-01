### Documentation

[[Features list]]

[[Glossary]]

[[Object models]]

[[Serialization]]

[[Software Design]]

[[Plug-in system]]


### Modules

[[Base framework documentation]]

[[State plugin documentation]]

[[Scenario plugin documentation]]

[[Inspector plugin documentation]]

[[Device explorer documentation]]

[[OSSIA plugin documentation]]

[[Library plugin documentation]]

[[Network plugin documentation]]

[[Space plugin documentation]]

### Code safety

Useful bash commands:  
* Detect duplicate uuid : 

    `egrep -roh '[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}' | sort | uniq -c | grep -v ' 1 ' | awk '{ print $2 ; }' | xargs -I{} grep -R {} . `