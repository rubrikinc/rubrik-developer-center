# K8sPostgresDeploymentModel

How the PostgreSQL workload behind a Kubernetes PostgreSQL database cluster is provisioned.

## Values

| Value      | Description                                                |
| ---------- | ---------------------------------------------------------- |
| CNPG       | PostgreSQL managed by the CloudNativePG operator.          |
| STANDALONE | Standalone PostgreSQL workload not managed by an operator. |
