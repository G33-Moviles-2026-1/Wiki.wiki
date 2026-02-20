# Quality Scenarios:

| **ID** | **Scenario Name** | **Quality Attributes** | **App Status & Context** | **Context Change** | **System Reaction** |
|--------|-------------------|-------------------------|---------------------------|---------------------|----------------------|
|1|API timeout during peak demand|Performance, Availability, Scalability|It is 12:50 PM between classes. The app is querying room availability from the university API. High concurrent usage|The API response exceeds the timeout threshold due to overload|The app stops waiting after a defined timeout, displays last cached availability, and logs the incident for monitoring. UI remains responsive|
|--------|-------------------|-------------------------|---------------------------|---------------------|----------------------|
|--------|-------------------|-------------------------|---------------------------|---------------------|----------------------|
|--------|-------------------|-------------------------|---------------------------|---------------------|----------------------|
|--------|-------------------|-------------------------|---------------------------|---------------------|----------------------|