As a reference here are all the default port numbers for the HTTP servers of the Core
Systems and Client Skeletons. These port numbers can be modified through the configuration
files of each system. (Client Skeleton names are in italic)

| Name                  | Insecure port | Secure port   |
|:-:                    |:-:            |:-:            |
| Orchestrator          | 8440          | 8441          |
| Service Registry      | 8442          | 8443          |
| Authorization         | 8444          | 8445          |
| Gatekeeper (Internal) | 8446          | 8447          |
| Gatekeeper (External) | 8448          | 8449          |
| QoS                   | 8450          | 8451          |
| Gateway               | 8452          | 8453          |
| Event Handler         | 8454          | 8455          |
| Choreographer         | 8456          | 8457          |
| System Registry       | 8436          | 8437          |
| Device Registry       | 8438          | 8439          |
| _Provider_            | 8460          | 8461          |
| _Publisher_           | 8462          | 8463          |
| _Subscriber_          | 8464          | 8465          |
| _Consumer_            | (80)*         | (443) *       |
| _Car Demo Provider_   | 8466          | 8467          |
| _Car Demo Consumer_   | (80)*         | (443) *       |

\* _Consumer ports are only used in the database, nothing actually listens on them._