

### Using a simple object creation method (eg picture/create) if the credentials are wrong

The fedora sends 500:

<pre>
INFO 2014-09-19 13:54:55.308 [TP-Processor15] (Cache) Authenticating user [username]
INFO 2014-09-19 13:54:55.309 [TP-Processor15] (Cache) Authenticating user [username]
INFO 2014-09-19 13:54:56.513 [TP-Processor3] (Cache) Authenticating user [admin]
INFO 2014-09-19 13:54:56.521 [TP-Processor3] (DefaultManagement) Completed getObjectXML(pid: o:64901, encoding: UTF-8)
INFO 2014-09-19 13:54:56.811 [TP-Processor15] (DefaultDOManager) Committing modification of o:64901
WARN 2014-09-19 13:54:56.811 [TP-Processor15] (DefaultDOManager) Inoperable DSLocation "o:64901+OCTETS+OCTETS.0" given for o:64901+OCTETS+OCTETS.0
INFO 2014-09-19 13:54:56.822 [TP-Processor15] (DefaultDOManager) Adding to ResourceIndex
INFO 2014-09-19 13:54:56.832 [TP-Processor15] (DefaultDOManager) Updating dissemination index
INFO 2014-09-19 13:54:56.832 [TP-Processor15] (DefaultDOManager) Updating FieldSearch index
INFO 2014-09-19 13:54:56.834 [TP-Processor15] (DefaultManagement) Completed modifyObject(pid: o:64901, state: A, label: null, ownderId: null, logMessage: null)
INFO 2014-09-19 13:55:40.401 [TP-Processor24] (Cache) Authenticating user [hudakr4]
INFO 2014-09-19 13:55:40.402 [TP-Processor24] (Cache) Authenticating user [hudakr4]
INFO 2014-09-19 13:55:40.437 [TP-Processor24] (DefaultDOManager) Generated new PID: o:64902
INFO 2014-09-19 13:55:40.437 [TP-Processor24] (DefaultDOManager) New object PID is o:64902
INFO 2014-09-19 13:55:40.458 [TP-Processor24] (DefaultDOManager) Committing addition of o:64902
INFO 2014-09-19 13:55:40.459 [TP-Processor24] (DefaultDOManager) Committing removal of o:64902
WARN 2014-09-19 13:55:40.460 [TP-Processor24] (DefaultDOManager) Object wasn't found in permanent low level store, but that might be ok; continuing with purge
INFO 2014-09-19 13:55:40.460 [TP-Processor24] (DefaultDOManager) Deleting from FieldSearch index
INFO 2014-09-19 13:55:40.461 [TP-Processor24] (DefaultDOManager) Deleting from ResourceIndex
INFO 2014-09-19 13:55:40.472 [TP-Processor24] (DefaultManagement) Completed ingest(objectXML, format: info:fedora/fedora-system:FOXML-1.1, encoding: UTF-8, newPid: true, logMessage: PhaidraAPI object/create_empty)
ERROR 2014-09-19 13:55:40.473 [TP-Processor24] (FedoraObjectResource) Unexpected error fulfilling REST API request
fedora.server.errors.ObjectIntegrityException: Audit record must have responsibility.
        at fedora.server.storage.translation.DOTranslationUtility.validateAudit(DOTranslationUtility.java:891)
        at fedora.server.storage.translation.DOTranslationUtility.appendAuditTrail(DOTranslationUtility.java:906)
        at fedora.server.storage.translation.FOXMLDOSerializer.appendAudit(FOXMLDOSerializer.java:433)
        at fedora.server.storage.translation.FOXMLDOSerializer.serialize(FOXMLDOSerializer.java:116)
....
</pre>