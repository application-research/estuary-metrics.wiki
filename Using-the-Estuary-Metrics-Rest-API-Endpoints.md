# Overview
One of the core components of the Estuary Metrics is the REST API. It's essentially a collection of REST Endpoints that any users can call to get specific metrics on a given Estuary instance.

The APIs are separated by modules.

1. **Object API** - these are collection of protected endpoints that allows any administrator to list all data of a specific table. It also supports dynamic querying. All object api endpoints are PROTECTED which means an elevated ESTUARY API KEY (perm > 2) is needed to access them.
1. **Stats** - these are core metrics. Stats endpoints exposes stats with regards to total storage, files, deals, retrieval, and rates. The endpoints are all UNPROTECTED which means they are publicly available.
1. **Environment** - these are server endpoints. Server endpoints exposes some information about our production servers such as usage. These are UNPROTECTED as well.
1. **Reporting** - these are push / persistence logging mechanism to allow anyone to log anything on the metrics built-in badgerDB.
1. **Heartbeat** - these are pulse checks. It checks for all pre-defined servers (api node, shuttles) and records them on the badgerDB. The heartbeat checks will report up and downtimes.

To access the endpoints, click [here](https://metrics-api.estuary.tech/swagger/index.html#/)