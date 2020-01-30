### Entities 

The Data is split up into multiple entities

| Entity   | Package |
|----------|---------|
| overview | status  |
| projects | status  |
| jobs     | status  |
| clusters | status  |
| timing   | status  |
| samples  | status  |

with the following attributes:

### Entity overview attributes
| Attribute      | Type   | Description                                                  |
|----------------|--------|--------------------------------------------------------------|
| run_id         | String | Run Identifier                                               |
| demultiplexing | String | Demultiplexing status, (started, waiting, finished, error)   |
| copy_raw_prm   | String | raw data copying status, (started, waiting, finished, error) |
| Date           | Date   | Run Started Date                                             |

### Entity projects attributes
| Attribute        | Type   | Description                                                      |
|------------------|--------|------------------------------------------------------------------|
| project          | String | Project Identifier                                               |
| run_id           | String | Run id for project                                               |
| Pipeline         | String | Pipeline type                                                    |
| copy_results_prm | String | results data copying status, (started, waiting, finished, error) |
| comment          | String | Comment left by users                                            |

### Entity jobs attributes
| Attribute     | Type      | Description                                    | Aggregatable |
|---------------|-----------|------------------------------------------------|--------------|
| project_job   | String    | Project Identifier + Job name                  | False        |
| project       | String    | project identifier                             | False        |
| Status        | String    | job status (Started, waiting, finished, error) | True         |
| started_date  | Date_Time | job started date                               | False        |
| finished_date | Date_Time | Job Finished date                              | False        |

### Entity clusters attributes

| Attribute             | Type      | Description         |
|-----------------------|-----------|---------------------|
| cluster_name          | String    | Cluster name        |
| latest_ping_timestamp | Date_Time | Last ping timestamp |