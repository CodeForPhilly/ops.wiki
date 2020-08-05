CivCloud entities are conceptual intermediary objects which are produced by the [Ingest Subsystem](CivCloud%3A-Subsystems#Ingest) and consumed by the [Deployment Subsystem](CivCloud%3A-Subsystems#Deployment).

# Project Resources
**Status:** *Implemented, [v0.1.0](CivCloud%3A-Roadmap#v010)*

Project Resources are definitions describing an application deployment in terms of services, volumes, and routes. Project resources are produced from end-user inputs.

## Services

|**property** | **description**|**docker-compose section**|
|-------------|----------------|--------------------------|
| _name_      | Service name   | compose service name     |
| _ports_     | Open ports provided by Cervice | [svc_name].expose |
| _startup_   | Describe whether a service should be started (specify false for jobs) | label: civic-cloud.startup |
| _containter_opts_ | Describe options for container image, entrypoint, and args | label: civic-cloud.image, [svc_name].entrypoint, [svc_name].command |

## Volumes
Volumes must specify at least the `civic-cloud.size` label in order to be created in the
cloud platform. Otherwise, the volume is ignored.

|**property** | **description**|**docker-compose section**|
|-------------|----------------|--------------------------|
| _name_      | Volume name    | Compose volume name      |
| _import_    | Sources to import volume data from | label: civic-cloud.import.[n].src |
| _size_      | Volume size (passed directly to `truncate(1)`) | label: civic-cloud.size |
| _bindings_  | Which containers to bind-mount volumes into | gathered from [svc_name].volumes |

## Routes

|**property** | **description**|**docker-compose section**|
|-------------|----------------|--------------------------|
| _host_      | HTTP Host to bind route to | label (service): civic-cloud.route.[n] |
| _path_      | HTTP request path to bind route to | label (service): civic-cloud.route.[n] |
| _binding_   | Backend service/port targeted by route | Inferred based on service route label is attached to |

# Cloud Sites
**Status:** *Planned, [v0.2.0](CivCloud%3A-Roadmap#v020)*

Cloud Sites are definitions describing a discrete infrastructure zone in terms of an infrastructure backend the zone is built on, projects deployed to the zone, deployment parameters (e.g., service replicas), and local overrides of project resources. Cloud Sites are produced from administrator inputs.

## Infra Backend

The only current backend implementation is "Docker". "Kubernetes" probably planned in the future.

## Project Deployments

Each Cloud Site can have multiple Project Deployment entities for the same project (e.g., deploying the same project to multiple nodes in the same site)

|**property** | **description**|
|-------------|----------------|
| _name_      | Name of the project to deploy |
| _node_      | Name of the node to deploy the project to |
| _svc_counts_ | Number of replicas for each service to run on the node |

## Project Overrides

Each cloud site can specify project resources which will override the user-provided resources (e.g., specify a different route hostname for a preprod site)